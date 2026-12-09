<script lang="ts">
    import { page } from '$app/state';
    import { getStreamById, formatStreamName, getAvailableDates, precipOptions, getPrecipFileName, getPrecipjson } from '$lib/data/streams';
    import { onMount } from 'svelte';
    // import Chart from 'chart.js/auto';
    import { browser } from '$app/environment';

    let streamId = $derived(page.params.StreamId);
    let stream = $derived(streamId ? getStreamById(streamId) : undefined);

    // Get available dates for the dropdown
    const availableDates = getAvailableDates();

    // Selected date state (defaults to today)
    let selectedDate = $state(availableDates[0]);

    // Selected precipitation option state (defaults to the first option)
    let selectedPrecipOption = $state(precipOptions[0].key);

    // Selected precipitation option label (derived from selectedPrecipOption)
    let selectedPrecipLabel = $derived(
      precipOptions.find((o) => o.key === selectedPrecipOption)?.label ?? selectedPrecipOption
    );

    // State to control whether to show precipitation info
    let showPrecipInfo = $state(false);

    // function handleImageError(event: Event) {
    //     console.error('Image failed to load', event);
    //     const img = event.target as HTMLImageElement;
    //     img.src = '/images/forecasts/placeholder.png';
    //     img.alt = 'Forecast not available';
    // }

    let imageVariant = $state('standard'); // standard | simplified | placeholder

    let legendImagePath = $derived(
        imageVariant === 'simplified'
            ? '/images/legends/nrcc_only_streamflow_percent_with_description.png'
            : '/images/legends/combo_streamflow_percent_with_description.png'
    );

    let standardFile = $derived(
    stream ? getPrecipFileName(stream.usgs_id, selectedPrecipOption, selectedDate) : ''
    );

    let simplifiedFile = $derived(
      stream
        ? `${stream.usgs_id}_forecast_figure_combination_2_weeks_${selectedDate}_${selectedPrecipOption}_streamflow_only_no_legend.png`
        : ''
    );

        // Construct the image path based on selected date
    let forecastImagePath = $derived(
        !stream
            ? ''
            : imageVariant === 'simplified'
            ? '/images/forecasts/' + stream.usgs_id + '/' + simplifiedFile
            : imageVariant === 'placeholder'
                ? '/images/forecasts/placeholder.png'
                : '/images/forecasts/' + stream.usgs_id + '/' + standardFile
    );

    function handleImageError(event: Event) {
        const img = event.target as HTMLImageElement;
        if (imageVariant === 'standard') {
            imageVariant = 'simplified';
            return;
        }
        imageVariant = 'placeholder';
        img.alt = 'Forecast not available';
    }

    $effect(() => {
      selectedPrecipOption;
      selectedDate;
      imageVariant = 'standard';
  });
    // Adding overlay for dynamic percentages
    let overlayPoints = $state([]);
    let overlayError = $state('');
    let overlayZones = $state([]);
    let hoveredZone = $state(null);
    let tooltipX = $state(0);
    let tooltipY = $state(0);

    type UsgsForecastBar = {
      forecast_date: string;
      x_pos: number;
      median_cfs: number;
      lower_cfs: number;
      upper_cfs: number;
      bar_y_top: number;
      bar_height: number;
      bar_width: number;
    };

    let usgsBars = $state<UsgsForecastBar[]>([]);
    let hoveredUsgsBar = $state<UsgsForecastBar | null>(null);
    let usgsTooltipX = $state(0);
    let usgsTooltipY = $state(0);
    let usgsBoundsError = $state('');
    
    // Overlay json path - needs to change with the precipitation option
    let overlayDataPath = $derived(
    stream
        ? '/overlays/' + stream.usgs_id + '_nz_forecast_' + selectedDate.replace(/-/g, '') + '_' + selectedPrecipOption + '.json'
        : ''
    );
    //USGS overlay JSON path
    let usgsBoundsPath = $derived(
    stream
      ? '/overlays/' + stream.usgs_id + '_usgs_forecast_bounds_' + selectedDate.replace(/-/g, '') + '_' + selectedPrecipOption + '.json'
      : ''
  );
    // load JSON whenever the stream/date/precipitation option changes (this will be scenario in the precipitation page)
    $effect(() => {
    const path = overlayDataPath;
    if (!path) {
        overlayPoints = [];
        overlayError = '';
        return;
    }

    let cancelled = false;

    (async () => {
        try {
        overlayError = '';
        const response = await fetch(path);
        if (!response.ok) {
            if (!cancelled) overlayPoints = [];
            return;
        }

        const data = await response.json();
        if (!cancelled) {
            const normalized = normalizeOverlayData(data);
            overlayPoints = normalized.points;
            overlayZones = normalized.zones;
        }
        } catch (err) {
        if (!cancelled) {
            overlayPoints = [];
            overlayError = 'Overlay JSON failed to load';
        }
        }
    })();

    return () => {
        cancelled = true;
    };
    });

    // Load USGS overlay JSON whenever the stream/date/precipitation option changes
    $effect(() => {
    const path = usgsBoundsPath;
    if (!path) {
      usgsBars = [];
      usgsBoundsError = '';
      return;
    }

    let cancelled = false;

    (async () => {
      try {
        usgsBoundsError = '';
        const response = await fetch(path);
        if (!response.ok) {
          if (!cancelled) usgsBars = [];
          return;
        }

        const raw = await response.json();
        const rows = Array.isArray(raw?.forecasts) ? raw.forecasts : [];

        if (!cancelled) {
          usgsBars = rows.map((r: any) => ({
            forecast_date: String(r.forecast_date ?? ''),
            x_pos: Number(r.x_pos ?? 0),
            median_cfs: Number(r.median_cfs ?? 0),
            lower_cfs: Number(r.lower_cfs ?? 0),
            upper_cfs: Number(r.upper_cfs ?? 0),
            bar_y_top: Number(r.bar_y_top ?? 0),
            bar_height: Number(r.bar_height ?? 0),
            bar_width: Number(r.bar_width ?? 0)
          }));
        }
      } catch (err) {
        if (!cancelled) {
          usgsBars = [];
          usgsBoundsError = 'USGS bounds JSON failed to load';
        }
      }
    })();

    return () => {
      cancelled = true;
    };
  });

  function handleUsgsEnter(e: MouseEvent, bar: UsgsForecastBar) {
    hoveredUsgsBar = bar;
    const rect = (e.currentTarget as HTMLElement).getBoundingClientRect();
    usgsTooltipX = rect.left + rect.width / 2;
    usgsTooltipY = rect.top - 12;
  }

  function handleUsgsMove(e: MouseEvent) {
    usgsTooltipX = e.clientX + 12;
    usgsTooltipY = e.clientY - 12;
  }

  function handleUsgsLeave() {
    hoveredUsgsBar = null;
  }
    function firstVal(v) {
    return Array.isArray(v) ? v[0] : v;
    }

    function toNum(v) {
    const n = Number(firstVal(v));
    return Number.isFinite(n) ? n : 0;
    }

    function toStr(v) {
    const s = firstVal(v);
    return s == null ? '' : String(s);
    }

    function normalizeOverlayData(raw) {
    const pointsRaw = Array.isArray(raw?.points) ? raw.points : [];
    const zonesRaw = Array.isArray(raw?.zones) ? raw.zones : [];

    const points = pointsRaw.map((p) => ({
    category: toStr(p.category),
    probability: toNum(p.probability),
    x_pos: toNum(p.x_pos),
    y_pos: toNum(p.y_pos),
    forecast: toStr(p.forecast)
    }));

    const zones = zonesRaw.map((z) => ({
    id: toStr(z.id),
    forecast: toStr(z.forecast),
    category: toStr(z.category),
    probability: toNum(z.probability),
    discharge_min_cfs: toNum(z.discharge_min_cfs),
    discharge_max_cfs: toNum(z.discharge_max_cfs),
    rect: {
    x: toNum(z.rect?.x),
    y: toNum(z.rect?.y),
    w: toNum(z.rect?.w),
    h: toNum(z.rect?.h)
    }
    }));

    return {
    template_version: toStr(raw?.template_version),
    points,
    zones
    };
    }

    function getCategoryWord(category: string): string {
    const categoryMap: Record<string, string> = {
        'More': 'increase',
        'Less': 'decrease',
        'Same': 'persist'
    };
    return categoryMap[category] || category.toLowerCase();
    }

    function getForecastWord(category: string): string {
    const categoryMap: Record<string, string> = {
        '7-day': '7 days',
        '14-day': '14 days'
    };
    return categoryMap[category] || category.toLowerCase();
    }

    function getDischargeText(category: string, minCfs: number, maxCfs: number): string {
      switch (category) {
          case 'Less':
              return `with discharge rates of <strong>${maxCfs.toFixed(2)} cfs</strong> or less`;
          case 'More':
              return `with discharge rates of <strong>${minCfs.toFixed(2)} cfs</strong> or more`;
          case 'Same':
          default:
              return `with discharge rates of <strong>${minCfs.toFixed(2)} cfs</strong> to <strong>${maxCfs.toFixed(2)} cfs</strong>`;
      }
    }

    // Add pie charts
    const categoryColors = {
      "Less": "#964B00", // brown
      "Same": "#3BB143", // green
      "More": "#0072B2"  // blue
    };
    const categoryLabels = {
      'More': 'Increase',
      'Same': 'Persist',
      'Less': 'Decrease'
    };
    // Canvas references for Chart.js
    let canvas7Day = $state(null);
    let canvas14Day = $state(null);
    let chart7Day = null;
    let chart14Day = null;

    function getChartConfig(forecastPeriod) {
      // Filter points for the given forecast period
      const points = overlayPoints.filter(p => p.forecast === forecastPeriod);
      // Extract labels and data for the chart
      const labels = points.map(p => categoryLabels[p.category] || p.category);  // Map to human-readable labels
      const data = points.map(p => p.probability);
      const bgColors = labels.map(label => categoryColors[Object.keys(categoryLabels).find(key => categoryLabels[key] === label)]);
      const targetDate = addDays(selectedDate, forecastPeriod === '7-day' ? 6 : 13);

    // Return the complete Chart.js config
      return {
        type: 'pie',
        data: {
          labels: labels,
          datasets: [{
            data: data,
            backgroundColor: bgColors,
            borderWidth: 1
          }]
        },
        options: {
          responsive: true,
          plugins: {
            legend: { 
              position: 'bottom',
            labels: {
              font: {
                size: 14
              }
            }
            },
            title: {
              display: true,
              text: `${forecastPeriod} Forecast (${targetDate})`,
              font: { size: 16 }
            },
            subtitle: {
              display: true,
              text: getChartSubtitle(forecastPeriod),
              font: { size: 13 },
              padding: { bottom: 10 }
            },
            tooltip: { // Needs to be inside the plugins object
              bodyFont: {
                size: 14
              },
              callbacks: {
                title: () => '',
                label: function(context) {
                  console.log('afterLabel context:', context);
                  const value = context.raw || context.parsed;
                  const label = context.label.toLowerCase();
                  const period = forecastPeriod === '7-day' ? '7 days' : '14 days';
                  // return `According to the NRCC model, there is a ${value.toFixed(1)}% chance streamflow will ${label} in ${period}.`;
                  // Return an array to create line breaks
                  return [
                    'According to the NRCC model,',
                    `there is a ${value.toFixed(1)}% chance streamflow`,
                    `will ${label} in ${period}.`
                  ];
                }
              }
            }
          }
        }
      };
    }

