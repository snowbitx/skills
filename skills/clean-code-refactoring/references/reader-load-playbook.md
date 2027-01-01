# 读者负担工程与结构简化实战手册（Minimize Reader Load × Code Judo）

本手册将 **Lauren Tan（poteto，土豆姐）在 `pstack` 与 `thermos` 中的核心工程原则**（懒惰协议、最小读者负担、先减法后加法、边界纪律、行为锁证明、Code Judo 与严格可维护性审查、编码教训到结构）翻译为**前端 Vue 3 / React / TypeScript 场景**的可执行规则，与 Fowler《重构（第 2 版）》的原子手法互补：

- **Fowler 告诉你“怎么小步、安全地搬动代码”**（操作粒度与手法名称）。
- **本手册告诉你“什么样的改动真的让代码更好懂、什么时候干脆别加抽象，以及怎么硬核证明行为没变”**（判断标准与验收底线）。

## 目录

1. 最小读者负担（Minimize Reader Load）——重构的北极星
2. 懒惰协议与先减法后加法（Laziness Protocol & Subtract Before You Add）
3. 边界纪律（Boundary Discipline）——删掉内部层层防御判空
4. Code Judo（柔道式重构）——不是把代码搬整齐，而是让分支消失
5. 严格代码审查门槛（Thermos Review Lens，用于 PR / 分支 diff 审查）
6. 行为锁（Pin）与等价性证明（含视觉对齐基线）
7. 接口演进策略：内部“迁移后删旧 API” vs 外部库“废弃过渡期”
8. 把重复教训编码进结构（Encode Lessons in Structure）

---

## 1. 最小读者负担（Minimize Reader Load）——重构的北极星

### 定义
**代码的可维护性 = 读者理解它需要付出的工作。**
行数（LOC）、圈复杂度、“Clean Architecture”都只是代理指标，真正决定读代码累不累的是两个独立的轴：

1. **追溯层数（Layers to trace）**：从一个问题到答案，中间隔着几层间接调用？
2. **必须记在脑中的状态量（State to hold）**：理解这段代码时，读者需要在脑子里同时记住多少隐藏状态或可变上下文？

### 为什么这两个轴必须同时管？
- **平得不能再平的单个文件**，如果里面有 50 个模块级可变变量（`let cache`、`let current`、`let tmp`）互相改，同样难懂（第 2 轴爆表）。
- **拆成了 6 层目录组件**（页面 → 容器 → 面板 → 列表 → 卡片 → 标签，每层把 props 往下透传），每个文件只有 20 行，但状态来源根本追不动（第 1 轴爆表）。

### 30 秒测试（读者负担的具体验收工具）
> **找一个没写过这块代码的人（或你自己假装第一次读），能不能在 30 秒内回答出两个问题：**
> 1. **“这个值（X）是从哪来的？”**
> 2. **“谁能修改它（什么情况下它会变）？”**

如果答不出来——比如 X 是一个 props 传下来又被内部 `ref(props.x)` 拷贝、然后被 3 个 `watch` 分别修改的字段，或者藏在某个全局单例里——**不要犹豫，立刻砍层数或砍状态源**。

### 落地操作清单
- **压平不配得上的层**（Collapse layers that don't earn their keep）：
  - 只有一个调用方、没有任何独立语义的薄包装组件 / `useXxx` 壳 → 直接内联（`Inline Function` / `Inline Class`）。
  - 为了“以后万一有第二种实现”建的接口抽象、适配器、工厂层，结果永远只有 1 个实现 → 删掉抽象直接用实现。
- **收缩可变状态的作用域**（优先级从高到低）：
  `纯函数返回值（不存状态）` > `组件内部局部变量（ref/useState 局部拥有）` > `父组件拥有的受控状态` > `模块级单例状态` > `全局 window 变量`。
- **派生而非同步（Derive instead of sync）**：能由源状态算出来的值一律用 `computed` / 纯表达式 / `useMemo`，绝不用第二份 `ref`/`state` + `watch`/`useEffect` 去同步（消除读者必须脑补的“同步时序”）。
- **在边界声明一次不变量，不要在每个消费者里反复声明**：
  - 反例：数据从接口拿回来时在父组件判空一次、在子组件 props 类型标成可空再判空一次、子组件内部函数里再 `if (!data) return` 三次——读者反而疑惑“这东西到底什么时候是空的？”
  - 正例：在 API 响应入口就解析成非空/明确的联合类型，内部组件直接信任并使用该类型。

