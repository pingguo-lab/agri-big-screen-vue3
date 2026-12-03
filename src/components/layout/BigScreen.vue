<template>
  <div class="page">
    <!-- 顶部标题条 -->
    <div class="page-top" :style="topStyle">
      <div class="title">{{ title }}</div>
      <slot name="top-extra" />
    </div>

    <!-- 中部三栏 -->
    <div class="page-content">
      <div class="left"><slot name="left" /></div>
      <div class="center" style="position: relative"><slot name="center" /></div>
      <div class="right"><slot name="right" /></div>
    </div>

    <!-- 底部三栏 -->
    <div class="page-bottom">
      <div class="bottom-left"><slot name="bottom-left" /></div>
      <div class="bottom-center"><slot name="bottom-center" /></div>
      <div class="bottom-right"><slot name="bottom-right" /></div>
    </div>
  </div>
</template>

<script setup>
/**
 * 大屏公共骨架（三段式布局）
 * 用法：
 *   <BigScreen title="xxx">
 *     <template #left>…</template> … <template #bottom-right>…</template>
 *   </BigScreen>
 */
defineProps({
  title: { type: String, default: "" },
  // 允许个别页面微调顶部高度（例如奉新页原来是 height: 4%）
  topStyle: { type: [Object, String], default: () => ({}) },
});
</script>

<style>
/* 布局骨架必须是全局样式：
   slot 内容由父组件编译（带父组件 scopeId），而 .page/.left/.center 等容器由本组件渲染，
   若用 scoped，两边 scopeId 不一致会导致布局样式失效。 */
@import url("../../style/screenPage.css");
</style>
