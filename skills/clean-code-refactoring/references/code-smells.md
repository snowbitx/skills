# 代码坏味道目录（《重构（第 2 版）》第 3 章）

第 2 版共 **24 种**代码坏味道。顺序、编号（3.1–3.24）、中英文名称均对齐中文版原书。

**使用心法**：
- 坏味道是“值得调查的信号”，不是“一律重写的判决书”。结合**频率与痛感**判断优先级：经常改、改起来总踩坑的模块优先重构；半年不碰且能正常工作的稳定代码，不必为了洁癖去动它。
- 手法名称使用第 2 版标准英文名（括号内给中文名），具体步骤查阅 [refactoring-catalog.md](refactoring-catalog.md)。

## 前端视角速查：24 种坏味道在 `.vue` / `.tsx` 里长什么样

| 编号与坏味道 | 前端典型现场（Vue / React 对照） | 前端首选解法（对应书中手法） |
| --- | --- | --- |
| 3.1 神秘命名 | `const [data, setData] = useState()` / `const flag = ref(true)` / `handleClick1`、`handleClick2` | `Rename Variable`、`Change Function Declaration`：改成 `isExportModalOpen`、`handleBatchApprove`；`temp`/`res` 改成 `orderList`/`fetchResult` |
| 3.2 重复代码 | 两个页面复制粘贴同一套表格筛选+分页+下载代码；表单里 6 个字段写着几乎一样的 `v-if` 错误提示与校验 | `Extract Function`（校验/格式化纯函数）、提取共享 Composable / Hook（逻辑复用）、提取子组件（UI 复用） |
| 3.3 过长函数 | `setup()` 或组件函数写了 300 行；`handleSubmit` 里手写拼装参数、跑 5 个接口、循环去重、又 set 十几个 state | `Extract Function` → 提取 `useXxx`（前端版 `Extract Class`）；`Split Phase`（先组装参数 DTO，再调 API，最后处理返回） |
| 3.4 过长参数列表 | 工具函数 `format(params, user, order, options, extraConfig)`；`handleSave(a, b, c, d, e)`；React 回调透传 `(id, idx, ev, type)` 一长串 | `Introduce Parameter Object`（对象参数 `{ order, user, options }`）、`Preserve Whole Object` |
| 3.5 全局数据 | 往 `window.xxx` 挂状态；任意组件直接 import 一个可变的 `export const globalState = reactive({...})` 然后随便改；单例模块级 `let currentModal = ...` | `Encapsulate Variable`（收进 Pinia/Zustand store 的 state + actions 或受控模块导出 getter/setter），明确状态归属 |
| 3.6 可变数据 | 直接改 props（`props.user.name = 'x'`）；`watch` 里修改源数据导致死循环；存了一个 `filteredList` ref 又手动同步 `list`；组件卸载后定时器还在改 ref | `Replace Derived Variable with Query`（改 `computed` / `useMemo`）、不可变更新 `{ ...state, x: 1 }`、`Split Variable` |
| 3.7 发散式变化 | 同一个组件既管“业务表单校验规则”又管“表格列渲染”又管“导出 Excel 文件流处理”——产品改字段、设计改版式、后端改导出格式都来改这同一个文件 | `Extract Class` 映射为拆 `*.utils.ts` + `useExport.ts` composable + 拆展示子组件，按变化轴拆文件 |
| 3.8 霰弹式修改 | 新增一个订单状态：要分别改列表 tag 颜色函数、详情状态文案函数、筛选下拉数组、搜索栏 option 常量 4 个文件 | `Move Function` + `Parameterize Function` + 静态配置表 `STATUS_META: Record<Status, Meta>`（一处定义，处处引用） |
| 3.9 依恋情结 | 组件 A 的工具函数疯狂读取并解构 `props.userStore.profile` 的嵌套字段；一个表单校验函数写死依赖另一个弹窗组件内部的字段结构 | `Move Function`（把纯校验/格式化函数移到拥有该数据模型的模块）；`Extract Function` 先把跨对象计算独立出来 |
| 3.10 数据泥团 | `props` 里 `startTime`、`endTime` 成对出现；`province`、`city`、`district` 在 5 个组件和函数签名里总是绑在一起传 | `Introduce Parameter Object`（`dateRange: { start, end }`、`region: { province, city, district }`）、提取成带类型的嵌套 Prop 对象 |
| 3.11 基本类型偏执 | 金额用裸 `number` 到处算浮点（`0.1 + 0.2` 显示在页面上）；`type="1"` 魔法字符串遍布模板；把 `'2027-01-01,2027-01-31'` 这种拼接字符串当日期范围传 | 收紧 TS 联合类型与品牌类型；提取值对象/领域转换函数（`Money` 格式化、`parseDateRange`）；`Replace Magic Literal` |
| 3.12 重复的 switch | `switch (order.status)` 在列表页、详情页、导出工具、筛选组件里出现了 4 次（有的是 switch 有的是 `status === 1 ? ... : ...`） | `Extract Function` 先统一映射函数 → `Replace Conditional with Polymorphism` 映射为 `Record<OrderStatus, StatusMeta>` 配置表 |
| 3.13 循环语句 | 一个 `for (let i = 0; i < list.length; i++)` 里既过滤又累加价格又拼接 label，循环变量到处 push 临时数组 | `Split Loop`（职责拆开）、`Replace Loop with Pipeline`（`filter().map().reduce()` 管道）——在 Vue `computed` 或 React 渲染期计算里尤其清爽 |
| 3.14 冗赘的元素 | 包了一个组件 `<Wrapper><Inner v-bind="$attrs" /></Wrapper>` 模板只有一行毫无转发以外的东西；封了一个 `formatPrice` 函数内部只有 `return formatMoney(price)` 一行 | `Inline Function`、`Inline Class`（内联/移除纯透传的空壳组件和薄包装函数，直接调用真实组件/函数） |
| 3.15 夸夸其谈通用性 | 自定义 Hook 接收了 8 个 `options` 参数但全项目 10 个调用处没人传过第 3 个以后；通用组件预留了从没被用过的 4 个插槽和 3 个 props | `Collapse Hierarchy`、删减多余参数（`Change Function Declaration`）和没用到的可选 props/插槽（YAGNI） |
| 3.16 临时字段 | 组件顶层声明了 `const tempPayload = ref()`、`const cacheTree = ref()`，只有提交那一刻用一下，模板根本不读，别人看代码总担心它什么时候清空 | 把这些临时变量收回处理函数内部局部 `const`（`const` 块级作用域），或封装进 `useSubmit` composable 的闭包上下文（`Replace Function with Command` 前端映射） |
| 3.17 过长的消息链 | 模板里写 `props.data?.result?.payload?.userInfo?.address?.city`；`store.user.org.dept.leader.name` 嵌套点 6 层，一遇到某层 undefined 就崩或满屏 `?.` | `Hide Delegate`（在 store getter 或 API 转换层提供拍平字段 `store.deptLeaderName`）、`Extract Function` 提取语义化查询 `computed` |
| 3.18 中间人 | 父组件自己不渲染某块内容，纯粹接收子组件的 5 个 emit 再原样 `emit('xxx', ...)` 转发给祖父组件（emit 接力赛）；一个 Hook 返回 10 个函数全是对另一个 Hook 的直接转发 | `Remove Middle Man`：让真正关心该事件的组件直接监听源头（用 `v-model`、provide/inject 或状态提升去掉中间纯转发层），精简 Hook 返回值 |
| 3.19 内幕交易 | 子组件直接修改父组件传来的 `props.formData` 里的嵌套属性（绕过 emit，父组件以为没改）；组件 A 直接读组件 B DOM 节点内部 class 或改兄弟组件私有 ref；直接改 Pinia store 里未封装的嵌套对象绕过 action | `Encapsulate Collection` / 受控协议（`defineModel` 或 emit 新对象）、`Move Function`（把操作封装进拥有该状态的组件/store action 中） |
| 3.20 过大的类（超大组件） | 单个 `.vue` / `.tsx` 800 行，模板包含筛选区+表格区+统计图+新建弹窗+批量导入抽屉 5 大块，script 里 25 个互不相关的 ref | 先 `Split Phase` / 拆纯函数，再 `Extract Class`（抽 composable），最后 `Extract` 子组件（`<SearchFilter>`、`<BatchImportDrawer>`） |
| 3.21 异曲同工的类 | 项目里两个弹窗组件 `<UserDialog>` 和 `<RoleDialog>` 都是“传一条数据进去编辑保存”，但一个用 `v-model:visible` + `rowData` + emit `ok`，另一个用 `open` + `record` + emit `confirm`——没法互换或共用封装 | `Change Function Declaration`（统一命名 `modelValue`/`visible` 遵循项目规范）、统一 Props 契约接口；提取共同 `useFormDialog` composable |
| 3.22 纯数据类 | 前端对应“贫血表单/实体 + 到处散落的校验与状态计算”：Type 定义了一个大对象，但业务规则（金额怎么合计、状态能不能流转）散落在各个组件里各写一遍，甚至还有直接改字段跳过规则的写法 | 把操作该数据的核心规则 `Move Function` 收进领域函数模块（`orderRules.ts`：`canCancelOrder(order)`、`calcOrderTotal(order)`），统一收口业务不变量 |
| 3.23 被拒绝的遗赠 | 前端少见类继承，但在接口/类型组合与 HOC（高阶组件）或动态组件映射里出现：声明组件 Props 实现同一个接口，某组件收到 `onClear` 却写空函数 `() => {}` 假装支持；高阶组件吞掉下层 props 强制重写成默认行为 | `Push Down Method`（把特殊 prop 从公共接口拿掉，放到真正需要的分支组件里）；`Replace Subclass with Delegate`（用组合包裹替代强行扩展继承行为）；用 `Partial` 显式声明可选而非假实现 |
| 3.24 注释 | `<template>` 里 `<!-- 开始循环 -->`、`<script>` 里成片的 `// 给 loading 赋值 true`、注释掉的几百行旧版本 JSX/模板、写了“因为后端这个接口有 bug 所以不能传 null”但代码看不出 bug 在哪里的谜之注释 | 复杂块 `Extract Function` 用函数名代替注释；删除注释掉的死代码（`Remove Dead Code`）；把真正有价值的外部约束/避坑原因压缩成 1 行 Why 注释保留 |