---

## 2. 懒惰协议与先减法后加法（Laziness Protocol & Subtract Before You Add）

### 懒惰协议（针对 AI 乱加抽象）
写代码对 AI 来说太便宜了，所以 AI 很容易过度工程化。解决办法是**借用一个真实人类维护者的心智疲劳**：用最少的代码和最少的复杂度拿到结果。

- **优先删除**：接到“优化/重构一下”的任务时，先看有没有可以删的代码、配置、分支、文件，再看有没有可以加的。
- **保持扁平层级**：避免深抽象。**如果回答一个简单问题需要在超过 3 层文件/模块之间来回跳，就应该压平它。**
- **合并决策点**：同一个判断（比如“能不能点保存”）不要在按钮 `disabled`、表单 `validate`、提交函数开头 if、后端二次校验到处各写一份不同写法。集中到一个数据源/函数里算出结果，传递结果或简单标记。
- **最小 diff**：用能达成目标的最小改动。几行直白的代码胜过一堆“很优雅”的样板代码。
- **质疑信号穿线（Question the threading）**：当需求让你把一个新参数穿过 `Page → Form → Section → Field → Input` 五层类型定义和 props 时，**停下来**：真的需要穿 5 层吗？能不能就近查询、从已有上下文读、用 provide/inject 或 Context 跨层传、或者干脆放在一处配置对象里？
- **最高准则（Prime directive）**：**如果人类开发者会觉得维护这段代码让人身心俱疲，那就是坏方案。** 做个“懒”人，保持简单。

### 先减法后加法（Subtract Before You Add）
重构或加新需求时的**顺序纪律**：
1. **先删负重**：找出死代码（不可达分支、没有调用者的导出函数、永远传 false 的布尔 prop 分支）、孤儿样式、旧的兼容路径、重复的校验器，先删掉它们。
2. **在更简单的地基上构建**：删完之后再做新的提取或结构调整。你会惊讶地发现，原本觉得需要新建 3 个文件才能容纳的复杂度，删完死代码和薄包装后根本不存在。
3. **“也许有用”的投机性清理直接回滚**：不要顺手留下跟本次目标无关、觉得“清理一下将来可能好一点”的改动——它既不服务当前目标，又增大 diff 审查和回归风险（对应 Fowler 的最小改动原则）。

---

## 3. 边界纪律（Boundary Discipline）——删掉内部层层防御判空

前端组件代码最大的噪音来源之一：**到处都是 `?.` 和 `if (!props.data) return null` 防御性判空，类型却写着 `data: Order` 非空。** 这就是违反了边界纪律。

### 规则
> **校验、类型收窄（narrowing）与异常捕获集中在“系统边界”完成；边界内部无条件信任已声明的类型，保持业务纯函数干净。**

前端典型的**系统边界（需要防御、解析、校验的地方）**：
- HTTP / API 响应入口（后端返回的是运行时 JSON，不可信，哪怕 TS 写了 `interface` 也只是声明）。
- 浏览器 URL / 路由参数（`route.query`、URL searchParams 永远是 `string | string[] | undefined`）。
- `localStorage` / Cookie / 剪贴板读取（`JSON.parse` 出来是 `any`，格式可能是用户改坏的旧版本）。
- 表单提交 / 用户输入事件入口。
- 第三方 SDK / `postMessage` / 全局事件回调入口。

前端的**系统内部（应该信任类型、不做重复校验的地方）**：
- 已经通过边界解析好的 `Order` 传给 `<OrderCard :order="order" />`：
  - `<OrderCard>` 内部直接 `order.id`、`order.items.map(...)`（`items` 本身若定义为数组直接 `.map`，不要写 `order?.items?.map`）。
  - 校验逻辑（如“订单金额为负”）已经在边界校验过了，内部的纯计算函数 `calculateOrderTotal(order: Order)` **不要再 `if (!order || !Array.isArray(order.items))` 重复防御**——那是在为不可能发生的情况写代码，只会混淆读者对不变量的认知，还多出很多永远覆盖不到的 dead branch。
