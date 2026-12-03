# 第 04 课（Vue 3 版）· Vue 2 → Vue 3 语法精讲

> 例子的"改前 / 改后"全部来自本项目真实代码，可在 `D:\projects\jinggangshan-vue3` 对照查看。
> 本课目标不是背 API，而是理解**三个根上的变化**，剩下都是查表。

---

## 一、先理解"根"上的三个变化

语法差异都是这三个变化的表象。

### 1.1 全局构造函数 → 应用实例

```js
// Vue 2：全局只有一个 Vue，配置挂在它身上（全局污染）
import Vue from "vue";
Vue.use(ElementUI);
Vue.prototype.$get = getRequest;
new Vue({ router, store, render: (h) => h(App) }).$mount("#app");

// Vue 3：每个应用一个独立实例
import { createApp } from "vue";
const app = createApp(App);
app.use(ElementPlus);
app.config.globalProperties.$get = getRequest;
app.mount("#app");
```

为什么改：Vue 2 里一个页面改了 `Vue.prototype`，全站都受影响；同一页面也不能跑两个配置不同的应用。
Vue 3 把配置收进实例，互不干扰。

### 1.2 选项式 API **没有**被废弃

本项目 100% 仍是选项式（`data / methods / mounted`），迁移时**一行写法都没改**，只改了钩子名。

> "Vue 3 = 组合式 API" 是误解。组合式是**可选**的，迁移第一原则是**能不动就不动**。

### 1.3 响应式：`defineProperty` → `Proxy`（会咬人的一条）

| | Vue 2 | Vue 3 |
|---|---|---|
| 实现 | `Object.defineProperty` | `Proxy` |
| 新增属性 | ❌ 检测不到，必须 `$set` | ✅ 直接赋值 |
| 删除属性 | ❌ 必须 `$delete` | ✅ `delete` |
| 数组下标 | ❌ 检测不到 | ✅ 可以 |
| 代价 | —— | **对象会被包一层，class 实例也不例外** |

最后一行就是本项目两个 bug 的根因（第五节详讲）。

---

## 二、12 条语法对照（速查）

| # | Vue 2 | Vue 3 | 本项目处理 |
|---|---|---|---|
| 1 | `new Vue({...}).$mount()` | `createApp(App).use(...).mount()` | 入口重写 |
| 2 | `Vue.prototype.$x` | `app.config.globalProperties.$x` | 7 个方法 |
| 3 | `Vue.use(插件)` | `app.use(插件)` | ElementPlus 等 |
| 4 | `Vue.use(组件)` | `app.component("x", 组件)` | 20 处 |
| 5 | `new VueRouter({mode:"hash"})` | `createRouter({history: createWebHashHistory()})` | 路由重写 |
| 6 | `new Vuex.Store({...})` | `createStore({...})` | 换一个词 |
| 7 | `beforeDestroy` / `destroyed` | `beforeUnmount` / `unmounted` | 26 处 |
| 8 | `slot="footer"` | `<template #footer>` | 3 处 el-dialog |
| 9 | `:visible.sync="x"` | `v-model="x"` | 3 处 |
| 10 | `$set(obj, k, v)` | `obj[k] = v` | 4 处 |
| 11 | 单根节点 | 允许多根（Fragment） | 未使用 |
| 12 | `v-model` 默认 prop `value` | 默认 `modelValue` | 仅 element 组件，未受影响 |

### 要展开的三条

**① 入口（第 1~4 条一起看）**

```js
// Vue 2
import Vue from "vue";
Vue.use(ElementUI);
Vue.use(borderBox8);          // 给"组件"装插件
Vue.prototype.$get = getRequest;
new Vue({ router, store, render: (h) => h(App) }).$mount("#app");

// Vue 3
import { createApp } from "vue";
const app = createApp(App);
app.use(ElementPlus);                                  // 插件
app.component("dv-border-box-8", BorderBox8);          // 组件必须用 component
app.config.globalProperties.$get = getRequest;
app.mount("#app");
```

**② 具名插槽（第 8 条）**

```html
<!-- Vue 2 -->
<div slot="footer" class="dialog-footer"><el-button>取消</el-button></div>

<!-- Vue 3 -->
<template #footer>
  <div class="dialog-footer"><el-button>取消</el-button></div>
</template>
```

> 必须改的原因：Vue 3 里 `slot="footer"` 只是一个普通 HTML attribute，插槽不生效，弹窗按钮会跑到 body 外面。

**③ `$set` 消失（第 10 条）**

```js
// Vue 2：给对象新增 key，直接赋值不触发更新
this.$set(this.doData, topicId, arr);
// Vue 3：Proxy 能感知新增属性
this.doData[topicId] = arr;
```