## 快速索引

| 编号 | 中文名（原版译名） | 英文名 | 一句话识别信号 | 首要重构手法 |
| --- | --- | --- | --- | --- |
| 3.1 | 神秘命名 | Mysterious Name | 看名字猜不出含义，或名字在撒谎 | `Rename Function`（属 Change Function Declaration）、`Rename Variable`、`Rename Field` |
| 3.2 | 重复代码 | Duplicated Code | 两处以上出现相同或极相似的逻辑片段 | `Extract Function`、`Pull Up Method`、`Slide Statements`、`Parameterize Function` |
| 3.3 | 过长函数 | Long Function | 函数几十上百行、需要注释分段解释、局部变量一大堆 | `Extract Function`、`Replace Temp with Query`、`Introduce Parameter Object`、`Split Phase` |
| 3.4 | 过长参数列表 | Long Parameter List | 参数 4 个以上、调用处传参易错位、几个参数总一起出现 | `Introduce Parameter Object`、`Preserve Whole Object`、`Remove Flag Argument` |
| 3.5 | 全局数据 | Global Data | 可变全局变量被到处直接读写 | `Encapsulate Variable` |
| 3.6 | 可变数据 | Mutable Data | 数据被多处随意改写、入参被改、派生值不同步 | `Encapsulate Variable`、`Split Variable`、`Replace Derived Variable with Query`、`Separate Query from Modifier` |
| 3.7 | 发散式变化 | Divergent Change | 一个模块因为多种不相关的业务原因被修改（S：SRP 违反） | `Extract Class`、`Move Function`、`Split Phase` |
| 3.8 | 霰弹式修改 | Shotgun Surgery | 一次小需求要改十几个不同文件里的零散片段 | `Move Function`、`Move Field`、`Combine Functions into Class` |
| 3.9 | 依恋情结 | Feature Envy | 函数对别的对象/模块的数据兴趣远大于对自己宿主 | `Move Function`、`Extract Function` 后再 Move |
| 3.10 | 数据泥团 | Data Clumps | 几个字段/参数总是绑在一起成群出现 | `Extract Class`、`Introduce Parameter Object` |
| 3.11 | 基本类型偏执 | Primitive Obsession | 用裸 string/number 代表金额、状态码、电话等复杂业务概念 | `Replace Primitive with Object`、`Replace Type Code with Subclasses` |
| 3.12 | 重复的 switch | Repeated Switches | 针对同一个类型编码的 switch/if 链散落多处反复出现 | `Extract Function` → `Move Function` → `Replace Conditional with Polymorphism` |
| 3.13 | 循环语句 | Loops | 循环里揉了过滤、累加、转换好几件事，手动变量加减 | `Replace Loop with Pipeline`、`Split Loop` |
| 3.14 | 冗赘的元素 | Lazy Element | 一个类/函数只是单纯转发调用，没有自己的价值 | `Inline Function`、`Inline Class` |
| 3.15 | 夸夸其谈通用性 | Speculative Generality | “以后可能会用到”的未用参数、泛型、空钩子、多余抽象层 | `Collapse Hierarchy`、`Inline Class`、`Inline Function`、删减参数 |
| 3.16 | 临时字段 | Temporary Field | 类的某字段只在特定流程才有值，平时为空，让人困惑 | `Extract Class`、`Replace Function with Command` |
| 3.17 | 过长的消息链 | Message Chains | `a.b().c().d().e()` 一长串穿透对象内部结构 | `Hide Delegate`、`Extract Function` |
| 3.18 | 中间人 | Middle Man | 类里一半以上方法都在把调用委托给内部成员 | `Remove Middle Man` |
| 3.19 | 内幕交易 | Insider Trading | 两个模块私下互通内部细节，绕过公开边界改对方内部状态 | `Move Function`、`Move Field`、`Hide Delegate`、`Encapsulate Collection` |
| 3.20 | 过大的类 | Large Class | 字段与方法太多，自然分成几拨互不相干的职责 | `Extract Class`、`Extract Superclass`、`Move Function` |
| 3.21 | 异曲同工的类 | Alternative Classes with Different Interfaces | 两个类干类似的事，接口名字/参数却各叫各的，无法互换 | `Rename Method`（属 Change Function Declaration）、`Move Function`、`Extract Superclass`、统一参数 |
| 3.22 | 纯数据类 | Data Class | 类里只有字段和 getter/setter 没行为，操作它的逻辑全在外面 | `Move Function`、`Remove Setting Method`、`Encapsulate Record` |
| 3.23 | 被拒绝的遗赠 | Refused Bequest | 子类重写父类方法为空/null/抛“不支持此操作”（L：LSP 违反） | `Push Down Method`、`Push Down Field`、`Extract Superclass`、`Replace Subclass with Delegate` |
| 3.24 | 注释 | Comments | 大段注释在解释难懂的代码块，或留着注释掉的死代码 | `Extract Function`、`Rename Function`/`Rename Variable`、`Introduce Assertion` |