- 组件 prop 明确声明 `userId: string`（必填），子组件内就不要写 `if (props.userId) { ... } else { console.warn('userId is required') }`（真要为必填 prop 写非空保护，说明要么改 prop 为可选并定义“空态”，要么让调用方类型约束保证非空，不要运行时悄悄兜一个不伦不类的默认值）。

### 两个判断测试
1. **“这份数据现在正跨系统边界吗？”** 如果不是（它已经是内部强类型对象了），这里的防御性校验就是多余的噪音。
2. **“这坨逻辑能变成一个不依赖框架的纯函数，由薄薄的外壳调用它吗？”** 如果答案是能，立刻提取成纯函数（把解析与业务计算分离，`Split Phase`）。

---

## 4. Code Judo（柔道式重构）——不是把代码搬整齐，而是让分支消失

普通重构是把 200 行乱代码剪贴成 4 个 50 行的函数；**Code Judo** 是**重新设计数据形态或边界，让原本需要 200 行表达的逻辑，用 30 行直白代码自然成立——整片 `if-else`、模式状态、辅助缓存直接消失。**

**好重构的手感是：“回头看觉得这一切理所当然本该如此”（inevitable in hindsight）。**

### 前端最常见的 5 个 Code Judo 招式

#### 招式 A：用数据形状（Data Shape）消灭条件分支（TS 可辨识联合）
- **Before**：`{ isEdit: boolean, isCopy: boolean, taskId?: string, templateId?: string }` 组合出 8 种状态，组件里到处是 `if (isEdit && !taskId)` 或 `if (isCopy || (isEdit && taskId))`。
- **Code Judo**：改成可辨识联合 `{ kind: 'create', defaultTemplate?: string } | { kind: 'edit', task: Task }`。所有关于“有没有 taskId”的判断瞬间消失（TS 在 `kind === 'edit'` 分支直接保证 `task` 存在）。

#### 招式 B：用单一状态机 / 四态状态替代散落的布尔开关
- **Before**：`const loading = ref(false); const error = ref(false); const isEmpty = ref(false)`——3 个布尔值能组合出 8 种状态（其中大半是“又 loading 又有 error 还是 empty”的荒诞状态），每次改代码都要小心翼翼维护互斥关系。
- **Code Judo**：改成一个单一状态（或带负载的可辨识联合）：
  `type LoadState<T> = { status: 'loading' } | { status: 'error'; error: Error } | { status: 'success'; data: T }`。
  所有 `if (!loading && !error && list.length === 0)` 直接退化为 `state.status === 'success' && state.data.length === 0`，不可能的 UI 组合在结构上被消灭。

#### 招式 C：消灭“双源状态 + watch 同步”，改成源头事件驱动（Vue/React 通用）
- **Before**：A 状态改了用 `watch` 去改 B 状态，B 状态的 `watch` 又去请求接口，接口回来再改 A 状态——读者得在脑子里画一张状态传播图。
- **Code Judo**：删掉所有中间 watch，让 B 和 C 都从 A 纯派生（`computed`）；异步请求只在**用户触发的那一次事件函数里**线性 `await` 写完。没有隐式传播链，读者从上往下读一遍就懂了。

#### 招式 D：把“组件内到处散落的小判断”收敛成一份声明式配置 / 权限派生
- **Before**：模板里 5 处 `v-if="type !== 'guest' && status !== 'closed'"`、脚本里 3 处权限判断写法还各不相同。
- **Code Judo**：定义一份语义化的布尔派生（`const permissions = computed(() => ({ canEdit: ..., canExport: ... }))` 或按角色/类型的静态能力矩阵 `CAPABILITIES[type]`），模板只读语义结果（`v-if="permissions.canEdit"`），加权限规则只改一处。

#### 招式 E：利用 React `key` / Vue `:key` 自然重置状态，消灭“重置状态专用 effect/watch”
- **Before**：切换用户时，组件写 `useEffect(() => { setName(''); setErrors([]) }, [userId])` 去手动清空一堆表单内部状态。
- **Code Judo**：父组件渲染 `<UserEditor key={userId} user-id={userId} />`（Vue `:key="userId"` 同理）。`userId` 变了组件自然重新挂载，内部 `ref`/`useState` 天然回到初始值——**删掉整段 reset 代码，连“忘记重置某一个 state”的 bug 类别一起删掉**。（注意：仅当切换 key 时业务上本来就应该完全重置内部未保存状态时适用。）

