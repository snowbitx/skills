# 前端专项代码规范（Vue 3 / React / TypeScript）

本文件聚焦前端日常最高频、最影响维护成本的结构规范。执行前先确认目标仓库用的是 Vue 3 还是 React（或纯 TS 逻辑模块），**优先遵循项目已有的技术栈惯例**（比如 Vue 项目里不要用 React 的写法，反之亦然）。

> 配套心法：所有前端规范服务于**最小读者负担（Minimize Reader Load）**。先减法后加法（先删死代码、内联薄包装层，再加抽象）；校验与判空集中在系统边界（接口/路由/存储入口），内部信任类型不做重复防御。完整执行细则见 [reader-load-playbook.md](reader-load-playbook.md)。

## 目录

1. 组件职责与拆分边界（SFC / TSX）
2. Props、Emits / 回调与 Slots / Children 设计
3. Composables（Vue）与自定义 Hooks（React）
4. 响应式副作用与生命周期清理（watch / useEffect）
5. 状态管理分层（局部 State、提升 State、Pinia / Zustand）
6. API 请求、异步竞态与 UI 四态（loading / error / empty / success）
7. TypeScript 在前端的类型规范
8. 渲染性能与样式规范（只写有收益的优化）

---

## 1. 组件职责与拆分边界（SFC / TSX）

### 一个组件什么时候该拆？
不是看“超过 200 行必须拆”，而是看以下信号（同时命中 2 个以上强烈建议拆）：
- **多块不相关状态**：组件里有 3 组以上互不相干的 `ref`/`useState`（比如同时管 `searchForm` + `modalForm` + `exportConfig`），模板不同区域分别操作它们（典型的 SRP 变化轴混杂 / 过大类）。
- **模板出现大段重复结构**：同一段 UI 结构出现 2 次以上（可以用一个子组件 + Props 替代复制粘贴）。
- **某块 UI 有独立且复杂的交互状态机**：如弹窗内的表单校验与提交、复杂级联选择器、可拖拽排序区域——有独立的内部状态和生命周期，适合独立子组件或 composable。
- **需要读中间 100 行脚本才能看懂一段模板在渲染什么**：说明模板逻辑应该被具名的 `computed`（Vue）或函数/子组件（React）表达。

### 拆组件的正确顺序（核心纪律）
**先抽纯函数 → 再抽状态与副作用（Composable/Hook） → 最后拆 UI 子组件。**
1. 纯计算（格式化金额、日期转换、字段映射、校验规则、过滤排序）：提到 `<script setup>` 外部或独立的 `.ts` 工具/领域模块（无响应式依赖，可直接单测）。
2. 带响应式状态和生命周期的逻辑（表单状态、分页请求、弹窗开关、防抖搜索）：收进 `useXxx.ts`（Vue）或自定义 Hook（React），返回明确的 `{ state, actions }` 接口。
3. UI 子组件：只接收窄 Props，发出 Emits / 回调事件，或消费父组件传入的 Slots。

### Vue 3 与 React 组件内部组织顺序

**Vue 3 `<script setup lang="ts">` 推荐垂直分层顺序**（与项目既有顺序一致即可）：
1. 类型定义（Props / Emits / Slots 接口）
2. `defineProps` / `defineEmits` / `defineSlots` / `defineModel`
3. 依赖注入（`inject`）与外部 Store / Router 获取
4. 本地响应式状态（`ref` / `reactive`）
5. 派生状态（`computed`）——不要在这里面写副作用！
6. 方法 / 事件处理函数（`handleSubmit`、`handleFilterChange`）
7. 侦听器与副作用（`watch` / `watchEffect`）
8. 生命周期钩子（`onMounted`、`onBeforeUnmount` 等）
9. `defineExpose`（如需向父组件暴露受控方法）

**React 函数组件推荐顺序**：
1. 类型定义 → `export function Xxx(props: Props)` 解构参数
2. Hooks 声明区（`useState` / `useReducer` / 自定义 Hook / `useRef`）
3. 派生值计算（普通 `const x = ...` 即可，需要缓存才 `useMemo`）
4. 事件处理函数（`handleXxx`）
5. 副作用区（`useEffect` 集中放或紧跟相关的 state，附带清晰的依赖数组和清理函数）
6. 提前返回（loading / error 的早退渲染）
7. JSX 主结构（保持模板简洁，把长分支抽成小组件或具名变量）

