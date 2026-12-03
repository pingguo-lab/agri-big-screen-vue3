# 第 05 课 · 选项式 API → 组合式 API 迁移指南

> 目标：把项目从 `export default { data / methods / mounted }` 迁到 `<script setup>`。
> 结论先说：**能转，但不能一键全转**——`<script setup>` 里没有 `this`，
> 项目里大量使用的 `this.$get / this.$echarts / this.$store` 都会直接失效，必须改成显式 import。

---

## 一、已完成（18 个文件）

| 文件 | 说明 |
|---|---|
| `views/Error.vue` | 纯展示页 |
| `views/Home.vue` | 只有组件 import（`<script setup>` 自动注册） |
| `components/layout/BigScreen.vue` | 只有 props + 插槽 |
| `components/layout/MetricGrid.vue` | props + computed |
| `components/SiteCard.vue` | props + ref + 定时器 + ECharts + 生命周期 |
| `components/large-cpns/TemCurve.vue` | 图表组件范式（同时修了 resize 泄漏） |
| `components/*.vue` 中的 12 个卡片包装 | 只剩配置对象，最易转 |

**验证**：

- 生产构建 `DONE Build complete`
- 首页截图与转换前**逐像素一致（0.000%）**
- `/#/jinggang` 温度折线正常渲染

---

## 二、迁移对照表

| 选项式 | 组合式（`<script setup>`） |
|---|---|
| `props: { a: { type: String, default: "" } }` | `const props = defineProps({ a: { type: String, default: "" } })` |
| `data() { return { n: 0 } }` | `const n = ref(0)` |
| `data() { return { obj: {} } }` | `const obj = reactive({})` |
| `computed: { x() { return this.n * 2 } }` | `const x = computed(() => n.value * 2)` |
| `methods: { fn() {} }` | `function fn() {}`（模板里直接可用） |
| `mounted()` | `onMounted(() => {})` |
| `beforeUnmount()` | `onBeforeUnmount(() => {})` |
| `watch: { a(v) {} }` | `watch(() => props.a, (v) => {})` |
| `this.$refs.el` | `const el = ref(null)` + 模板 `ref="el"` |
| `this.$echarts` | `import * as echarts from "echarts"` |
| `this.$get` / `this.$post` | `import { getRequest, postRequest } from "@/utils/request"` |
| `this.$store` | `import { useStore } from "vuex"; const store = useStore()` |
| `this.$router` / `this.$route` | `useRouter()` / `useRoute()` |
| `this.$message` | `import { ElMessage } from "element-plus"` |
| `components: { X }` | 不需要，import 即注册 |

---

## 三、五个必须知道的坑

### 1. 没有 `this`

```js
// ❌ 在 <script setup> 里 this 是 undefined
this.$get("/mountain", { topicId: "35" });

// ✅ 改成显式 import（这也是组合式更"可追踪"的原因）
import { getRequest } from "@/utils/request";
const res = await getRequest("/mountain", { topicId: "35" });
```

> `main.js` 里挂的 `$get / $echarts / $axios` 是 **globalProperties**，只对选项式实例（`this.xxx`）可见。
> 如果一定要用，可以 `const { proxy } = getCurrentInstance()`，但**不推荐**——那等于把 `this` 又请回来了。

### 2. props 的默认值：对象/数组必须用函数

```js
// ❌ 多个实例会共享同一个对象
defineProps({ items: { type: Array, default: [] } });

// ✅
defineProps({ items: { type: Array, default: () => [] } });
```

### 3. 解构 props 会**丢失响应性**

```js
const { cAirTem } = defineProps({ cAirTem: Array });   // ❌ cAirTem 不会再更新
const props = defineProps({ cAirTem: Array });          // ✅ 用 props.cAirTem
```

> Vue 3.5 起有 `defineProps` 的响应式解构（`reactiveProps` 编译宏），但保守写法仍是 `props.xxx`。

### 4. `ref` 命名与模板 ref 一致

```js
const curve = ref(null);        // 模板里 <div ref="curve">
onMounted(() => {
  chart = markRaw(echarts.init(curve.value, "chalk"));   // .value 不能忘
});
```

### 5. 第三方实例仍然要 `markRaw`

组合式 API 不改变"响应式系统会代理 class 实例"这件事：

```js
chart = markRaw(echarts.init(el.value, "chalk"));
```

---

## 四、剩余 67 个文件的迁移计划

| 批次 | 范围 | 数量 | 难度 | 说明 |
|---|---|---|---|---|
| **A** | `components/large-cpns/*.vue`（图表） | 20 | ★ | 和 `TemCurve` 同一个模式：props → ref → echarts + 定时器 |
| **B** | `views/*/cpns/*.vue`（子图表） | 8 | ★ | 同上 |
| **C** | `views/Login`、`views/ExportPage` | 2 | ★★ | 涉及 `$axios`、`$message`、`$router`、`$store` |
| **D** | 8 个同构 `ScreenPage`（已用 BigScreen 的） | 8 | ★★★ | 需要抽 `useScreenData`（取数 + 轮询 + 风向映射） |
| **E** | 其余 `ScreenPage`（水产/鱼塘/蘑菇/丰产线/冷库/监控） | 8 | ★★★★ | 各自的业务逻辑不同，需要逐个来 |
| **F** | `Monitor/1/2`、`navView`、`coldStorage` | 5 | ★★★★ | 含 MQTT、播放器、二级页 |

### 推荐做法：先抽 composable，再转页面

以 D 批次为例，16 个大屏页都有这段重复逻辑：

```js
// composables/useScreenData.js
export function useScreenData({ topicId, timeType = "hour" }) {
  const list = ref([]);
  const record = ref(null);
  let timer = null;

  async function load() {
    const res = await getRequest("/mountain", { topicId, timeType });
    list.value = (res.data || []).slice().reverse();
    record.value = (res.data || [])[0] || null;
  }

  onMounted(() => {
    load();
    timer = setInterval(load, 300000);   // 5 分钟
  });
  onBeforeUnmount(() => clearInterval(timer));

  return { list, record, load };
}
```

页面里就变成：

```js
const { list, record } = useScreenData({ topicId: "35" });
const temp = computed(() => list.value.map(i => Number(i.temperature).toFixed(2)));
```

---

## 五、要不要转？（给决策用）

**收益**

- 逻辑可以按"功能"聚合，抽 composable 复用（16 个大屏页能省掉几千行重复）
- 类型推导友好（以后上 TypeScript 更顺）
- 没有 `this`，`this` 指向问题彻底消失

**代价**

- 项目现在能跑、能上线，全量重写的回归风险 > 收益
- 85 个文件里，真正复杂的是 16 个 ScreenPage，其它都是机械改动

**建议**：**面试项目只需转"有代表性的一小批"**（本例 18 个已够讲清），
剩下的按批次推进；如果要全转，先抽 composable 再转页面，别逐文件硬改。