---

## 详解与判断边界

### 3.1 神秘命名（Mysterious Name）

- 名字含糊（`doIt`、`processList`、`tmp2`）或名不副实（函数名叫 `getUser` 实际还会更新最后登录时间）。
- 重命名前先用 `rg` 搜清所有引用与导出面；若名字实在难起，通常因为职责混杂，先做 `Extract Function` 把真正做那件事的部分拆出来再起名。

### 3.2 重复代码（Duplicated Code）

- 同函数内重复：先 `Slide Statements`（移动语句）让相似片段靠拢，再 `Extract Function`。
- 方法结构相同仅参数值不同：`Parameterize Function`。
- 子类间重复：`Pull Up Method`；如果细节稍有差异，先把差异参数化再上移。
- **警惕误合并**：长得像但变化原因不同的代码不合并（参考 `code-standards.md` 第 5 节 DRY）。

### 3.3 过长函数（Long Function）

- 长函数几乎总是伴随其他坏味道（注释解释块、临时变量过多、参数穿透、嵌套条件）。**拆长函数是性价比最高的重构入口**，因为拆小后重复、坏命名、依恋情结会自然浮现出来。
- 实用技巧：先找“注释块 / 空行分段”处，尝试 `Extract Function`；如果局部变量被后续段落继续使用导致提取困难，先用 `Replace Temp with Query` 或 `Split Variable` 理清变量用途，再提取。变量实在太多搬不动时，用 `Replace Function with Command` 把函数及其上下文收进一个对象。

