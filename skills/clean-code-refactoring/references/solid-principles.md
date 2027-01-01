# 前端 SOLID 设计原则深度指南与反过度设计

SOLID 由 Robert C. Martin（Uncle Bob）提出。本指南**专讲它在前端（Vue 3 / React / TypeScript 组件、Hooks、Composables、状态管理）怎么落地**——用**模块、组件、函数参数与组合**来实现，**不鼓励在前端写类继承**。

**核心哲学（必须先内化）**：
- SOLID 是**方向标**，不是**打卡清单**。它解决的核心矛盾是：**耦合失控导致变化成本指数上升**。
- 每项原则都服务于同一个终极判断：**“如果明天业务改了一块规则，我需要动几个不相关的地方？会不会不小心弄坏没改的部分？”**
- 在前端代码里，把原书中的“类（Class）”自动替换成：**组件（Component）、组合式函数 / Hook（Composable）、纯逻辑模块（Module）、状态切片（Store Slice）**；把“子类继承父类”替换成：**小组件被父组件组合、插槽/children 注入、同接口的策略函数替换**。

## 目录

1. S — 单一职责原则（SRP）
2. O — 开闭原则（OCP）
3. L — 里氏替换原则（LSP）
4. I — 接口隔离原则（ISP）
5. D — 依赖倒置原则（DIP）
6. SOLID 之间的关系网与常见张力
7. SOLID 在 TS / 前端 / 后端代码中的落地形态对照表
8. 重构反模式清单（借用 SOLID 之名制造垃圾）

---

## 1. S — 单一职责原则（Single Responsibility Principle）

### 准确定义
> “一个模块应该有且只有一个变化的原因（A class should have just one reason to change）。” —— Uncle Bob

注意：不是“一个组件只能渲染一个标签”或“一个函数只能有一行代码”。SRP 的“一件事”指的是**同一个变化原因（变化轴，Axis of Change）**——在产品迭代中，什么样的需求变更会逼着改这段代码？

### 怎么判断违反 SRP（结合《重构》坏味道）
- 对应坏味道：**发散式变化（Divergent Change, 3.7）**、**过大的类（Large Class, 3.20）**、**过长函数（Long Function, 3.3，高低抽象层级混杂时）**。
- 前端判断问句：“这个 `.vue` / `.tsx` / `useXxx.ts` 文件，分别因为哪几种互不相干的需求被修改？”
  - 如果回答里同时出现：“运营要调搜索筛选项的选项文案”（改配置）、“后端说接口分页参数结构变了”（改 DTO 解析）、“设计师要把卡片间距从 16 调成 12”（改样式）、“业务要求提交表单前加一个滑块验证码”（改交互流程）——全揉在一个 800 行组件里，每次改 A 都心惊胆战怕碰坏 B。
- 前端典型症状：组件里塞满了**纯数学/文案格式化函数、原生 DOM 操作、多个不相关接口的请求与轮询、以及与当前组件核心业务无关的弹窗表单**。

### 重构药方
1. **纯逻辑外移（`Extract Function` + `Move Function`）**：把金额计算、日期格式化、表单校验规则、后端 DTO → 视图模型转换挪到独立的纯函数文件（`xxx.utils.ts` / `xxx.mapper.ts`），彻底脱离组件渲染周期，可以直接单测。
2. **状态与副作用收进 Composable / Hook（前端版 `Extract Class`）**：把分页请求、搜索防抖、弹窗提交等一组紧密相关的响应式变量和方法收进 `useXxx.ts`，组件只保留调用入口。
3. **UI 区块拆子组件（抽取组件）**：把模板中独立成块的区域（筛选栏、统计卡片、详情抽屉）拆成窄 Props 的子组件。
4. **原组件退化为协调者**：主组件/容器组件只负责从子组件拿事件、调用 composable、把数据传给展示组件——它只有一个变化原因：“这块业务页面怎么组装”。

### 常见误用
- **把 SRP 当成“组件越小越好”**：把一个只有展示意义的卡片拆成 `CardHeader`（2 行）、`CardTitle`（1 行）、`CardBody`（3 行），互相传 props，读者得打开 5 个文件才能拼出长什么样。围绕同一块 UI 内聚的小模板留在同一个组件里完全符合 SRP。

---

## 2. O — 开闭原则（Open/Closed Principle）

### 准确定义
> “软件实体（类、模块、函数等）应该对扩展开放，对修改封闭。” —— Bertrand Meyer