$effect(() => {
    if (!browser) return;  // Only run on client
    
    // Watch for changes to overlayPoints
    overlayPoints;
    
    // Import Chart.js only when needed
    import('chart.js/auto').then(({ default: Chart }) => {
      if (!canvas7Day || !canvas14Day) {
          console.warn('Canvas elements not ready:', { canvas7Day, canvas14Day });
          return;
      }
      
      if (overlayPoints.length === 0) {
          console.warn('No overlay points loaded yet');
          return;
      }

    try {
        // Debug: log what we're trying to render
        const config7Day = getChartConfig('7-day');
        const config14Day = getChartConfig('14-day');
        
        console.log('7-day config:', config7Day);
        console.log('14-day config:', config14Day);
        
        // Validate we have data
        if (config7Day.data.labels.length === 0 || config14Day.data.labels.length === 0) {
            console.warn('Empty chart data - no points matched forecast periods');
            return;
        }

        chart7Day?.destroy();
        chart14Day?.destroy();
        
        chart7Day = new Chart(canvas7Day, config7Day);
        chart14Day = new Chart(canvas14Day, config14Day);
        console.log('Charts created successfully');
        
    } catch (error) {
        console.error('Chart initialization error:', error);
    }
  });
});
  
let forecastJson = $state(null);
let forecastSources = $state([]);
let forecastError = $state('');