### 3.4 过长参数列表（Long Parameter List）

- 调用方本来就有完整对象时，不要拆字段传散参，用 `Preserve Whole Object`（保持对象完整）直接传对象。
- 布尔标志参数使用 `Remove Flag Argument`（移除标记参数）拆成显式函数。
- 两个同类型相邻参数风险极高（见 `code-standards.md`），对象参数化后用键名自解释。

### 3.5 全局数据（Global Data）

- 全局可变状态的危害在于“谁都能改、改了谁也不知道”。第一步永远是 `Encapsulate Variable`：用一个带领域语义的访问函数（如 `getConfig()`、`updateSession(...)`）包住读写，先把散落的直接读写点全部收拢到一处，然后再看是否能彻底转为依赖注入或上下文参数。
- 真正不可变的全局常量不在此列。

### 3.6 可变数据（Mutable Data）

- **派生数据被存起来**：用 `Replace Derived Variable with Query`。
- **查询函数偷偷改状态**（如 `getNextId()` 既返回 id 又自增计数器）：`Separate Query from Modifier`（将查询函数和修改函数分离），拆成纯查询与显式递增命令。
- **入参被修改**：改为返回新值（`Return Modified Value` 思路），或在入口处先做防御性拷贝。对共享引用 vs 值语义的取舍参考 `Change Reference to Value` / `Change Value to Reference`。