---

## 5. 严格代码审查门槛（Thermos Review Lens，用于 PR / 分支 diff 审查）

当用户要求“严格 review”“深度审查分支代码质量”“严厉一点”时（或你在常规 review 中发现明显结构退化时），**不要满足于“代码能跑、格式没错”就放行**。执行以下非协商标准：

### 核心问题
- 这里有没有 **Code Judo** 式的改法，能删掉整类复杂性（而不只是把复杂性挪到别处）？
- 这次改动让模块变得更内聚、更好读了，还是更耦合、更有状态、更难扫读了？
- 逻辑放在它该在的层（canonical layer）了吗？业务规则有没有漏进通用 UI 组件、通用工具函数有没有混入特定页面的私有规则？

### 7 条硬性审查标准
1. **积极追求结构性简化**：不满足于“这里能稍微干净点”。优先推荐能**消除移动部件**的方案，而不是把同一堆复杂度打散到更多文件。
2. **千行文件红线（1000-line threshold）**：
   - **严禁一次 PR / diff 把一个原本 < 1000 行的代码文件推到 ≥ 1000 行**，除非有非常强的结构性理由。
   - 发现正在越线时，默认建议先拆出子组件、工具模块、composable/hook 或局部职责模块。
   - 若项目自身 `AGENTS.md` 规定了更严格的大小上限（比如组件不超过 300 行），优先按项目规范执行。
3. **禁止“意大利面式条件生长”（Spaghetti growth）**：
   - 特别警惕往不相关流程里硬塞“一次性的 `if`”、“临时布尔标记 `forceXxx`”、“可空模式开关”。
   - 发现“在某个通用函数/组件里又加了一个奇怪的特判 `if (fromSpecialPage && !draft)`”时，指出这是**设计问题而不是风格小瑕疵**：应该提取专门的策略、状态机分支、配置项或专用子组件，不要把主路径缠成死结。
4. **偏向干净的方案，拒绝“能跑就行”**：
   - 如果行为不变的前提下能明显更简单，推动作者/自己做成简单版；不要为了赶工而批准让代码库更乱的实现。
5. **偏好直白、朴素、可维护的代码，拒绝“黑魔法”**：
   - 警惕脆弱的一次性 hack、隐式约定（如“只要这个 ref 不为空就假装加载完了”）、用宽泛泛型机制掩盖简单数据结构假设的代码。
   - 标记所有**不加价值只加间接层的身份包装/透传壳**（identity wrappers / pass-through helpers）。
6. **类型与边界干净**：
   - 质疑没必要的可空字段（`foo?: string | undefined` 泛滥）、`unknown`/`any`、到处 `as` 强转。
   - 优先在边界用明确的类型模型解析数据，而不是用静默兜底默认值（`?? {}`）把不清晰的不变量糊住（**用默认值把错误输入悄悄吞掉 = 隐藏 bug**）。
7. **流程编排与原子性（前端同样适用）**：
   - **不必要的串行等待**：互相独立的请求被写成 `await fetchA(); await fetchB(); await fetchC()` 导致首屏白等 3 倍时间，能并行就明确建议 `Promise.all` / 并发启动（注意先确认它们之间没有真实的数据依赖）。
   - **非原子更新导致半完成状态**：连续改多个 store 字段/多个 ref 时中途抛错，导致页面一半新状态一半旧状态。尽量让派生值来自同一个原子状态对象更新（一次赋值），避免散落在多个独立 setter 中。

### 审查态度与输出纪律
- **先抓大头**：优先报结构性回归和错失的重大简化机会，再报条件缠绕、边界/类型/文件膨胀，最后才是局部可读性。**不要把大量鸡毛蒜皮的可选 nit 淹没少数几个高确定性的大问题。**
- **明确、直接、有要求，但不刻薄**：如果这段代码让代码库变得更乱，直接说出来；如果存在明显能让 100 行变成 20 行的重构，直接指出来并画出改法；不说没有信息量的“建议再想想”。
- **批准门槛（Approval Bar）**：以下问题未解决或未被充分理由豁免时，不给出“LGTM/没问题”的结论：
  - 明明存在能删掉复杂性的 Code Judo 改法却留下一堆偶然复杂度；
  - 无充分理由把文件从 <1000 行推到 >1000 行；
  - 往主流程塞进特判分支或一次性布尔 flag；
  - 加入不必要的抽象层、纯包装层或靠 `as` 强转维持的接口；
  - 重复造了项目里已有的 canonical helper 或把逻辑放错层。