现实解释：在前端，当增加一种新的业务变体（如多一种订单状态、多一种卡片主题、多一种筛选类型）时，优先通过**往配置映射表加一项、传一个新的插槽/子组件、或新增一个策略文件**来完成，而不是回到一个 100 行的 `if/else` 或模板 `v-if` 长链里插新分支。

### 怎么判断违反 OCP（结合《重构》坏味道）
- 对应坏味道：**重复的 switch（Repeated Switches, 3.12）**、**霰弹式修改（Shotgun Surgery, 3.8）**、散弹式 `if (type === ...)`。
- 前端典型信号：
  - **重复的 switch**：在列表页 `getStatusColor(status)`、详情页 `getStatusText(status)`、筛选器 `getStatusOptions()` 里分别写了三份 `switch (status)` 硬编码。
  - **模板巨型条件链**：模板里 `v-if="type === 'a' && source === 'web'" ... v-else-if="type === 'b' || type === 'c'"` 层层堆叠，样式文案和请求分支缠在一起。
  - **布尔开关组件**：通用组件为了加一种新变体，又加一个 `isXxxMode` prop。

### 重构药方
- **前端四大符合 OCP 的武器（按优先顺序）**：
  1. **元数据/配置映射表（Metadata Map）**：把 `label`、`color`、`tagType` 收拢到一份 `const STATUS_META: Record<OrderStatus, StatusMeta>`。新增状态时 TS 编译报错强制补全，所有引用处自动生效。
  2. **策略函数映射（Strategy Map）**：把行为逻辑收进 `const handlers: Record<Kind, (ctx: Context) => Result>`，替代 `switch` 分支体。
  3. **组件映射表 + 动态组件（Component Map）**：Vue 中 `<component :is="formWidgets[field.type]" v-bind="field.props" />`（用显式组件映射，不用字符串随便猜全局组件名）；React 中 `const Comp = FIELD_WIDGETS[field.type]; return <Comp {...field.props} />`。
  4. **Slots / Children 组合扩展**：弹窗、卡片、布局组件不预判所有内部细节，通过插槽/children 把定制区域交给外部，自身不需要为新业务修改。
- 对应书中手法：`Replace Conditional with Polymorphism`（多态思想映射到映射表/组件表/函数表）、`Parameterize Function`（参数化纯配置）。

### 常见误用（过度设计重灾区）
- **见到任何 `v-if` 都要建组件映射表**：`v-if="user.isVip"` 显示一个皇冠图标，全组件就这一处且只有 2 种结果——直接 `v-if` 最清晰。只有“同一枚举的多处分支”或“频繁新增变体”才值得上配置表/组件表。
- **为假想中的变化轴预留抽象**：今天只有微信支付，就硬造 `PaymentStrategyFactory` 说“万一以后要支持比特币呢”。OCP 保护的是**已经识别出的真实变化趋势**，不是算命。

---

## 3. L — 里氏替换原则（Liskov Substitution Principle）

### 在前端怎么理解 LSP（不写继承，LSP 依然天天遇到）

原书用子类替换父类，在前端对应的是**“用同一个接口/契约的不同实现互相替换”**——例如：动态组件 `<component :is>` 切换表单项、策略表里换一个策略函数、通用组件库替换底层原生控件、可替换的 service 实现。

契约落到前端有四种最实在的形态：

1. **表单控件受控协议必须一致**（Vue `v-model` / React `value + onChange`）：
   - 一个自定义输入组件宣称兼容 `modelValue: string` + `update:modelValue`，结果空字符串时它 emit `undefined` 或 `null`（把数字 0 清空后 emit `''`，但声明类型却是 `number`）——父组件按 `string` 处理直接崩溃，**LSP 被破坏**。
   - 正确做法：同一表单控件家族严格统一值类型与“清空时值”的约定（统一清空为 `''` 还是 `undefined`），并把类型精确标在 `modelValue` 与 emit 签名上。
2. **基础 UI 组件不能悄悄破坏原生/通用契约**：
   - 二次封装 `<BaseButton>`，把原生 `<button>` 的 `disabled` 属性吞掉（点了禁用按钮还触发 `click`）、忘记把 `$attrs` / `onClick` 绑定到内部真实按钮上（Vue `inheritAttrs` / 多根节点透传、React 没展开 `{...restProps}`）。
   - 调用方按按钮的标准行为传 `type="submit"`、`aria-label`、`class` 或点击回调，期望它和原生按钮一样工作——结果行为反常。
