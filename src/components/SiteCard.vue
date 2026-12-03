<template>
  <div class="home-container">
    <div id="example1" class="header-container">
      <div>
        <div class="project-name">
          <div class="a" style="display: flex">
            <router-link :to="to">{{ title }}</router-link>
          </div>
        </div>
        <div class="mapInfo">
          <div class="top">
            <span class="title"></span>
            <div
              class="echartInfo"
              ref="echartInfo"
              style="position: relative; margin-top: 2.5rem; width: 7rem; height: 7rem"
            ></div>
          </div>
        </div>
      </div>

      <div>
        <div class="text" style="overflow: hidden">
          <swiper :options="swiperOption">
            <swiper-slide v-for="(t, i) in texts" :key="i">
              <p>{{ t }}</p>
            </swiper-slide>
          </swiper>
        </div>
        <div class="pics">
          <div class="article-main" @mouseover="mouseOver" @mouseleave="mouseLeave">
            <img :src="images[0]" :class="v1" />
            <img :src="images[1]" :class="v2" />

            <div class="dot-view">
              <div :class="dot1"></div>
              <div :class="dot2"></div>
            </div>
            <div class="arrow-view" v-show="isActive">
              <img src="../assets/images/arrow1.png" class="arrow-left" @click="toLeft" />
              <img src="../assets/images/arrow2.png" class="arrow-right" @click="toRight" />
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
/**
 * 首页基地卡片（组合式 API 版）
 * 与选项式版本行为一一对应：地图注册、文字轮播、图片假轮播、定时器清理。
 */
import { ref, onMounted, onBeforeUnmount, markRaw } from "vue";
import * as echarts from "echarts";
import { swiper, swiperSlide } from "@/compat/swiper";

const props = defineProps({
  title: { type: String, default: "" },
  to: { type: String, default: "/" },
  mapKey: { type: String, default: "" },                      // registerMap 注册名
  mapData: { type: [Object, String], default: () => ({}) },   // GeoJSON
  region: { type: String, default: "" },                      // 要高亮的区域
  value: { type: [Number, String], default: 0 },
  texts: { type: Array, default: () => [] },
  images: { type: Array, default: () => [] },
});

const echartInfo = ref(null);

const swiperOption = {
  loop: true,
  autoplay: { delay: 10000, disableOnInteraction: false },
};

// 图片"轮播"状态：只有 1/2 两个位置，靠换 class 实现
let idx = 1;
const v1 = ref("banner wz3");
const v2 = ref("banner wz2");
const dot1 = ref("dot-1 dot-color-actived");
const dot2 = ref("dot-2 dot-color-normal");
const isActive = ref(false);

let timer = null;
let chart = null;

function applyClasses() {
  const first = idx === 1;
  v1.value = first ? "banner wz3" : "banner wz2";
  v2.value = first ? "banner wz2" : "banner wz3";
  dot1.value = first ? "dot-1 dot-color-actived" : "dot-1 dot-color-normal";
  dot2.value = first ? "dot-2 dot-color-normal" : "dot-2 dot-color-actived";
}

function next() {
  idx = idx >= 2 ? 1 : idx + 1;
  applyClasses();
}
function toLeft() {
  idx = idx <= 1 ? 2 : idx - 1;
  applyClasses();
}
function toRight() {
  idx = idx >= 2 ? 1 : idx + 1;
  applyClasses();
}
function mouseOver() {
  isActive.value = true;
  clearInterval(timer);
}
function mouseLeave() {
  isActive.value = false;
  timer = setInterval(next, 3000);
}

function initChart() {
  if (!echartInfo.value) return;
  const old = echarts.getInstanceByDom(echartInfo.value);
  if (old) old.dispose();

  // markRaw：ECharts 实例不能进响应式系统
  chart = markRaw(echarts.init(echartInfo.value));
  echarts.registerMap(props.mapKey, props.mapData);
  chart.setOption({
    series: [
      {
        type: "map",
        map: props.mapKey,
        itemStyle: { emphasis: { areaColor: "rgb(147,235,248)" } },
        label: { show: false },
        data: [{ name: props.region, value: props.value }],
      },
    ],
  });
}

onMounted(() => {
  initChart();
  timer = setInterval(next, 3000);
});

onBeforeUnmount(() => {
  clearInterval(timer);
  if (chart) {
    chart.dispose();
    chart = null;
  }
});
</script>

<style lang="less" scoped>
@import url("../style/navItem.less");
</style>