---

## 6. 行为锁（Pin）与等价性证明（含视觉对齐基线）

### 什么叫“行为锁”（Pin）
**你拥有契约（You own the contract）。结构可以变，行为不能变。**
但“行为不变”必须是一个**可检验的主张**，不是一句口头保证。
- **typecheck 通过、lint 通过 ≠ 行为锁。** 它们只能证明类型和语法没破，完全抓不到“`disabled !== 1` 被改成 `!disabled` 导致 `deleted: 0` 的逻辑反了”这类错误。
- **真正的行为锁**，按可靠性排序：
  1. **特征测试 / 单元与组件测试**（Vitest + Testing Library / `@vue/test-utils`）：输入特定 props/状态，断言输出 DOM 文本/属性、emits 参数、回调触发次数。
  2. **新旧等价对拍脚本（Equivalence harness）**：在临时测试脚本中同时 import 原版（`git show HEAD:path` 导出或临时拷贝）与新版函数，喂入几百上千组有代表性的输入（正常值、0、空数组、负数、边界值、`null`/`undefined` 可选字段、异常输入），用 `assert.deepEqual` 比对返回值以及是否抛出异常。
  3. **多状态快照 / 渲染输出断言**：组件在 loading、error、empty、不同 tab/权限状态下的 HTML 快照（注意只针对稳定内容，避免随机 id/时间戳造成误报）。

### 前端视觉对齐（Visual Parity）：不靠肉眼，靠像素 Diff
对于涉及样式迁移、组件重构且 DOM 层级或 class 可能有变动、或者“要求长得一模一样”的任务：
1. **先建基线（Baseline first）**：在改代码之前，用浏览器自动化工具（如项目已有的 Playwright / Puppeteer / Storybook test runner / 浏览器控制工具）把当前页面/组件的**关键状态各截一张图**保存好（默认态、hover、展开、空态、错误态、移动端视口等，按涉及范围选取）。
2. **防作弊硬条款（Anti-shortcut clauses）**：
   - **不改测试基线、不改截图脚本断言来让测试变绿、不篡改设计稿/参考图**。如果基线本身看起来就不对（疑似原代码就有视觉 bug），**停下来报告并询问用户**，不要悄悄改基线。
3. **一次一个组件/区块比对**：改动后重新在同样环境、同样视口与数据下截图，做图像 diff（或查看前后叠图对比）。
   - 如果目标是**像素级完全一致**（如样式系统迁移、像素级还原）：非零像素 diff 就是失败，调查并修掉差异，不要挥手放过说“差不多”。
   - 如果本次任务本身就是要改样式：说明预期变化的区域，确认其余区域像素无意外漂移。
4. **清理临时截图与基线文件**：不要把这些临时验证产物混进正式功能提交里（除非项目本身就维护 visual regression 基线快照）。

### 自己把关结果（Own the verification yourself）
- 如果你把工作分派给子 agent 执行机械修改，**必须自己亲自审查最终 diff 并重跑验证命令**，不要只看子 agent 汇报的一句“测试通过了”。

---

## 7. 接口演进策略：内部“迁移后删旧 API” vs 外部库“废弃过渡期”

改内部 API（比如重构一个 composable 的参数对象、改一个内部工具函数名、改一个业务页面私有子组件的 Props）时：