---

## 2. Props、Emits / 回调与 Slots / Children 设计

### 2.1 避免布尔 Props 爆炸（OCP + ISP 在前端最痛的坑）
反面典型：
```vue
<DataModal
  :is-export-mode="isExportMode"
  :is-audit-mode="false"
  :hide-footer="true"
  :show-extra-tips="true"
  :need-double-confirm="false"
/>
```
**为什么坏**：布尔组合会指数爆炸（5 个布尔 prop 理论上有 32 种状态，组件内要写 5 层嵌套 `v-if` 去处理不存在的组合）；这叫“隐式模式变体”，违背 OCP（加一个场景就加一个布尔 flag）和 ISP（调用方被迫知道所有开关）。

正面重构方向：
- 若模式互斥：用**单一枚举 prop**（`mode="export"`）或 `variant="primary"` 明确互斥状态，内部用 `Record<Mode, Config>` 驱动文案与行为。
- 若差异巨大：用**具名 Slots（Vue）/ children 或 render props（React）**让父组件自定义差异区域（头部、底部按钮区、提示区），而不是加 `showXxx` + `xxxText` + `xxxClass` 三个 prop。
- 若两个场景本质是两种业务：拆成两个语义组件（如 `<ExportDialog>` 和 `<AuditDialog>`），共享内部基础壳组件（`<BaseDialog>`）与逻辑（`useDialog`）——**组合优于配置地狱**。

### 2.2 Props 窄化与不可变（ISP）
- **只声明组件真正用到的字段**：子组件只显示用户姓名和头像，不要声明 `props: { user: UserFullProfile }` 然后在里面依赖 20 个无关字段。要么平铺最小 props（`name: string; avatarUrl: string`），要么定义窄类型 `user: Pick<User, 'id' | 'name' | 'avatarUrl'>`。
  - 好处：类型即文档、更好 mock 和单测、减少“改接口类型导致几十个展示组件报错”的连锁反应。
- **禁止直接改 Props**：
  - Vue：不要在子组件里写 `props.list.push(...)` 或 `props.form.name = ...`。双向绑定用 `defineModel()`（Vue 3.4+）或 `props.modelValue` + `emit('update:modelValue', newVal)`。
  - React：绝不直接修改 `props.xxx`；通过 `onChange(nextValue)` 通知父组件更新。
- **避免“假受控”**：组件内部又存一份 `const innerValue = ref(props.value)` 不同步回外部、又靠 watch 去同步外部 `props.value`——双向状态源极易死循环或覆盖用户输入。先想清楚它到底是**受控组件（Single Source of Truth 在外部）**还是**非受控组件（只接收 initialValue 做初始值）**，两者选一种清晰的契约。

### 2.3 Emits / 回调设计
- **语义化事件名**而非 DOM 细节：子组件点击“删除”按钮，emit `delete` 或 `confirmDelete` 并携带被删项 `id`，不要 emit `buttonClick` 让父组件猜按钮。
- 事件参数要有类型：`defineEmits<{ select: [id: string]; update: [value: FormState] }>()`。
- React 回调 props 用 `onXxx` 命名：`onSubmit`、`onSelectionChange`、`onClose`。

### 2.4 Slots / Children 组合
- 优先用 Slots（Vue）或 `children` / 具名渲染函数（React）做布局骨架（如卡片头/体/底、弹窗头部与底部），让通用壳组件保持稳定（OCP），具体业务内容交给调用方填入。
- **注意作用域插槽（Scoped Slots）**：需要父组件定制行渲染但数据来自子组件内部时，用作用域插槽把数据传给插槽（Vue `<slot :row="item">`；React `renderItem={(item) => ...}`），而不是把整个子组件的内部 state 暴露出去。

---

## 3. Composables（Vue）与自定义 Hooks（React）

### 什么时候该抽成 Composable / Hook，而不是子组件或普通函数？
- **子组件**：主要解决“UI 结构复用 + 隔离渲染区块”。
- **普通纯函数 `.ts`**：只输入数据返回数据，无响应式状态、无生命周期（如 `formatCurrency`、`validateEmail`）。
- **Composable / Hook**：封装**跨组件复用的有状态逻辑**（如 `usePagination`、`useDebounceSearch`、`useModal`、`usePolling`、`useInfiniteScroll`），或者把大组件内部一块复杂的“状态 + 副作用 + 派生计算”收拢封装（即使只在本模块用，也能让主组件只关心 UI）。

