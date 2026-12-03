<template>
  <div class="current-wrap border">
    <div class="wrap" v-for="(row, ri) in rows" :key="ri">
      <div class="wrap-item" v-for="(item, i) in row" :key="i">
        <div>
          <img :src="item.icon" class="img-h2" :alt="item.label" />
        </div>
        <div class="text-h1">
          <b class="b-size">{{ item.value }}</b
          >{{ item.unit }}
        </div>
        <div class="text-h2">{{ item.label }}</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { computed } from "vue";

/**
 * 实时指标栅格：把 10 个手写的 .wrap-item 收成配置数组
 *   <MetricGrid :items="[{ icon, value, unit, label }, …]" />
 */
const props = defineProps({
  items: { type: Array, default: () => [] },
  perRow: { type: Number, default: 5 },
});

const rows = computed(() => {
  const out = [];
  for (let i = 0; i < props.items.length; i += props.perRow) {
    out.push(props.items.slice(i, i + props.perRow));
  }
  return out;
});
</script>