3. **前置条件不能加强（子组件/策略实现不能要求更多）**：
   - 通用插槽/动态组件约定的 props 是 `{ item: Item }`，其中 `item.remark` 类型是 `string | undefined`；某个子组件实现里直接写 `item.remark.trim()` 不做防御或收紧类型——传进合法数据时崩溃。
4. **后置条件不能削弱（承诺的结果格式必须兑现）**：
   - 数据格式化策略表约定所有 handler 返回 `"YYYY-MM-DD"` 字符串，其中一个时区策略返回了 `null` 或带时间的 ISO 字符串，调用方模板直接 `.slice(0, 10)` 或拼接结果异常。

### 怎么判断违反 LSP（结合《重构》坏味道）
- 对应坏味道：**被拒绝的遗赠（Refused Bequest, 3.23）**；调用方代码里出现 `if (item.type === 'specialPicker')` 专门给某个动态组件的实现打补丁兼容（意味着所有动态组件没有兑现统一契约）。
- 审查利器：搜索 `as any` 或 `as unknown as`——特别是组件动态传 props 和 API 返回值强转时，强转掩盖了契约不一致。

### 重构药方
- 收紧统一契约接口：让所有组件映射表/策略表成员显式标注 `: Record<Kind, ComponentType<CommonProps>>` 或 `Record<Kind, (input: CommonInput) => CommonOutput>`，在 TypeScript 编译期保证每个成员都不会少给字段或多抛奇怪结果。
- 包装组件（Wrapper）用透传委托而非篡改：包装第三方 UI 库组件时，用 `v-bind="$attrs"`（Vue）或 `{...rest}`（React）透传剩余 props，用组合包装代替“重写原组件部分行为”（对应 `Replace Subclass with Delegate` 的组合思想）。
- 真有特殊契约的组件不要硬塞进通用映射表：两种业务表单控件输入模型完全不同（一个收 `string`、一个收 `{ lng, lat }` 经纬度对象），不要用 `any` 硬塞进同一个 `FormWidget` 插槽协议——拆开它们各自的 Props 类型，或把差异放进外层适配器函数转换好再交给内部控件。

---

## 4. I — 接口隔离原则（Interface Segregation Principle）

### 准确定义
> “客户端不应该被迫依赖于它不使用的接口。”

核心思想：**按“使用方（Client）的角色和用途”切分接口，而不是按“实现方的类结构”切分接口。** 一个 20 个方法的胖接口，只读报表模块只用其中 1 个查询方法，却被迫依赖整个胖接口：一旦另外 19 个写方法的签名变了，只读模块也得跟着改编译和 mock，这就是不必要的耦合。

### 怎么判断违反 ISP
- **组件 Props 肥胖**：子组件签名 `defineProps<{ order: OrderDetail, appStore: AppStore, router: Router }>()`，但模板里只展示了 `order.title` 和 `order.status`——结果：
  1. 在 Storybook 或单元测试里想渲染它，被迫构造一个完整的 `OrderDetail`（含 30 个无关必填字段）和 mock 整个 Router 与 Pinia Store。
  2. 父组件把 `router` 或响应式 `store` 对象传下去，React 每次渲染引用变化引发子树无效重渲染；任何无关字段的变更都让组件跟着受波及。
- **弹窗/表单组件一个 prop 管所有业务**：一个组件接收 15 个 props（其中 10 个是 `exportUrl`、`auditSteps`、`mergeFields` 等只在特定模式下才看的属性）——调用方被迫知道其他模式的细节，改导出配置还得担心影响审批模式。
- **Composables 入参过重**：`useOrderTimer(orderService: OrderService)` 传进包含 12 个方法的 service，实际内部只用 `orderService.getRemainingTime(id)`，单测时必须 mock 12 个方法。

### 重构药方（TS 中有极简利器）
- **组件 Props 最小化声明**：
  - 简单展示组件直接声明扁平窄 props：`<StatusBadge label="..." color="..." />` 或窄类型 `order: Pick<OrderDetail, 'id' | 'title' | 'status'>`，**由父组件负责从复杂 store/接口数据里挑字段传给它**。
  - 组件需要 dispatch 动作时，传**具体的动作函数 prop**（如 `onCancel: (id: string) => void` 或 Vue emit `cancel`），而不是把 store 或 router 实例整个传进去让子组件随便调里面的方法。
- **Composables 只接收窄接口或函数（在调用方声明端口）**：
  ```ts
  // composable 所在文件只声明自己用得到的函数类型，不需要依赖整个 api 对象
  interface FetchRemainingTime {
    (id: string): Promise<number>
  }

  export function useOrderTimer(getRemainingTime: FetchRemainingTime) {
    // ...
  }
  ```