### 编写硬规范
- **命名**：统一 `use` 开头（`useOrderPolling`、`useFormValidation`）。文件名与导出函数一致（Vue: `useOrderPolling.ts`；React 默认导出或命名导出遵循项目习惯）。
- **输入兼容性与规范化**：Vue 中对外部传入的值优先支持 `MaybeRefOrGetter<T>` 并用 `toValue()` 读取（调用方传 ref、getter 或普通值都能用）；React Hook 参数尽量是基础值或稳定对象，若接收回调函数，内部用 `useRef` 保存最新回调避免闭包过期（stale closure），或明确文档说明需要 `useCallback`。
- **返回值契约**：
  - Vue：返回普通对象，内部值保持 `ref` / `computed`（如 `{ loading, list, refresh, reset }`），让调用方可以直接解构而不丢失响应式。
  - React：多值或需要字段名提示时返回对象（`{ data, isLoading, error, refetch }`，如 TanStack Query 风格），简洁的二元状态可返回元组 `const [open, setOpen] = useState(false)`。
- **内部临时状态隔离（对应 Fowler 临时字段 3.16 / 命令对象）**：如果一段轮询逻辑需要 `retryCount`、定时器 id、上次请求参数等临时变量，把它们封装在 Hook/Composable 的**函数作用域闭包**里（普通 `let` 存在 Hook 闭包内 + `useRef`/非响应式变量在不需要触发渲染时使用），不要把所有内部中间变量都暴露到返回对象里污染外部。
- **清理副作用**：所有事件监听、定时器、WebSocket、请求取消必须在作用域销毁时清理：
  - Vue：使用 `onScopeDispose`（比 `onUnmounted` 更通用，因为在组件外 `effectScope` 中调用 composable 时也能生效）或 `tryOnScopeDispose`（VueUse）；同时监听 DOM 事件用 `window.addEventListener` 后必须配对 `removeEventListener`。
  - React：`useEffect` 必须返回清理函数 `return () => { clearInterval(id); controller.abort(); }`。

---

## 4. 响应式副作用与生命周期清理（watch / useEffect 重灾区）

前端一半以上的诡异 bug（无限循环请求、内存泄漏、输入被覆盖、状态闪烁）都来自**滥用 `watch`（Vue）或 `useEffect`（React）去同步派生状态**。

### 核心铁律：能算出来就别用副作用同步！
> 来自《重构》`Replace Derived Variable with Query`（以查询取代派生变量）：派生值直接计算，不要存一个 state 再用 effect/watch 去同步它。

**错误示范（双源状态 + 手动同步）**：
```ts
// Vue：危险！props.items 变了要手动同步，computed 本来就干这事
const filteredItems = ref<string[]>([])
watch(() => props.items, (val) => {
  filteredItems.value = val.filter(i => i.active)
}, { immediate: true, deep: true })

// React：经典反模式！每次渲染先输出旧 filteredItems，effect 跑完 setFilteredItems 再触发第二次渲染
const [filteredItems, setFilteredItems] = useState<Item[]>([])
useEffect(() => {
  setFilteredItems(props.items.filter(i => i.active))
}, [props.items])
```
**正确写法（纯派生）**：
```ts
// Vue
const filteredItems = computed(() => props.items.filter(i => i.active))

// React
const filteredItems = useMemo(() => props.items.filter(i => i.active), [props.items])
// （若 filter 开销极小，直接 const filteredItems = props.items.filter(i => i.active) 更简单）
```

### Vue 的 `watch` 使用边界
- **只用于响应外部依赖触发副作用**：如路由参数 `route.query.keyword` 变化触发重新拉接口、`localStorage` 持久化同步、非响应式第三方实例（ECharts / Map）更新数据。
- 优先指定明确 getter（`watch(() => props.id, ...)`），非必要不开 `deep: true`（深度遍历大对象开销大，且回调里拿到的新旧值是同一个引用没法比对变化点）。
- 修改被监听依赖自身时要小心无限循环：绝不在 `watch(a)` 回调里无条件修改 `a`。
- 组件卸载后可能还在执行的异步回调：用 `onCleanup`（`watch(source, (val, oldVal, onCleanup) => ...)`）取消过期任务，防止旧请求覆盖新请求。