### 3.7 发散式变化 vs 3.8 霰弹式修改（最易混淆的一对）

用一句话记住：
- **发散式变化（Divergent Change，3.7）**：**同一个类/模块，有多种不同的修改理由**。例：`Employee` 类里既有打印工资条的方法，又有保存数据库的方法——改财务规则要动它，改数据库表结构也要动它。违背 **SRP**。药方：`Extract Class` 按变化原因拆开。
- **霰弹式修改（Shotgun Surgery，3.8）**：**一次修改理由，像霰弹枪打出去一样散布到很多个类/模块里**。例：加一个会员等级，要改 `User.js`、`Pricing.js`、`Badge.vue`、`EmailTemplate.js` 5 个文件。药方：`Move Function` / `Move Field` 把同一次变化会涉及的东西聚到一个地方；若必须跨层修改，至少把变化点封装到各自的统一配置/映射表中。

### 3.9 依恋情结（Feature Envy）

- 典型代码：`class Report { format(order) { return order.user.name + order.user.address.city + order.items.map(...) } }`——`format` 一心扑在 `order` 身上。
- 解法：`Move Function` 搬到 `order`（或其领域模块）里，或在 `Order` 上提供语义化查询方法。注意：Mapper / Presenter / 序列化适配器**天生就是为了把别的对象转成目标结构**而存在的，跨对象取值是它们的职责，不要把它们误判为依恋情结塞进领域实体。

### 3.10 数据泥团（Data Clumps） & 3.11 基本类型偏执（Primitive Obsession）

- 这两个是坏兄弟：因为不愿为领域概念建对象，只能把 `start, end`、`amount, currency` 拆成散装原始类型传来传去。
- `Data Clumps` 重在**结构聚合**：把一起出现的字段聚成 `DateRange` / `Money` 类或接口（`Extract Class` / `Introduce Parameter Object`）。
- `Primitive Obsession` 重在**行为与约束归属**：把“只支持特定格式、有运算规则”的字符串/数字升级为带行为的对象（`Replace Primitive with Object`），例如 `Money` 自带币种一致性校验与舍入，`EmailAddress` 在构造时校验格式。一旦有了对象，散落各处的格式正则与校验逻辑就能收进去。

### 3.12 重复的 switch（Repeated Switches）

- 关键前提是“**重复**”：只有 1 处判断类型用 `switch` 或对象映射表完全 OK（不要矫枉过正，见 OCP）。
- 出现 2 处以上针对同一个 `type` 字段的分支判断时：
  1. 先 `Extract Function` 把其中一处条件块提炼成独立函数。
  2. 把所有重复的判断点替换为调用这个函数（确保行为先统一）。
  3. `Move Function` 把它搬到合适的类/模块，再 `Replace Conditional with Polymorphism`（在 TS 中也可是以 `type` 为键的 handler 字典：OCP 多态的本质是“可替换的实现选择”，类继承只是其中一种载体）。