- **模式差异太大时用组合拆开**：用插槽/children 把不同模式各自需要的那部分 UI 隔离出去，或者拆成两个薄业务组件共享底层 `BaseDialog`，而不是在一个组件里塞 15 个可选 props。
- **类型工具辅助**：`Pick<T, K>` 随时把大类型切成窄类型，不用重写重复定义。

---

## 5. D — 依赖倒置原则（Dependency Inversion Principle）

### 准确定义（两层含义缺一不可）
1. **高层模块不应该依赖低层模块，两者都应该依赖抽象**：
   - 高层 = 前端业务逻辑与视图状态（“表单校验规则”、“提交流程”、“搜索结果过滤排序逻辑”、“分页与选中状态联动”）。
   - 低层 = 技术实现细节（HTTP 请求 URL 与 axios 配置、`localStorage` key 读写格式、`BroadcastChannel`、具体埋点 SDK `window.gtag`、地图/图表第三方实例 API）。
   - 没有 DIP 时：业务 composable 里到处都是写死的 `axios.post('/api/v1/...')` 和 `JSON.parse(localStorage.getItem('xxx')!)`，后端改接口路径或换字段名要在 8 个组件里翻找；写组件测试时必须 `vi.mock('axios')`  mock 底层拦截器和序列化细节。
2. **抽象不应该依赖于细节，细节应该依赖于抽象（端口归高层所有）**：
   - 前端的“抽象端口”就是**面向业务的接口函数/数据模型**：如 `fetchOrders(params): Promise<OrderPage>`、`saveDraft(form): Promise<void>`，而不是让业务层直接去碰 axios 的 `AxiosResponse<any>` 结构或 REST URL 细节。
   - 请求层（`api/`）负责把后端返回的数据转换成前端领域类型（ViewModel），让业务逻辑只依赖干净的 TS 类型。

### 前端落地的三种轻量 DIP 方式（不需要 DI 容器）

**方式一：请求层隔离 + 参数注入（适用于 Composable / 纯业务函数）**
给 composable 的关键外部调用留出函数参数，默认值指向生产 `api/` 模块的函数。测试时直接传假函数，不用 mock 网络层：

```ts
// api/order.ts —— 低层细节归这里：URL、query 拼接、响应包体解包
export async function fetchOrders(page: number, size: number): Promise<OrderPage> { ... }

// useOrderList.ts —— 高层逻辑只依赖函数签名，不依赖 axios / URL
import { fetchOrders as defaultFetchOrders } from '@/api/order'

export function useOrderList(
  fetcher: typeof defaultFetchOrders = defaultFetchOrders,
) {
  const list = ref<Order[]>([])
  const loading = ref(false)

  async function load(page = 1) {
    loading.value = true
    try {
      list.value = (await fetcher(page, 20)).items
    } finally {
      loading.value = false
    }
  }
  return { list, loading, load }
}
```

**方式二：Vue `provide / inject` 或 React Context 注入服务接口（跨组件树共享）**
在应用入口或页面顶层 provide 一个接口对象（如文件上传器 `{ upload(file: File): Promise<string> }`），深层子组件 `inject` 接口。测试时直接 provide 一个假上传器，不用拉起真实 OSS SDK 或 mock 全局 XHR。

**方式三：依赖浏览器/平台能力时收口适配器**
把 `localStorage` 读写收口到 `storage.ts` 带类型序列化的封装函数，把埋点上报收口到 `trackEvent(event, payload)`，业务代码只调业务语义接口，不直接散落 `window.xxx` 全局调用。

### 常见误用
- **每个 composable 都必须注入十几个依赖参数？错。** 只在**确实需要替换测试、确实易变、或者确实属于跨边界 IO**（接口请求、本地存储、上传 SDK、时间定时器）的地方注入；纯 UI 逻辑和纯计算直接 import 纯函数即可。
- **展示组件里调 API 就一定是 DIP 违反？** 小项目轻量页面里容器组件直接调 `api/` 函数完全常见且合理；DIP 要求的是**业务逻辑不要直接耦合具体传输细节（axios 响应体、URL 硬编码字符串、存储 key）**，而不是强求每个组件必须绕 5 层间接引用。

---

## 6. SOLID 之间的关系网与常见张力