### React 的 `useEffect` 使用边界（“You Might Not Need an Effect”）
- **`useEffect` 只用于“与外部系统同步”**：网络请求（非框架库场景）、订阅外部 store/浏览器事件、操作非 React 管理的 DOM/第三方库、设置定时器。
- **以下情况不要用 `useEffect`**：
  1. 计算组件渲染需要的派生值（直接算或 `useMemo`）。
  2. 处理用户交互事件（点击提交表单 → 写在 `onClick`/`onSubmit` 事件处理器里，不要为了“等某个 state 更新后再发请求”设个 `trigger` state 再用 effect 监听它——直接在一个事件函数里顺序 `await` 即可）。
  3. 根据 props 变化重置全部表单 state（优先用 `<Child key={userId} />` 利用 key 变化自然重挂载重置内部状态，比写 effect 同步更干净可靠）。
- **React StrictMode 双执行**：开发环境下 effect 会执行“挂载 → 清理 → 再挂载”。副作用必须**幂等或可被清理函数安全取消**（使用 `AbortController`），不要假设 effect 只跑一次。
- 避免缺依赖数组或乱关 `eslint-disable-next-line react-hooks/exhaustive-deps`——那通常是状态设计错了，而不是 linter 错了。

---

## 5. 状态管理分层（局部 State → 提升 State → 全局 Store）

避免两个极端：所有状态全塞 Pinia/Redux（组件删了全局还残留脏数据，状态互相污染），或者所有状态全堆在一个顶层组件再往下传 10 层 props（prop drilling 地狱）。

按以下顺序决定状态放哪（状态归属判断法）：
1. **只在一个组件内用？** → 放该组件内部（`ref` / `useState`）。比如弹窗内部输入框草稿、下拉菜单展开与否。
2. **只有父子或邻近兄弟组件共享？** → 放在**最近的共同父组件**里（状态提升 Lift State Up），或父子双向绑定（Vue `defineModel` / React `value + onChange`）。
3. **需要跨层级深传但只限于某个大子树？** → 用 Vue `provide/inject`（建议用强类型 `InjectionKey`）或 React Context，把状态变更封装在 Provider 的接口里，不要直接裸暴露可随意改的 ref。
4. **跨页面/跨路由共享且需要全局持久或单例的业务状态？** → 放进 Pinia（Vue）或 Zustand/Redux Toolkit（React），**按业务领域切分 Store（Store Slices）**（`useCartStore`、`useAuthStore`），而不是建一个 2000 行的 `useAppStore` 存所有东西。

### Store 使用规范
- **Pinia**：解构 state/getters 必须用 `storeToRefs(store)` 保持响应式；actions 可以直接解构；不要把 store 实例作为 prop 层层传进纯展示子组件（展示组件只接收它需要的窄字段，容器组件去连 store）。
- **不要重复存储服务端缓存数据**：列表数据如果只是接口拉回来展示，放页面/composable 局部状态或请求缓存库（TanStack Query / SWR / Vue Query）管理即可；塞进全局 store 后又要手动处理缓存失效、刷新同步，复杂度翻倍。

---

## 6. API 请求、异步竞态与 UI 四态

### 请求层与组件解耦（DIP + SRP）
- 不要在组件模板按钮点击处理里到处直接 `fetch('/api/v2/order/list?...')` 并写死 URL 和参数结构。
- 建立 `api/<module>.ts` 请求层（或项目既有的 request service），组件/composable 调用语义化函数（`fetchOrderList(params)`、`submitOrder(payload)`）。
- **接口 DTO 与前端视图模型（ViewModel）分离（Split Phase 思维）**：
  - 后端返回的原始字段（下划线命名 `user_name`、嵌套深层 `res.data.data.list`、状态码 `1/2/3`）在请求层或数据转换函数里做一次归一化（camelCase、拍平结构、映射成 TS 联合类型 `'pending' | 'paid'`）。
  - 组件内部只跟干净的视图模型打交道，不在模板里写 `row.raw.data.ext_info.tag_list` 这种深链（对应 Fowler 的**过长的消息链 3.17**）。

### 异步竞态（Race Condition）防护
搜索框快速输入、切换 Tab 加载不同数据时，后发先至的旧请求会覆盖新结果：
- 方案 A（推荐通用）：每次发起新请求时取消上一次未完成的请求（`AbortController`），或在回调中比对请求序号（`const requestId = ++currentRequestId; ... if (requestId !== currentRequestId) return`）。
- 方案 B（Vue）：使用 `watch` 的 `onCleanup` 或 VueUse 的 `useFetch` 自动取消机制。
- 弹窗关闭/组件卸载后：避免对过期请求结果继续 setState 或弹成功提示（React 18 虽去掉了卸载警告，但逻辑上依然是脏更新）。

