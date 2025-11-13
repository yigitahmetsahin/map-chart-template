<template>
  <div id="container">
    <div id="chart"></div>
  </div>
</template>

<script setup lang="ts">
import * as echarts from 'echarts/core';
import {
  TitleComponent,
  ToolboxComponent,
  TooltipComponent,
  VisualMapComponent,
  GeoComponent,
} from 'echarts/components';
import { MapChart } from 'echarts/charts';
import { CanvasRenderer } from 'echarts/renderers';
import { onMounted } from 'vue';

echarts.use([
  TitleComponent,
  ToolboxComponent,
  TooltipComponent,
  VisualMapComponent,
  GeoComponent,
  MapChart,
  CanvasRenderer,
]);

onMounted(async () => {
  const chartEl = document.getElementById('chart');
  if (chartEl) {
    const chart = echarts.init(chartEl, undefined, {
      locale: 'TR',
    });

    const response = await fetch(`./geo/Turkey.geojson`);
    const data = await response.json();
    chart.hideLoading();
    console.log(data);

    echarts.registerMap('Turkey', data);
    const option = {
      title: {
        text: 'USA Population Estimates (2012)',
        subtext: 'Data from www.census.gov',
        sublink: 'http://www.census.gov/popest/data/datasets.html',
        left: 'right',
      },
      tooltip: {
        trigger: 'item',
        showDelay: 0,
        transitionDuration: 0.2,
      },
      visualMap: {
        left: 'right',
        min: 500000,
        max: 38000000,
        inRange: {
          color: [
            '#313695',
            '#4575b4',
            '#74add1',
            '#abd9e9',
            '#e0f3f8',
            '#ffffbf',
            '#fee090',
            '#fdae61',
            '#f46d43',
            '#d73027',
            '#a50026',
          ],
        },
        text: ['High', 'Low'],
        calculable: true,
      },
      toolbox: {
        show: true,
        //orient: 'vertical',
        left: 'left',
        top: 'top',
        feature: {
          dataView: { readOnly: false },
          restore: {},
          saveAsImage: {},
        },
      },
      series: [
        {
          name: 'Turkey PopEstimates',
          type: 'map',
          roam: true,
          map: 'Turkey',
          emphasis: {
            label: {
              show: true,
            },
          },
          data: [
            { name: 'Ankara', value: 4822023 },
            { name: 'İstanbul', value: 731449 },
          ],
        },
      ],
    };

    chart.setOption(option);
  }
});
</script>
<style scoped lang="scss">
#container {
  width: 100%;
  height: 100%;
}

#chart {
  position: absolute;
  width: 100%;
  height: 100%;
}
</style>