- **DIP + ISP 是孪生兄弟**：DIP 说“依赖抽象”，ISP 补充“依赖**刚好够用的窄**抽象”。两者合体就是**调用方按需定义最小端口**。
- **OCP 常由 SRP 驱动**：为什么加一个类型不想改老代码？因为老代码里混了多个类型的实现（SRP 没做好）。先按 SRP 把不同类型的规则各自拆独立，再用多态/策略表分发（OCP），结构自然就清晰了。
- **ISP 与 LSP 互相兜底**：胖接口往往逼出“空实现子类”，空实现子类违反 LSP。把胖接口按角色切窄（ISP），子类不用实现用不上的方法，LSP 自然修复。
- **SRP 与内聚的张力（最重要）**：按 SRP 把代码过度切碎成几十个迷你模块后，反而一次小改动要跨 8 个文件改函数签名——这就从“发散式变化”矫枉过正成了**霰弹式修改（Shotgun Surgery）**。
  - **平衡法则**：总是一起变的东西放一起（高内聚），不一起变的东西分开（松耦合）。切分粒度以“改一个常见需求时基本只动一个模块”为准，而不是以“拆得越碎越 SOLID”为准。

---

## 7. SOLID 在 TS / 前端 / 后端代码中的落地形态对照表

| 原则 | 后端 / 类面向对象写法 | TS / JS 函数式或模块写法 | React / Vue 组件与 Composable 场景 |
| --- | --- | --- | --- |
| **S**RP | 类只负责单一变化原因，拆出 Repository / Domain / DTO Mapper | 模块按领域职责划分，函数保持单一抽象层级（SLAP） | 组件只负责一块内聚 UI 展示与交互，数据请求与复杂表单逻辑拆到自定义 Hook / Composable |
| **O**CP | 新类型实现接口子类，不动老业务主流程 | 策略表 `Record<Key, Handler>`、中间件管道、行为回调参数 | 通过 Slots（Vue）/ children / render props（React）与语义化 props 扩展，不在通用组件里堆 `if (variant === 'specialX')` |
| **L**SP | 子类兑现父类契约，不加强入参限制、不抛额外异常 | 实现同一签名的策略函数保持一致的返回结构与错误语义 | 封装 UI 组件时正确透传底层事件/受控属性（如 `v-model` / `value+onChange`），不悄悄吞掉回调造成行为反常 |
| **I**SP | 按角色拆接口（`OrderReader` vs `OrderWriter`） | 参数用窄接口、`Pick<T, K>` 或函数类型，不接收整个巨型对象 | Props 只声明组件真正用到的字段与回调，不把整个 Store / Router / Form 实例传进子组件 |
| **D**IP | 高层定义 Port 接口，低层 Adapter 实现，入口组合根注入 | 函数参数传依赖（带默认实现），测试时注入轻量替身 | 纯 TS 业务函数/Composable 接收 api 函数注入，不在纯逻辑层到处硬编码 `fetch` 或 `localStorage` |

---

## 8. 重构反模式清单（借用 SOLID 之名制造垃圾）

审查或重构时看到以下迹象，应**建议简化**，而不是继续加码抽象：

1. **接口泛滥症（Interface-Impl 一比一配对）**：
   - 每个类都配一个签名一模一样的 `IXxx` 接口，永远只有一个实现，也不隔离任何外部依赖。删掉多余接口，保留具体类即可。
2. **伪 SRP 上帝类**：
   - 名字叫 `OrderOrchestrator` / `XxxManager`，把 20 个步骤的 `if-else` 控制流全塞进一个类里，实际上只是一个更大的耦合中心。
3. **工厂与继承套娃（Speculative Generality）**：
   - 创建两个普通对象搞出 `AbstractFactory` → `FactoryRegistry` → `FactoryBuilder` 三层结构。用简单的工厂函数（`Replace Constructor with Factory Function`）替代。
4. **过度 DI（依赖注入传染病）**：
   - 纯字符串工具、常量格式化器、内部值对象都要通过构造函数注入，导致 new 一个核心类要传 10 个参数。只对外部易变边界注入依赖。
5. **为消灭 `switch` 上重型注册框架**：
   - 10 行稳定清晰的 `switch` 被拆成 5 个文件加装饰器自注册加动态字符串查找。先判断是不是真的存在“重复 switch / 频繁新增分支”痛点；若只是单一判断点，用简单的 `switch` 或静态 `Record` 映射表最干净。
6. **假 LSP（靠类型强转掩盖违约）**：
   - 子类实现里写 `return {} as unknown as T` 骗过编译器。这是埋雷，不是设计。遇到这种代码应拆分接口（ISP）或调整继承关系（LSP 重构药方），而不是留着强转。