---

## 三、兼容层：3 个 Vue 2 专用库怎么处理

这是迁移里**真正的工作量**。原则：**优先让模板零改动**。

| 原依赖 | 问题 | 方案 | 代价 |
|---|---|---|---|
| `vue-awesome-swiper` 3 | Vue 2 插件（`Vue.use` + `$children`） | 自研 `compat/swiper.js`（约 100 行）：支持原 `:options` 写法、autoplay/loop/箭头 | 无触摸滑动、无分页点 |
| `@jiaminghi/data-view` | 无 Vue 3 版本 | 换成社区移植版 **`@kjgl77/datav-vue3`**（组件名/props 一致） | 无（视觉完整恢复） |
| `vue-seamless-scroll` | Vue 2 插件 | 自研 `compat/seamless-scroll.js`（约 20 行，退化成可滚动容器） | 无滚动动画 |

### 3.1 兼容层的写法（关键是"对外 API 不变"）

```js
// src/compat/data-view.js
import { BorderBox1, BorderBox8, …, Decoration5 } from "@kjgl77/datav-vue3";
import "@kjgl77/datav-vue3/dist/style.css";

// 老的驼峰 import 继续可用
export const borderBox8 = BorderBox8;
export const decoration5 = Decoration5;

// 模板里的 <dv-border-box-8> 也继续可用
const registry = [
  ["dv-border-box-1", BorderBox1],
  ["dv-border-box-8", BorderBox8],
  // …
];
export default { install(app) { registry.forEach(([n, c]) => app.component(n, c)); } };
```

页面里一行没改：`<dv-border-box-8>`、`import { borderBox8 }` 都照旧。

### 3.2 移植版有个坑：`scroll-board` 行为不一致

`@kjgl77/datav-vue3` 的滚动表默认行高会撑满容器、表头错位。
所以**边框用移植版，滚动表自己写**（`compat/data-view.js` 里的 `ScrollBoard` 约 100 行），
按原库的配置字段实现：`header / data / rowHeight / rowNum / oddRowBGC / headerBGC / waitTime`。

> 教训：**不要为了"少写代码"而忍受行为不一致的库**。视觉组件可以换，交互组件要可控。

---

## 四、`markRaw`：Proxy 咬人的地方（本课重点）

### 4.1 现象

迁移后 `/#/fish` 的图表直接崩：

```
Uncaught TypeError: Cannot read properties of undefined (reading 'type')
    at LineView.render (echarts/lib/chart/line/LineView.js)
```

### 4.2 根因

```js
data() {
  return { myChart: null };        // ← 进了响应式系统
},
methods: {
  initChart() {
    this.myChart = this.$echarts.init(this.$refs.curve, "chalk");   // ← 实例被 Proxy 包住
  },
}
```

Vue 3 判断"要不要包 Proxy"用 `Object.prototype.toString` 的结果。
ECharts 实例是 `new ECharts(...)` 出来的 **class 实例**，`toString()` 仍是 `"[object Object]"` → **被当成普通对象代理了**。

一旦被代理，ECharts 内部访问 `this._model`、`this._chartsViews` 等私有字段拿到的是代理层，
`instanceof` 和内部缓存全乱 → 渲染时读到 `undefined.type`。

**Vue 2 为什么不炸**：`defineProperty` 只处理**声明时就存在**的属性，
ECharts 的私有字段是运行期才加的，Vue 2 根本不会碰。

### 4.3 修法

```js
import { markRaw } from "vue";

this.myChart = markRaw(this.$echarts.init(this.$refs.curve, "chalk"));
//             ^^^^^^^^ 告诉 Vue：这个对象不要代理
```

本项目 **29 个图表组件**全部加了；Three.js 的 `scene/camera/renderer` 也加了。

### 4.4 通用规则（记这一条就够）

> **凡是"第三方实例"（ECharts / Three.js / 地图 / 播放器 / 编辑器），放进 `data` 前一律 `markRaw`。**

### 4.5 反例：为什么首页卡片不需要 `markRaw`

```js
// 卡片里：局部变量，没进 data() → 不会被代理
let myChart = echarts.init(this.$refs.echartInfo);
```

> **问题不在"用了 ECharts"，而在"实例进没进响应式系统"。**

---

## 五、迁移中修的 4 个真实缺陷