### 场景 A：仓库内部可见的调用方（默认策略：Migrate callers then delete legacy APIs）
1. 引入新函数/新参数形态（或直接改原函数为新签名）。
2. **同一波把仓库里所有调用方迁移到新接口**（用 `rg` 确认没有漏掉的旧调用点，包括模板里的 kebab-case 属性名、字符串形式的路由/组件引用、测试 mock 字段名）。
3. **直接删除旧接口、旧 props 或旧函数**，不保留 `function oldApi(...) { return newApi(...) }` 的兼容壳、也不保留新旧两套并行分支。
4. 理由：每留一套兼容壳，读者读代码时就要问“到底该用哪一套？”（直接增加读者负担）。能一波迁完的就不要留“临时”壳——经验上临时壳往往会留三年。
5. **唯一例外（分批迁移的条件）**：调用方散落在多个独立仓库、当前仓库看不见的动态字符串调用，或者分 PR 上线的跨团队系统，必须分波迁移（先加新并标旧废弃 → 推动各方迁完 → 单独一个清理 PR 删旧）。

### 场景 B：对外发布的公共组件库 / 公开 SDK
Props 和导出函数属于对外公开契约（semver 约束），删除就是 breaking change：
- 用“先加后删”（Expand-Contract）：新版本同时支持新旧 props（内部归一化为新结构，并优先读新 prop），旧 prop 标 `@deprecated`，等下一个 major 版本再删除。
- 组件内部重构时注意新旧 prop 同时传入时的优先级规则，并在文档/注释中写清楚。

---

## 8. 把重复教训编码进结构（Encode Lessons in Structure）

文本规范（注释、README 叮嘱、SKILL.md 里的规则）很容易被忽略——因为读者要看到、记住并自觉配合才会生效。**凡是重复出现的代码问题，优先用机制强制，而不是再写一段文字提醒。**

### 结构强度阶梯（从最强到最弱，优先选最强的一级）
1. **类型系统让非法状态无法编译**（Type-level enforcement）：
   - 例如：与其在注释里写“新建模式下千万别传 id”，不如用可辨识联合类型让传错时直接编译报错。
   - 用品牌类型（`type UserId = string & { readonly __brand: unique symbol }`）防止把订单 ID 当用户 ID 传。
2. **Lint 规则 / CI 检查直接拦截**（Lint / CI enforcement）：
   - 例如：发现团队多次在纯函数里 import Vue/React 生命周期或写 `fetch`，直接加 ESLint `no-restricted-imports` / `no-restricted-syntax`（限制 `src/domain/**` 禁止 import axios 或 `*.vue`）。
   - 限制某目录禁用 `any`（`@typescript-eslint/no-explicit-any: error`）或在共享组件里禁用某已废弃 props 组件（`no-restricted-imports`）。
3. **唯一 canonical helper / 模块收敛**（Single canonical helper）：
   - 把常用操作收进一个不可绕过的公共函数/组合式函数，让周围代码自然模仿它（因为模型和新人会模仿周边已有代码的写法，旧反例留在代码里就是坏模板）。
4. **运行时断言 / 检查脚本**（Runtime check / script）：
   - 开发环境断言、自动化边界解析 schema 校验（如 Zod/Valibot）。
5. **文字说明 + 失败案例示例**（Textual instruction）：
   - 只有当问题确实需要人类判断、无法机械化时，才靠文字规则，并附上一个具体的坏例子（bad example）说明失败后果。

**注意闭环**：如果你作为 Agent 在审查或重构中发现自己**第二次给出同一条修改建议**（比如反复提醒“别直接改 props”或“别在 `computed` 里发请求”），检查项目是否已有对应的 lint 规则或类型约束；如果修改测试/lint 配置在本次任务权限与范围内，建议顺手补上规则（或把建议单列给用户确认），而不是只改眼前这一行代码。

---

## 致谢与许可说明

本手册第 1、2、3、5、6、7、8 节的核心工程理念与判断框架（Minimize Reader Load、Laziness Protocol、Subtract Before You Add、Boundary Discipline、Thermo-Nuclear Code Quality Review、Prove It Works / Visual Parity / 行为锁、Migrate Callers Then Delete Legacy APIs、Encode Lessons in Structure）提炼自 Lauren Tan（poteto）开源的 [pstack](https://github.com/poteto/plugins/tree/main/pstack) 与 [thermos](https://github.com/poteto/plugins/tree/main/thermos) 项目（MIT License, Copyright © 2026 Lauren Tan），并由本仓库作者翻译、重构与改写为 Vue 3 / React / TypeScript 前端代码场景的具体规则与示例。Fowler《重构（第 2 版）》方法论相关部分遵循原书方法论。