### 3.13 循环语句（Loops） vs 8.7 拆分循环（Split Loop）

- 一个循环里同时做“过滤有效订单”、“累加总价”、“生成通知列表”三件事：
  - 若三件事顺序相互独立 → 先 `Split Loop`（拆分循环）把不同关注点拆成独立循环，可读性立升，各自再视情况 `Replace Loop with Pipeline`。
  - 若想把 `for` 改为 `filter(...).map(...).reduce(...)` → 用 `Replace Loop with Pipeline`（以管道取代循环）。
- **保留循环的场景**：需要中途 `break` 提前终止、循环体内后一步依赖前一步刚改的可变状态、性能极度敏感的热路径。管道不是银弹。

### 3.14 冗赘的元素（Lazy Element） vs 3.18 中间人（Middle Man）

这两个长得像，但开刀方向完全相反，务必区分：
- **冗赘的元素（Lazy Element, 3.14）**：这个小类/小函数纯属多余，留着它反而多绕一层。治法是 **`Inline`（内联）**，把它融回调用方，让它消失。
- **中间人（Middle Man, 3.18）**：一个对象本应是主角，结果把活全推给内部持有的另一个对象（比如类里 10 个方法有 8 个都是 `return this.realObj.foo()`），大家还得通过它绕弯子拿真对象。治法是 **`Remove Middle Man`（移除中间人）**，让调用方直接跟真正的对象打交道。
- 例外：故意设计的架构防腐层、门面（Facade）、权限代理、性能缓存代理、远程调用代理——它们虽然表面在“转发”，但承担了隔离变化或控制访问的职责，属于有用抽象，不是坏味道。

### 3.15 夸夸其谈通用性（Speculative Generality）

- 信号：定义了接口 `IFoo` 但全项目只有 `FooImpl` 一个实现且永远不会有第二个；函数签名里有个 `mode?: string` 参数但所有调用方都没传过；父类留了空方法 `protected hook() {}` 等着子类重写但从没子类重写过。
- 治法：删掉没用到的参数与死钩子；用 `Inline Class` 合并只有一个空壳实现的包装；用 `Collapse Hierarchy`（折叠继承体系）把只差一层的父子类合并。**如果抽象是为了隔离真实外部依赖（HTTP/DB/时钟）以便单元测试，则不属于夸夸其谈通用性，不要删。**

### 3.16 临时字段（Temporary Field）

- 类里定义了 `private buffer: string[]` 或 `private tempResult`，它们只在某个方法跑计算时才有意义，其他方法根本不用。读代码的人会困惑：“别的场景下这个字段存的是什么？”
- 治法：把“临时字段 + 只用它的那段逻辑”用 `Extract Class` 提取成一个独立的计算对象（如 `InvoiceCalculator`），或者对单个复杂函数用 `Replace Function with Command`（以命令取代函数）让它成为自带私有上下文的对象/闭包。

### 3.17 过长的消息链（Message Chains）

- `order.getCustomer().getWallet().getAccount().getBalance()` 把对象内部层级结构暴露给了外部调用方。一旦 `Customer` 里不再直接持有 `Wallet` 而改成查 `WalletRepo`，所有链式调用处全部要改（霰弹式修改）。
- 治法：先 `Extract Function` 把取最终结果的那一段包装成局部小函数，再用 `Hide Delegate`（隐藏委托关系）把它下沉到链路起点对象里（例如直接在 `Customer` 或 `Order` 上提供 `getBalance()`）。
- 适度边界：不可变配置对象（如 `theme.colors.primary`）层级清晰且稳定，链式属性访问本身可读性很好，不必为了藏链而包一堆同名透传 getter。

### 3.19 内幕交易（Insider Trading）

- 模块间没把对方当独立个体尊重：子类直接改父类受保护字段；前端组件 A 直接伸手改组件 B 内部 state；两个 Service 互相知道对方内部表结构细节。
- 治法：用 `Encapsulate Collection` / `Encapsulate Variable` 收紧对内部数据的直接暴露，用 `Move Function` 把对某块数据最频繁操作的那段逻辑搬进拥有该数据的模块内。若两个模块本来就高度耦合到必须共享内部结构，反而应考虑合并模块边界，而不是维持虚假的隔离。