| # | 缺陷 | 根因 | 修法 |
|---|---|---|---|
| 1 | 导出接口**从不带 token** | `config.url == "…/api/v1/export"` 全等比较，实际请求是 `…/allMsg/export` | 后缀匹配 + 空值判断 |
| 2 | 鱼塘页图表**崩溃** | ECharts 实例被 Proxy 代理 | `markRaw`（29 个组件） |
| 3 | **3D 场景不显示** | 兼容层用内联 `height:100%`，覆盖了页面 `.box-left-top{height:150px}`，把 3D 容器挤出可视区 | 尺寸改由 class 控制（换 datav-vue3 后彻底解决） |
| 4 | mqtt **构建失败** | webpack 5 不再 polyfill `url`/`buffer` | 改用 `mqtt/dist/mqtt.min.js` |

> 第 3 个最值得讲：我一开始误判为"响应式代理"，最后靠**给 canvas 强制红色清屏**才确认是 CSS 层叠问题。

---

## 六、组合式 API 长什么样（可选进阶）

本项目迁移时**没有**改写成组合式，但你应该知道怎么写。同一个图表组件：

```vue
<script setup>
import { ref, onMounted, onBeforeUnmount, watch } from "vue";
import { useEcharts } from "@/composables/useEcharts";

const props = defineProps({
  cAirTem: { type: Array, default: () => [] },
  cTemTime: { type: Array, default: () => [] },
});

const curveRef = ref(null);
const { chart } = useEcharts(curveRef, "chalk");

function render() {
  chart.value.setOption({
    xAxis: { type: "category", data: [...props.cTemTime].slice(0, 10).reverse() },
    series: [{ type: "line", data: [...props.cAirTem].slice(0, 10).reverse() }],
  });
}

onMounted(render);
watch(() => props.cAirTem, render);   // 数据变了才重绘
</script>
```

抽出来的 `useEcharts`（20 行）顺手修掉了原项目的老问题：

```js
export function useEcharts(elRef, theme = "chalk") {
  const chart = ref(null);
  let onResize = null;

  onMounted(() => {
    chart.value = markRaw(echarts.init(elRef.value, theme));   // ★ markRaw
    onResize = () => chart.value && chart.value.resize();
    window.addEventListener("resize", onResize);               // 只加一次
  });

  onBeforeUnmount(() => {
    window.removeEventListener("resize", onResize);            // 记得移除
    chart.value && chart.value.dispose();
  });

  return { chart };
}
```

> 对比原版：每个组件**每秒** `addEventListener("resize")` 一次且从不移除 —— 开 10 分钟就有 600 个监听器。

---

## 七、迁移检查清单（照着全局搜）

| 搜索关键词 | 处理 |
|---|---|
| `Vue.prototype` | → `app.config.globalProperties` |
| `Vue.use(` | 插件 → `app.use`；组件 → `app.component` |
| `new VueRouter` / `mode: "hash"` | → `createRouter` + `createWebHashHistory` |
| `new Vuex.Store` | → `createStore` |
| `beforeDestroy` / `destroyed` | → `beforeUnmount` / `unmounted` |
| `slot="` | → `<template #name>` |
| `.sync` | → `v-model:prop` |
| `$set(` / `$delete(` | 直接赋值 / `delete` |
| `$on(` / `$off(` / `$once` | 事件总线换 mitt |
| `$children` | 换 `ref` |
| `filters:` | 换 computed / 方法 |
| `this.myChart = .*echarts.init` | 加 `markRaw` |
| `import Vue from "vue"` | 删掉（Vue 3 无默认导出） |

---

## 八、自测

1. `Vue.prototype.$get` 在 Vue 3 里对应什么？模板里的 `this.$get` 要改吗？
2. 为什么 `import VueRouter from "vue-router"` 会报错？
3. `beforeDestroy` 改成什么？`beforeCreate` 要改吗？
4. `:visible.sync="x"` 在 Vue 3 里怎么写？自定义组件呢？
5. 为什么 ECharts 实例放进 `data` 会崩？再举三个同样需要 `markRaw` 的库。
6. Vue 3 还需要 `$set` 吗？为什么？

<details><summary>答案</summary>

1. `app.config.globalProperties.$get`；模板里不用改。
2. vue-router 4 只有具名导出，没有 `export default`。
3. `beforeUnmount`；`beforeCreate` 不变（组合式里改用 `setup`）。
4. `el-dialog` 用 `v-model="x"`；自定义组件用 `v-model:visible="x"`。
5. Vue 3 用 Proxy 动态代理，class 实例也会被包住，库内部私有字段访问异常。
   同类：Three.js、地图实例、视频播放器（EZUIKit）、富文本编辑器。
6. 不需要，Proxy 能感知新增/删除属性。

</details>

---

## 九、下一课

**第 05 课 · 数据清洗与轮询**：一条脏数据（字符串/空串/null/超范围值）怎么变成页面上的数字；
`updateTime()` 每次刷新都新建定时器的叠加 bug；风向 0~7 编码到角度/中文的映射设计。