### UI 四态完整建模
列表/详情/表单区块尽量显式考虑 **loading（加载中）/ error（失败可重试）/ empty（空数据）/ success（正常数据）** 四种状态，避免接口报错时页面永远卡在骨架屏，或者把“空数据”和“还没开始加载”混为一谈。
- 提交按钮防重复点击：提交期间设置 `submitting = true` 并禁用按钮，**必须在 `finally` 中重置为 `false`**（否则一旦接口抛错，按钮永远点不了——这是最常见的前端状态泄漏）。

---

## 7. TypeScript 在前端的类型规范

- **拒绝滥用 `any`**：组件 props、接口返回、事件参数定义明确类型。后端返回实在不确定的字段先用 `unknown` 并在边界函数里收窄（`typeof x === 'string'` 或校验库），而不是 `as any` 糊弄过去。
- **用联合类型取代魔法字符串**：`status: string` → `type OrderStatus = 'pending' | 'paid' | 'cancelled'`。配合 `Record<OrderStatus, StatusMeta>` 获取 label 和颜色，新增状态时 TS 自动报错提示哪里没补全（类型驱动的 OCP）。
- **避免布尔/字段组合的不可能状态**：表单弹窗状态不用 `{ visible: boolean; isEdit: boolean; isDetail: boolean; currentId?: string }`，而用可辨识联合（Discriminated Union）：
  ```ts
  type ModalState =
    | { mode: 'create' }
    | { mode: 'edit'; id: string; initialData: FormData }
    | { mode: 'detail'; id: string }
  ```
  当 `mode === 'create'` 时类型层面就不可能有 `id`；`edit` 模式下 `initialData` **保证非空**——这直接消灭了模板里 `editData!.name` 的非空断言和大量判空代码。
- **组件 Props 类型导出**：组件对外 Props 接口建议导出（`export interface OrderCardProps { ... }`），方便父组件、测试和 Storybook 复用同一类型。

---

## 8. 渲染性能与样式规范（只写有收益的优化）

### 列表与 key
- `v-for` / `.map()` 必须绑定稳定唯一的业务 id 作为 `key`（`:key="item.id"` / `key={item.id}`）。**禁止在可增删、可排序、带输入框的列表中用数组下标 `index` 当 key**——会导致输入框状态错位、组件复用错乱（这是真正的行为 bug 高发区）。
- 大列表（千条以上）优先虚拟滚动（虚拟列表组件）而不是给几百行 DOM 套 `v-memo` / `React.memo` 硬撑。

### 避免不必要的响应式开销
- **Vue**：深层嵌套大对象（如富文本、地图实例、ECharts option 大数据、第三方不可变对象）用 `shallowRef` / `shallowReactive` 避免 Vue 深度代理几千个属性拖慢首屏。
- **React**：只在两种场景用 `useMemo` / `useCallback`：① 计算确实昂贵（大数组排序/树遍历且实测卡）；② 传给被 `React.memo` 包裹的子组件作为 prop、或作为另一个 hook 的依赖需要保持引用稳定。普通小组件每行事件函数不用全包 `useCallback`。

### 样式与 DOM 结构（安全重构必查）
- **抽取子组件前检查 CSS 耦合**：
  - Flex/Grid 容器依赖直接子元素布局（如 `.parent > .child { width: 50% }`）：抽子组件会在 DOM 中多包一层或改变直接子节点结构（Vue `<script setup>` 组件根节点 vs Fragment 多根节点），可能直接破坏布局！
  - Vue `scoped` 样式穿透：子组件内部元素受父组件 `scoped` 影响仅根元素带父级 `data-v-xxx`，深层选择器需要 `:deep()`。拆完组件后必须检查样式是否失效。
  - 抽取子组件时保持原有根节点 tag、class 和语义结构；若改变了 DOM 嵌套，在交付说明里提醒做一次页面视觉走查。
- 组件私有样式优先 scoped / CSS Modules / Tailwind 局部作用域（按项目惯例），避免往全局污染通用类名（如 `.title`、`.content`）。