$effect(() => {
  if (!stream) {
    forecastJson = null;
    forecastSources = [];
    return;
  }

  let cancelled = false;

  (async () => {
    try {
      forecastError = '';
      const data = await getPrecipjson(stream.usgs_id, selectedDate);
      if (!cancelled) {
        forecastJson = data;
        // Extract the array of forecast sources
        forecastSources = Array.isArray(data) ? data : data.data || [];
      }
    } catch (err) {
      if (!cancelled) {
        forecastError = 'Failed to load precipitation forecast data';
        forecastJson = null;
        forecastSources = [];
      }
    }
  })();

  return () => {
    cancelled = true;
  };
});

function getForecastTypeLabel(forecastType: string): string {
  const typeMap: Record<string, string> = {
    'wpc': 'WPC',
    'p10': 'ECMWF P10',
    'p90': 'ECMWF P90',
    'mean': 'ECMWF Mean',
    'control': 'ECMWF Control'
  };
  return typeMap[forecastType] || forecastType.toUpperCase();
}

let forecastByType = $derived.by(() => {
  if (!forecastSources.length) return {};
  
  const grouped = {};
  forecastSources.forEach(item => {
    if (!grouped[item.forecast_type]) {
      grouped[item.forecast_type] = {};
    }
    grouped[item.forecast_type][item.period] = item;
  });
  
    // Combine WPC (7-day) with Control (14-day)
  const combined = [];
  if (grouped['wpc'] || grouped['control']) {
    combined.push({
      label: 'WPC/CFS',
      key: 'wpc_control',
      '7-day': grouped['wpc']?.['7-day'],
      '14-day': grouped['cfs']?.['14-day']
    });
  }
  
  // Add other forecast types
  ['p10', 'p90', 'mean', 'control'].forEach(type => {
    if (grouped[type]) {
      combined.push({
        label: getForecastTypeLabel(type),
        key: type,
        '7-day': grouped[type]?.['7-day'],
        '14-day': grouped[type]?.['14-day']
      });
    }
  });
  
  return combined;
});
function setUsgsTooltipFromElement(el: HTMLElement, bar: UsgsForecastBar) {
  hoveredUsgsBar = bar;
  const rect = el.getBoundingClientRect();
  usgsTooltipX = rect.left + rect.width / 2;
  usgsTooltipY = rect.top - 12;
}