### 3.20 过大的类（Large Class）

- 识别诀窍：找出**只被一小撮方法使用的字段**。如果这些字段和这组方法抱成一团，跟类的其他部分很少来往——这就是一组天然的 `Extract Class` 边界。
- 若几个子类共享同一组字段方法 → `Extract Superclass` 上移公共部分。
- 如果一个类只是因为太长而方法很多，但所有方法都围绕同一个明确职责（如纯函数集合模块），在函数式/工具库中拆成多个小文件模块即可，不必硬造多个类。

### 3.21 异曲同工的类（Alternative Classes with Different Interfaces）

- 含义：**两个类做的是类似的事（甚至互换实现都行），但暴露的方法名和参数签名却不一样**，导致调用方无法把它们当等价物替换使用。
  - 例：`class CsvReader { read(path) {} }` 和 `class JsonParser { parseFile(filePath, options) {} }` 都被用来“从文件加载列表数据”，一个参数是路径、一个参数是路径加无意义 options，方法名一个叫 `read` 一个叫 `parseFile`。
- 这与“重复代码（3.2）”的区别：3.2 强调**代码实现一样**；3.21 强调**接口（外观契约）不一致导致无法互换**。
- 治法：
  1. 用 `Rename Method`（即 `Change Function Declaration`）把方法名和参数名统一。
  2. 调整参数列表使签名兼容（必要时 `Introduce Parameter Object` 或简化签名）。
  3. 将共同行为 `Extract Superclass` 提取共同父类/接口，或把各自特有逻辑 `Move Function` 挪到别处；在 TS 中定义统一的结构类型接口 `interface DataLoader { load(source: string): Promise<Row[]> }` 让两者实现它，调用方即可无缝互换。

### 3.22 纯数据类（Data Class）

- 类只有字段与 getter/setter，行为全写在 `XxxService` 里，于是 `Service` 变成一堆拿 `d.getX()` 算来算去再 `d.setY()` 的过程式脚本。
- 治法：把围绕这些数据的核心业务规则 `Move Function` 搬进这个类（让对象自己管自己的不变量）；用 `Remove Setting Method` 去掉外部随意改状态的 setter；对外部仅作读取/序列化的场景用 `Encapsulate Record` 规范访问。
- **明确豁免 DTO / VO 结构体**：接口传输对象（DTO）、前端纯展示 ViewModel、不可变配置记录**就是用来装数据的**，纯数据没有罪。只有当业务规则被排斥在数据之外、造成流程式代码散落时才需要重构。

### 3.23 被拒绝的遗赠（Refused Bequest）

- 子类继承了父类却“嫌弃”遗产：把父类方法重写为空实现、抛异常，或者永远用不上。
- 病根：**继承用错了地方**，父类塞进了不属于所有子类的契约（违反 LSP 与 ISP）。
- 治法：
  - 只是部分子类不需要某些方法：`Push Down Method`（函数下移）把它们推到真正使用它们的子类中。
  - 子类之间有一部分共性、一部分不共：把不需要的部分留在新分支，用 `Extract Superclass` 提炼出真正干净的公共父类（例如 `Animal` 不该有 `fly()`，让 `Bird` 继承 `Animal` 并再分出会飞的子类，或干脆组合 `FlyingCapability`）。
  - 继承概念本身就不对（组合关系才是真实的）：用 `Replace Subclass with Delegate`（以委托取代子类）改为组合。

### 3.24 注释（Comments）

- Fowler 观点：当你忍不住写一大段注释来解释一段代码在干什么时，这段代码本身就在求救。
- 操作顺序：
  - 注释在解释一段固定步骤 → `Extract Function`，用函数名取代注释（注释里如果有 Why，保留为函数级简短说明）。
  - 注释在解释 `x` 变量是啥 → `Rename Variable` 或 `Extract Variable`。
  - 注释在警告“这里千万别传 null” → `Introduce Assertion` 写成真实检查代码，或者收紧参数类型为非空。
  - 注释掉的代码、过期 TODO → 直接删掉（`Remove Dead Code`）。
