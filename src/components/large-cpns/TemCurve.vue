<template>
  <div class="border">
    <div class="chart-curve" ref="curve"></div>
  </div>
</template>

<script setup>
/**
 * 温度折线（组合式 API 版）
 * 相比选项式版本顺手修了两个老问题：
 *   1. resize 监听只注册一次（原来每 1 秒 showChartData 都会 addEventListener 一次，从不移除）
 *   2. 卸载时 dispose 图表 + 移除监听 + 清定时器
 */
import { ref, onMounted, onBeforeUnmount, markRaw } from "vue";
import * as echarts from "echarts";

const props = defineProps({
  cAirTem: { type: Array, default: () => [] },
  cSoilTem: { type: Array, default: () => [] },
  cTemTime: { type: Array, default: () => [] },
});

const curve = ref(null);

let chart = null;
let timer = null;

const airTemData = ref([]);
const soilTemData = ref([]);
const temTime = ref([]);

function initTem() {
  airTemData.value = (props.cAirTem || []).slice(0, 10).reverse();
  soilTemData.value = (props.cSoilTem || []).slice(0, 10).reverse();
  temTime.value = (props.cTemTime || []).slice(0, 10).reverse();
}

function showChartData() {
  if (!chart) chart = markRaw(echarts.init(curve.value, "chalk"));

  chart.setOption({
    color: ["#25D6BC", "#FA1F2B", "#009AFD"],
    tooltip: { trigger: "axis" },
    label: { show: false, position: "top", color: "#fff" },
    legend: { right: 10, top: 0, data: ["空气温度", "土壤温度"] },
    grid: { top: "30%", left: "3%", right: "10%", bottom: "1%", containLabel: true },
    animation: true,
    animationDuration: 1500,
    animationEasing: "cubicInOut",
    xAxis: { type: "category", name: "时刻", data: temTime.value },
    yAxis: {
      type: "value",
      name: "单位：℃",
      splitLine: { show: true },
      axisLine: { show: false },
    },
    series: [
      {
        name: "空气温度",
        type: "line",
        xAxisIndex: 0,
        yAxisIndex: 0,
        data: airTemData.value,
        areaStyle: {
          normal: {
            color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [
              { offset: 0, color: "rgba(218, 57, 20, 0.3)" },
              { offset: 0.8, color: "rgba(218, 57, 20, 0)" },
            ], false),
            shadowColor: "rgba(0, 0, 0, 0.1)",
            shadowBlur: 10,
          },
        },
        smooth: true,
      },
      {
        name: "土壤温度",
        type: "line",
        lineStyle: { normal: { type: "dotted" } },
        xAxisIndex: 0,
        yAxisIndex: 0,
        data: soilTemData.value,
        areaStyle: {
          normal: {
            color: new echarts.graphic.LinearGradient(0, 0, 0, 1, [
              { offset: 0, color: "rgba(232, 190, 49, 0.3)" },
              { offset: 0.8, color: "rgba(232, 190, 49, 0)" },
            ], false),
            shadowColor: "rgba(0, 0, 0, 0.1)",
            shadowBlur: 10,
          },
        },
        smooth: true,
      },
    ],
  });
}

function onResize() {
  if (chart) chart.resize();
}

onMounted(() => {
  initTem();
  showChartData();
  window.addEventListener("resize", onResize);   // 只注册一次
  timer = setInterval(() => {
    initTem();
    showChartData();
  }, 1000);
});

onBeforeUnmount(() => {
  clearInterval(timer);
  window.removeEventListener("resize", onResize);
  if (chart) {
    chart.dispose();
    chart = null;
  }
});
</script>

<style>
.chart-curve {
  width: 100%;
  height: 100%;
}
</style>