function handleUsgsFocus(e: FocusEvent, bar: UsgsForecastBar) {
  setUsgsTooltipFromElement(e.currentTarget as HTMLElement, bar);
}

function handleUsgsKeydown(e: KeyboardEvent, bar: UsgsForecastBar) {
  if (e.key === 'Enter' || e.key === ' ') {
    setUsgsTooltipFromElement(e.currentTarget as HTMLElement, bar);
    e.preventDefault();
  }
}
//adding download notice for bulk download
let downloadNotice = $state('');

function downloadCurrentStreamCsv() {
  if (!stream || !forecastSources.length) return;

  const headers = ['stream_id', 'stream_name', 'issue_date', 'forecast_type', 'period', 'precip_inches', 'precip_mm'];
  const rows = forecastSources.map((item: any) => [
    stream.usgs_id,
    `"${formatStreamName(stream.name)}"`,
    selectedDate,
    item.forecast_type,
    item.period,
    item.precip_inches ?? '',
    item.precip_mm ?? ''
  ]);

  const csvContent = [headers.join(','), ...rows.map((r: any[]) => r.join(','))].join('\n');
  const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
  const url = URL.createObjectURL(blob);

  const link = document.createElement('a');
  link.href = url;
  link.download = `${stream.usgs_id}_precip_forecasts_${selectedDate}.csv`;
  link.click();
  URL.revokeObjectURL(url);
}

function handleAllStreamsDownload() {
  downloadNotice = 'Bulk download for all streams & scenarios is planned for the next release — let us know if CSV or NetCDF/JSON is preferred!';
  setTimeout(() => {
    downloadNotice = '';
  }, 6000);
}

function addDays(dateStr: string, days: number): string {
  const [year, month, day] = dateStr.split('-').map(Number);
  const d = new Date(year, month - 1, day);
  d.setDate(d.getDate() + days);
  return d.toISOString().slice(0, 10);
}

function getChartSubtitle(forecastPeriod: string): string {
  if (selectedPrecipLabel.includes('Weather Prediction Center') && selectedPrecipLabel.includes(',')) {
    const [wpcPart, cfsPart] = selectedPrecipLabel.split(',').map((s) => s.trim());
    return forecastPeriod === '7-day' ? wpcPart : cfsPart;
  }
  return selectedPrecipLabel;
}
</script>




<svelte:window onkeydown={(e) => e.key === 'Escape' && (showPrecipInfo = false)} />

{#if stream}
  <div class="precip-forecast-page">
    <nav class="tabs">
        <a class="tab" href="/streams/{streamId}">Forecast</a>
        <a class="tab" href="/streams/{streamId}/precipitation">Precipitation Comparison</a>
        <a class="tab" href="/streams/{streamId}/performance">Performance</a>
    </nav>
    <h1>{formatStreamName(stream.name)} — Precipitation forecast comparison</h1>

  <div class="dashboard-container">
    <!-- Left Side: Table -->
    <!-- <div class="table-panel">
      <h2>Precipitation Forecast</h2> 
        <img
          src="/images/table_placeholder.png"
          alt="Placeholder comparison table"
          class="table-placeholder"
        />
      </div> -->
      <div class="table-container">
        {#if forecastJson}
          <!-- <h2>Precipitation Forecast</h2> -->
           <div class="table-header">
            <h2>Precipitation Forecast</h2>
            <button
              type="button"
              class="info-btn"
              aria-label="Precipitation forecast acronym definitions"
              onclick={() => (showPrecipInfo = true)}
            >
              i
            </button>
          </div>
          <p>Forecast Issue Date: {selectedDate}</p>

          {#if forecastSources.length > 0}
            <table>
              <thead>
                <tr>
                  <th>Forecast Source</th>
                  <th>7-day Precipitation</th>
                  <th>14-day Precipitation</th>
                </tr>
              </thead>
              <tbody>
                {#each forecastByType as row}
                <tr class:highlighted={row.key === selectedPrecipOption || 
                                      (row.key === 'wpc_control' && (selectedPrecipOption === 'wpc' || selectedPrecipOption === 'cfs'))}>
                  <td>{row.label}</td>
                  <td>
                    {#if row['7-day']}
                      <!-- {row['7-day'].precip_mm.toFixed(2)} mm / {row['7-day'].precip_inches.toFixed(2)} in -->
                       {row['7-day'].precip_inches.toFixed(2)} in
                    {:else}
                      N/A
                    {/if}
                  </td>
                  <td>
                    {#if row['14-day']}
                      <!-- {row['14-day'].precip_mm.toFixed(2)} mm / --> {row['14-day'].precip_inches.toFixed(2)} in
                    {:else}
                      N/A
                    {/if}
                  </td>
                </tr>
              {/each}
            </tbody>
            </table>
            <div class="download-links">
              <p>
                <button type="button" class="link-btn" onclick={downloadCurrentStreamCsv}>
                  Click here to download forecasts for this stream and scenarios (CSV)
                </button>
              </p>
              <p>
                <button type="button" class="link-btn" onclick={handleAllStreamsDownload}>
                  Click here to download forecasts for all streams and scenarios
                </button>
              </p>
              {#if downloadNotice}
                <p class="download-notice">{downloadNotice}</p>
              {/if}
            </div>
          {:else}
            <p>No forecast data available</p>
          {/if}
        {:else}
          <p>Loading forecast data...</p>
        {/if}
      </div> <!-- Close table-container -->
    
    <!-- Right Side: Pie Charts -->
    <div class="charts-section">
      <h2>Streamflow Trajectory Probability</h2>
      <div class="charts-wrapper">
        <div class="chart-container">
          <canvas bind:this={canvas7Day}></canvas>
        </div>
        <div class="chart-container">
          <canvas bind:this={canvas14Day}></canvas>
        </div>
      </div>
    </div>
  </div> <!-- Close dashboard-container -->

    <div class="controls-panel">
      <div class="date-selector">
          <label for="date-select">Select Forecast Date:</label>
          <select id="date-select" bind:value={selectedDate}>
              {#each availableDates as date}
                  <option value={date}>{date}</option>
              {/each}
          </select>
      </div>
  
      <!-- Precipitation option selector dropdown -->
      <div class="date-selector">
        <label for="precip-select">Select Precipitation Option:</label>
        <select id="precip-select" bind:value={selectedPrecipOption}>
            {#each precipOptions as option}
                <option value={option.key}>{option.label}</option>
            {/each}
        </select>
      </div>
    </div>

    <!-- Forecast image -->
    <!-- <div class="forecast-figure">
      <img 
          src={forecastImagePath} 
          alt="Forecast for {stream.name} on {selectedDate} using {selectedPrecipOption} precipitation forecast"
          onerror={handleImageError}
          class="forecast-image"
      />
        <img
          src="/images/legends/combo_streamflow_percent_with_description.png"
          alt="Forecast legend"
          class="legend-image"
      />
    </div> -->
        <div class="forecast-image-wrap">
            <img
                src={forecastImagePath}
                alt="Forecast for {stream.name}"
                class="forecast-image"
                onerror={handleImageError}
            />

            {#if overlayPoints.length > 0 && imageVariant !== 'placeholder'}
                <div class="probability-overlay" aria-hidden="true">
                {#each overlayPoints as point}
                    <div
                    class="probability-label"
                    style={"left:" + point.x_pos + "%; top:" + point.y_pos + "%;"}
                    title={point.category + ": " + point.probability + "%"}
                    >
                    {Math.round(point.probability)}%
                    </div>
                {/each}
                </div>
            {/if}
            {#if overlayZones.length > 0 && imageVariant !== 'placeholder'}
                <div class="hotspot-layer" aria-hidden="true">
                    {#each overlayZones as zone}
                    <div
                        class="hotspot"
                        role="button"
                        tabindex="0"
                        style={
                        "left:" + zone.rect.x + "%; " +
                        "top:" + zone.rect.y + "%; " +
                        "width:" + zone.rect.w + "%; " +
                        "height:" + zone.rect.h + "%;"
                        }
                        onmouseenter={(e) => {
                        hoveredZone = zone;
                        const rect = e.currentTarget.getBoundingClientRect();
                        tooltipX = rect.left + rect.width / 2;
                        tooltipY = rect.top - 12;
                        }}
                        onmouseleave={() => {
                        hoveredZone = null;
                        }}
                    >
                    </div>
                    {/each}
                </div>
                {/if}
            {#if usgsBars.length > 0 && imageVariant !== 'placeholder'}
              <div class="usgs-hover-layer" aria-hidden="true">
                {#each usgsBars as bar}
                  <div
                    class="usgs-hover-target"
                    role="button"
                    tabindex="0"
                    aria-label={"USGS forecast for " + bar.forecast_date}
                    style={
                      'left:' + bar.x_pos + '%;' +
                      'top:' + bar.bar_y_top + '%;' +
                      'width:' + bar.bar_width + '%;' +
                      'height:' + bar.bar_height + '%;' +
                      'transform: translateX(-50%);'
                    }
                    onmouseenter={(e) => handleUsgsEnter(e, bar)}
                    onmousemove={handleUsgsMove}
                    onmouseleave={handleUsgsLeave}
                    onfocus={(e) => handleUsgsFocus(e, bar)}
                    onblur={handleUsgsLeave}
                    onkeydown={(e) => handleUsgsKeydown(e, bar)}
                  ></div>
                {/each}
              </div>
            {/if}
            {#if hoveredZone}
            <div
                class="tooltip"
                style={"left:" + tooltipX + "px; top:" + tooltipY + "px;"}
            >
                <div class="tooltip-content">
                According to the NRCC model, there is a <strong>{hoveredZone.probability.toFixed(1)}%</strong> chance 
                streamflow will {getCategoryWord(hoveredZone.category)} in {getForecastWord(hoveredZone.forecast)} 
                {@html getDischargeText(hoveredZone.category, hoveredZone.discharge_min_cfs, hoveredZone.discharge_max_cfs)}.
                <!-- with discharge rates of <strong>{hoveredZone.discharge_min_cfs.toFixed(2)} cfs</strong> to <strong>{hoveredZone.discharge_max_cfs.toFixed(2)} cfs</strong>. -->
                </div>
            </div>
            {/if}
            {#if hoveredUsgsBar}
            <div
              class="usgs-tooltip"
              style={'left:' + usgsTooltipX + 'px; top:' + usgsTooltipY + 'px;'}
            >
            <div class="usgs-tooltip-content">
              According to the USGS forecast issued for <strong>{hoveredUsgsBar.forecast_date}</strong>,
              streamflow has a median estimate of <strong>{hoveredUsgsBar.median_cfs.toFixed(2)} cfs</strong>,
              with a likely range from <strong>{hoveredUsgsBar.lower_cfs.toFixed(2)} cfs (5th percentile)</strong> to
              <strong>{hoveredUsgsBar.upper_cfs.toFixed(2)} cfs (95th percentile)</strong>.
            </div>
          </div>
          {/if}
        </div>

        <div class="forecast-legend">
            <!-- <img
                src={forecastImagePath}
                alt="Forecast for {stream.name}"
                class="forecast-image"
                onerror={handleImageError}
            /> -->
            <img
                src={legendImagePath}
                alt="Forecast legend"
                class="legend-image"
            />
        </div>
  <a href="/" class="back-button">← Back to Map</a>
  <a href="/streams/{streamId}" class="back-button">← Back to Stream</a>


  {#if showPrecipInfo}
    <div
      class="modal-backdrop"
      role="presentation"
      onclick={() => (showPrecipInfo = false)}
    >
      <div
        class="modal-content"
        role="dialog"
        aria-modal="true"
        aria-labelledby="precip-info-title"
        onclick={(e) => e.stopPropagation()}
      >
        <div class="modal-header">
          <h3 id="precip-info-title">Precipitation Forecast Sources</h3>
          <button
            type="button"
            class="close-btn"
            aria-label="Close"
            onclick={() => (showPrecipInfo = false)}
          >
            &times;
          </button>
        </div>

        <dl class="acronym-list">
          <dt>WPC (7-day)</dt>
          <dd>
            The National Weather Service Weather Prediction Center (WPC) provides 7-day total
            precipitation forecasts.
            <a
              href="https://www.wpc.ncep.noaa.gov/qpf/day1-7.shtml"
              target="_blank"
              rel="noopener noreferrer"
            >
              Learn more ↗
            </a>
          </dd>

          <dt>CFS (14-day)</dt>
          <dd>
            The Climate Prediction Center provides 14-day total precipitation forecasts (CFS) using
            the National Centers for Environmental Prediction version 2 coupled forecast system model
            (CFSv2).
            <a
              href="https://cfs.ncep.noaa.gov/"
              target="_blank"
              rel="noopener noreferrer"
            >
              Learn more ↗
            </a>
          </dd>

          <dt>ECMWF (Control, Mean, P10, P90)</dt>
          <dd>
            The European Centre for Medium-Range Weather Forecasts (ECMWF) provides a control forecast
            and also produces an
            <a
              href="https://www.ecmwf.int/en/about/media-centre/focus/2017/fact-sheet-ensemble-weather-forecasting"
              target="_blank"
              rel="noopener noreferrer"
            >
              ensemble of 50 forecasts ↗
            </a>
            by simulations run using slightly different initial conditions and weather system
            perturbations. Here, we offer a spectrum of forecasts: the control forecast, the ensemble
            mean, as well as a low end of the distribution with the tenth percentile (p10) and the
            high end of the distribution (p90).
            <a
              href="https://www.ecmwf.int/en/about/media-centre/focus/2025/fact-sheet-sub-seasonal-and-seasonal-predictions"
              target="_blank"
              rel="noopener noreferrer"
            >
              Read more on sub-seasonal and seasonal predictions ↗
            </a>
          </dd>
        </dl>
      </div>
    </div>
  {/if}
</div>
{:else}
    <p>Stream not found</p>
{/if}


<style>
    .tabs {
        display: flex;
        gap: 8px;
        margin-bottom: 20px;
        border-bottom: 2px solid #ccc;
    }

    .tab {
        padding: 8px 16px;
        background: #f0f0f0;
        border-radius: 4px 4px 0 0;
        text-decoration: none;
        color: inherit;
    }

    .tab:hover {
        background: #e0e0e0;
    }

    
    h1 {
        font-size: 24px;
        margin-bottom: 10px;
    }
/*     
    .date-selector {
        margin: 20px 0;
    }
    
    .date-selector label {
        margin-right: 10px;
        font-weight: bold;
    }
    
    .date-selector select {
        padding: 8px 12px;
        font-size: 16px;
        border: 2px solid #ccc;
        border-radius: 4px;
    }
    
    .forecast-figure {
        display: flex;
        flex-direction: column;
        gap: 12px;
        max-width: 1200px;
        margin: 0 auto;
    }

    .forecast-image {
        width: min(100%, 1000px);
        height: auto;
        display: block;
        margin: 0 auto;
    }

    .legend-image {
        width: min(100%, 1000px);
        height: auto;
        display: block;
        margin: 0 auto;
    } */
    .precip-forecast-page {
    max-width: 100%;
    margin: 0 auto;
    padding: 5px 20px 5px 20px;
  }

.dashboard-container {
    display: flex;
    flex-wrap: wrap;
    gap: 40px;
    font-family: sans-serif;
    max-width: 100%;
    margin: 20px 0;
    padding: 0 20px;  /* Add horizontal padding instead */
  }

  /* .table-panel {
    flex: 1;
    min-width: 300px;
  } */
  .charts-section {
    flex: 1;
    min-width: 300px;
    display: flex;
    flex-direction: column;
  }

  .charts-wrapper {
    display: flex;
    gap: 20px;
    justify-content: space-around;
  }

  /* Keeps the pie charts constrained so they don't blow up in size */
  .chart-container {
    width: 350px;
    height: 350px;
    font-size: 18px;
  }

  /* .table-placeholder {
    display: block;
    width: min(100%, 700px);
    height: auto;
    border: 1px solid #d9d9d9;
    border-radius: 8px;
    background: white;
  } */
  .controls-panel {
    display: flex;
    flex-wrap: wrap;
    gap: 16px 24px;
    align-items: center;
    margin-bottom: 16px;
  }

.date-selector {
  display: flex;
  align-items: center;
  gap: 10px;
}

.date-selector label {
  font-weight: bold;
}

.date-selector select {
  padding: 8px 12px;
  font-size: 16px;
  border: 2px solid #ccc;
  border-radius: 4px;
}

.table-container table tbody tr.highlighted {
  background-color: #fff3cd;
  font-weight: 500;
}

.table-container table tbody tr.highlighted:hover {
  background-color: #ffe69c;
}

.table-container table {
  border-collapse: collapse;
  width: 100%;
}

.table-container table th,
.table-container table td {
  border-right: 1px solid #ccc;
  padding: 10px 15px;
  text-align: left;
}

.table-container table th:last-child,
.table-container table td:last-child {
  border-right: none;
}

.table-container table thead {
  background-color: #f5f5f5;
  border-bottom: 2px solid #999;
}
/* 
.forecast-figure {
  display: flex;
  flex-direction: column;
  gap: 12px;
  max-width: 1000px;
} */
    .back-button {
        display: inline-block;
        padding: 10px 20px;
        background-color: #0066cc;
        color: white;
        text-decoration: none;
        border-radius: 4px;
        margin-top: 20px;
    }
    
    .back-button:hover {
        background-color: #0052a3;
    }
       
    .forecast-legend {
        display: flex;
        flex-direction: column;
        gap: 12px;
        max-width: 100%;
        margin: 20px 0;
        padding: 0 0;
    }

    .forecast-image {
        width: 100%;
        height: auto;
        display: block;
        margin: 0 auto;
    }

    .legend-image {
        width: min(98vw, 1800px);
        height: auto;
        display: block;
        margin: 0 auto;
    }


    .forecast-image-wrap {
    position: relative;
    width: 100%;      /* Changed from min(98vw, 1800px) */
    margin: 20px 0;   /* Removed auto centering */
    padding: 0 20px;  /* Add horizontal padding */
    }

    .probability-overlay {
    /* position: absolute;
    inset: 0;
    pointer-events: none; */
    display: none;
    }

    .probability-label {
    position: absolute;
    transform: translate(-50%, -50%);
    font-weight: 700;
    font-size: clamp(14px, 1.7vw, 24px);
    color: #111;
    text-shadow:
        -1px -1px 0 #fff,
        1px -1px 0 #fff,
        -1px  1px 0 #fff,
        1px  1px 0 #fff;
    white-space: nowrap;
    }

    .hotspot-layer {
    position: absolute;
    inset: 0;
    }

    .hotspot {
    position: absolute;
    cursor: pointer;
    }

    .hotspot:hover {
    background: rgba(0, 0, 255, 0.05);
    outline: 2px solid rgba(0, 0, 255, 0.3);
    }

    .tooltip {
    position: fixed;
    background: rgba(0, 0, 0, 0.92);
    color: #fff;
    padding: 12px 16px;
    border-radius: 6px;
    font-size: 18px;
    max-width: 320px;
    z-index: 1000;
    transform: translate(-50%, -100%);
    pointer-events: none;
    line-height: 1.5;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
    }

    .tooltip-content {
    white-space: normal;
    }

    .usgs-hover-layer {
  position: absolute;
  inset: 0;
  z-index: 2;
  pointer-events: none;
}

.usgs-hover-target {
  position: absolute;
  pointer-events: auto;
  cursor: pointer;
  background: rgba(255, 165, 0, 0);
}

.usgs-hover-target:hover {
  background: rgba(255, 165, 0, 0.18);
  outline: 1px solid rgba(255, 165, 0, 0.8);
}

.usgs-tooltip {
  position: fixed;
  background: rgba(20, 20, 20, 0.92);
  color: #fff;
  padding: 10px 12px;
  border-radius: 6px;
  font-size: 18px;
  max-width: 340px;
  z-index: 1200;
  transform: translate(-50%, -100%);
  pointer-events: none;
  line-height: 1.4;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
  white-space: nowrap;
}

.usgs-tooltip-content {
  white-space: normal;
}

.table-header {
  display: flex;
  align-items: center;
  gap: 8px;
}

.info-btn {
  width: 24px;
  height: 24px;
  border-radius: 50%;
  border: 1.5px solid #0066cc;
  background: #fff;
  color: #0066cc;
  font-weight: 700;
  font-style: italic;
  font-family: Georgia, serif;
  font-size: 14px;
  line-height: 1;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.info-btn:hover {
  background: #0066cc;
  color: #fff;
}

.modal-backdrop {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 2000;
}

.modal-content {
  background: #fff;
  border-radius: 8px;
  padding: 20px 24px;
  max-width: 520px;
  width: 90%;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.25);
}

.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid #e0e0e0;
  padding-bottom: 10px;
  margin-bottom: 14px;
}

.modal-header h3 {
  margin: 0;
  font-size: 18px;
}

.close-btn {
  background: none;
  border: none;
  font-size: 24px;
  line-height: 1;
  cursor: pointer;
  color: #555;
  padding: 0 4px;
}

.close-btn:hover {
  color: #000;
}

.acronym-list {
  margin: 0;
}

.acronym-list dt {
  font-weight: 700;
  margin-top: 12px;
}

.acronym-list dd {
  margin: 4px 0 0 0;
  color: #333;
  line-height: 1.45;
}

.acronym-list a {
  color: #0066cc;
  margin-left: 4px;
}

.download-links {
  margin-top: 12px;
  font-size: 14px;
  line-height: 1.5;
}

.download-links p {
  margin: 4px 0;
}

.link-btn {
  background: none;
  border: none;
  padding: 0;
  color: #0066cc;
  text-decoration: underline;
  font: inherit;
  cursor: pointer;
  text-align: left;
}

.link-btn:hover {
  color: #004999;
}

.download-notice {
  margin-top: 6px;
  padding: 6px 10px;
  background: #eef6ff;
  border-left: 3px solid #0066cc;
  color: #1a3b5c;
  font-size: 15px;
  border-radius: 3px;
}
</style>
