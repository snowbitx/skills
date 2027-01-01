---
name: clean-code-refactoring
description: 前端代码规范检查、前端 Code Review、Vue 3 / React / TypeScript 组件与 Hooks/Composables 重构、大组件拆分、状态管理优化、识别前端代码坏味道、按 SOLID 原则与《重构（第 2 版）》降低读者负担/减法重构时使用。纯后端代码（SQL 表结构、微服务治理、Java/Go 服务端类继承设计）或只跑 eslint/prettier 格式化时不适用。
---

# 前端 Clean Code & Refactoring（《重构 2》× SOLID × 读者负担工程）

面向**前端工程（TypeScript/JavaScript、Vue 3、React、Pinia/Zustand 等状态管理）**的代码规范、审查与安全重构技能。
融合三套方法论并翻译成组件、Props/Slots、Hooks/Composables、响应式与异步状态的语言：
1. **《重构（第 2 版）》**：24 种坏味道、61+5 个原子重构手法、小步安全重构纪律。
2. **SOLID 设计原则**：以前端组合、窄 Props、配置映射和请求层隔离落地（不用类继承）。
3. **Lauren Tan（poteto，土豆姐）pstack / thermos 工程准则**：最小读者负担（Minimize Reader Load）、懒惰协议与先减法后加法、行为锁证明、Code Judo 与严格可维护性审查（详细操作与来源注明见 [references/reader-load-playbook.md](references/reader-load-playbook.md)）。

核心信念：**先锁住行为（行为锁，而非“能编译就行”），再做真正减少阅读心智负担的改变。重构的目标不是把乱代码搬进更多文件，而是让读者用更少的跳转和更少的隐藏状态理解同一件事——读者负担没降的重构就不该合并。**

优先级：用户明确指令 > 项目 `AGENTS.md` 与既有目录/代码规范 > 本技能建议。格式与基础语法交给项目 ESLint/Prettier/Biome；本技能聚焦**工具查不出来的职责、边界与耦合问题**。

## 适用边界

- **擅长处理**：`.vue` SFC、`.tsx`/`.jsx` 组件、Vue Composables / React 自定义 Hooks、Pinia/Zustand/Redux 状态切片、`api/`/`services/` 请求与数据转换层、表单/表格/弹窗复杂交互模块。
- **不套用后端套路**：前端组件通信优先用 **组合（Composition）、Props 下传、Emits/回调上传、Slots/Children 扩展**，**严禁**为了套 SOLID 去写组件类继承链（`class MyButton extends BaseButton`）、抽象工厂或重型 IoC 容器。Fowler 书里的“类/继承”在前端映射为**模块、组合式函数、配置映射与组件组合**。

## 三种工作模式

1. **代码审查 / 规范检查**（“review 下这个组件/composable”“看看哪里不优雅或违反 SOLID”“只给建议别改”）
   - 只读分析不改代码（除非用户要求修改）。
   - 按优先级输出：`文件:位置 → 坏味道/规范/SOLID 问题 → 前端具体危害（如重复渲染、状态不同步、竞态、改 A 坏 B）→ 推荐重构手法 → 建议方向`。
   - 优先报真问题（状态不一致、`watch`/`useEffect` 死循环或竞态、内存泄漏、布尔 props 爆炸、超大耦合组件、层层穿透的薄封装与过度防御判空），不要盯着无伤大雅的字面量或凑行数。**严格审查模式**（“严苛一点”“像 thermos 那样审”“找 code judo”）下：不做“把能跑的代码改得更整齐就行”的放水审查，主动寻找能**删掉整片分支、模式开关与多余状态**的结构重排，并执行 [references/reader-load-playbook.md](references/reader-load-playbook.md) 的审查门槛（千行文件红线、spaghetti 条件生长拦截、拒绝薄包装与冗余 `as any`）。
2. **安全重构**（“拆分这个大组件”“重构这个 hook/composable”“消除重复”“理顺状态逻辑”）
   - 默认**严格保持外部可观察行为不变**：渲染出的 DOM 结构语义与文本、样式类名与布局结构、组件对外 Props / Emits（Vue）或 Props 回调（React）契约、触发的请求时机与参数、路由跳转、本地存储读写、定时器行为。
   - **DOM 结构变更的特殊谨慎**：抽取子组件会改变 DOM 父子嵌套层级，可能影响 scoped CSS 穿透、`:deep()`、Flex/Grid 直接子元素选择器或测试选择器。拆组件时必须检查样式与测试是否依赖原 DOM 层级。
   - **公开接口改动分场景，不盲目留兼容壳**：
     - **仓库内部私有组件 / Composable / 工具函数**：若当前仓库能搜到全部调用方，优先**同一波把所有调用方迁完并直接删除旧接口**（不留 `旧函数 → 调新函数` 的双路径壳，那只会增加读者负担）；跨多个不可见包时才分批迁移。
     - **对外发布的公共组件库 / 公开包 API**：才保留带 `@deprecated` 的旧 prop/函数映射做过渡（Expand-Contract），并说明外部破坏性影响。
   - 发现现有交互 bug 或缺失功能时**单独列出报告**（或将结构重构与 bugfix 拆成先后独立步骤），**不夹带在重构里偷改**。若确需变更外部契约或做重新设计（redesign），明确告知用户这不再是纯重构并确认范围。
3. **新前端模块设计 / 开发规范指导**（“按 SOLID 设计这个表单/弹窗模块”“帮我定一套前端组件规范”）
   - 直接按前端专项规范与前端版 SOLID 落地；只为已真实存在的扩展点留接口，不为“以后万一”预留抽象。

## 《重构（第 2 版）》在前端的铁律与映射

### 小步重构铁律

- **两顶帽子（Two Hats）**：重构时不改业务逻辑、不改交互表现。看到 bug 记在旁边单列，重构验证绿了再单独修。
- **预备性重构（Make the change easy）**：加新字段/新 tab/新校验规则前如果原组件已经一坨乱麻，先小步把这块逻辑抽干净，再加新需求。
- **小步前进、每步可验证**：
  - 先跑项目现有测试与类型检查（查 `package.json` scripts，Vue 项目通常是 `vue-tsc --noEmit` + `vitest run`，React 通常是 `tsc --noEmit` + `vitest run`）。
  - **类型检查与 lint 只是底线，不等于行为锁（Pin）**：`tsc` 绿灯证明不了“筛选结果没变少、emit 参数没换序、loading 状态没卡住”。真正的行为锁是**特征测试、快照、新旧实现等价对拍脚本（equivalence harness），或组件多状态截图基线 diff**。遗留组件缺测试且允许改测试：先用 Vitest + `@vue/test-utils` / Testing Library 写特征测试锁定现状行为；暂时无法写测试时，用临时 Node/TS 对拍脚本跑旧逻辑 vs 新逻辑验证输出一致（验证完清理临时脚本或保留在测试目录中）。
  - 每次只做 1–2 个原子手法（先提取纯函数 → 再提取 composable/hook → 再拆展示子组件），**每步跑 `typecheck` 和相关测试**。
  - 顺序原则：**先抽逻辑，后拆 UI**。先把不依赖 DOM 的计算/校验/数据格式化提炼成纯函数，再把带状态副作用的部分收进 composable/hook，最后把模板拆成职责单一的子组件——切忌一上来把 500 行模板剪成 6 个文件互相传 20 个 props。
- **先减法后加法（Subtract Before You Add）+ 懒惰协议**：
  - 动手加新抽象前，先问能不能**删掉代码解决问题**：清理死代码与未用 props/exports、合并重复的判空与校验、内联只调用一次且无独立语义的单行薄包装（`Inline Function`）、删掉冗余中间层。
  - 警惕“信号穿线（Signal Threading）”：为了拿一个值，逼着穿过 4 层 props / 参数一路传下去，先停下来找更短的路径（如就近派生、查询源数据、`provide/inject` 或收敛在一个配置对象里）。
- **读者负担回滚判据（北极星）**：重构成功的标准是**读者负担下降**——跳转层数更少、隐藏/可变状态更少、命名离行为更近。若改完 diff 只是把同量复杂度从一个文件搬到三个新文件（或者主组件只是多了解构 25 个返回字段的一行 composable 调用），**这步重构就是失败的，应当回滚或换更直接的切法**。
- **坏味道是气味，不是死规定**：组件不是越小越好。拆出只被一个父组件用、props 接口却有 15 个字段的微型子组件（过度碎片化）反而更难维护。

### 书中“面向对象术语” → 前端术语对照（关键翻译表）

| Fowler 原术语 | 在前端代码里的等价物 | 首选前端手法/载体 |
| --- | --- | --- |
| `Extract Class`（提炼类） | 把一组围绕同一职责的响应式状态、计算与方法抽离 | **提取 Composable（`useXxx`）/ 自定义 Hook（`useXxx`）**，或拆出独立的领域纯函数模块 |
| 抽取界面部分职责 | 把一个复杂区块的视图 + 私有交互独立 | **提取子组件**（`.vue` SFC 或子 `.tsx` 组件），通过类型化 Props + Emits/回调 + Slots 通信 |
| `Extract Superclass` / 继承复用 | 多个页面/组件共享逻辑或骨架 | 共享逻辑用 **Composable/Hook**；骨架复用用 **Slots / Children 组合**（拒绝组件继承） |
| `Move Field`（搬移字段） | 响应式状态放错位置（放全局其实在局部用，或放子组件其实父组件要共享） | 状态下沉（留在最内层使用的组件）或状态提升（Lift State Up），收进 Pinia/Zustand |
| `Move Function`（搬移函数） | 工具函数/业务规则写在某个组件里却处理别的模块的数据 | 把纯函数移到对应领域模块 `utils/` / `domain/`，或移到拥有该数据的对象方法/服务模块里 |
| `Replace Type Code with Subclasses` / 多态 | 按 `type` / `status` / `platform` 渲染不同 UI 或执行不同逻辑 | **组件映射表（Component Map）**、**策略函数映射 `Record<Key, Handler>`**、**动态 `<component :is>`**（Vue） |
| `Replace Function with Command` | 一个复杂交互带了一大堆临时变量和步骤函数拆不动 | 封装成 **Composable / Hook 返回 `{ state, actions }`**，内部用闭包变量管理临时状态 |

## 前端版 SOLID 速查（不写继承，照样 SOLID）

详细规则、代码级反例与正反对比见 [references/solid-principles.md](references/solid-principles.md)。

| 原则 | 前端含义 | 典型前端坏味道/反模式 | 推荐重构方向 |
| --- | --- | --- | --- |
| **S**RP 单一职责 | 一个组件/composable 只因**一类变化原因**而改（如“订单表单字段规则变了”和“表格列样式改了”和“全局主题换了”是三件事） | 600 行 SFC/TSX：又管表单校验、又请求 5 个接口、又轮询、又拼报表导出字符串、又画弹窗 | `Extract Function`（纯计算）→ 提取 `useXxx`（副作用/状态）→ 拆展示子组件；抽离 API 请求层 |
| **O**CP 开闭原则 | 新增一种状态/类型/业务场景时，**增加配置或策略文件**，而不是回头改一个巨型 `v-if/v-else` 链或 200 行 `switch` | 模板里到处是 `v-if="type==='A'"` 或在列表、详情、导出里重复写 3 遍 `switch(status)` | 抽 `Record<Status, StatusMeta>` 配置映射、组件映射表、Slots 分发；拒绝布尔 props 叠加爆炸 |
| **L**SP 里氏替换 | **替换实现而不让调用方意外**：自定义基础组件遵守原生/通用契约；同一接口的不同实现保持相同的 props/事件/返回值行为 | 封装 `<MyButton>` 吞掉原生 `disabled` 或 `onClick`；表单控件宣称支持 `v-model` 却只 emit 不更新；实现同一受控接口却偶尔返回空值 | 对齐通用契约类型（`ButtonHTMLAttributes` / 统一受控协议）；保持受控语义一致；组合包装而非魔改行为 |
| **I**SP 接口隔离 | **组件 Props 与函数入参按“最小必需”声明**，调用方不需要把整个大对象塞进来 | 子组件只要 `user.name` 却接收整个 `UserDetail`；props 传整个 Pinia store / router / form 实例层层往下传；一个弹窗组件塞 20 个布尔 props 适配 5 种业务 | `Pick<User, 'id' \| 'name'>` 窄 props；拆细粒度 props 或聚合 `config` 对象；多模式差异大时用 Slots 或拆专用组件 |
| **D**IP 依赖倒置 | **UI 与业务逻辑不直接绑死具体技术细节（URL 字符串、`localStorage` key、第三方 SDK）**；纯逻辑通过参数接收依赖 | Composable 或业务纯函数里直接 `fetch('/api/xxx')`、`localStorage.getItem('token')`、直接 `import` 某个埋点/上传 SDK 单例 | 抽 `api/` 请求层隔离后端 DTO 与 UI ViewModel；Composable 接受 api 函数/配置参数（可带默认实现）；Vue `provide/inject` 或 React Context 传服务接口 |

### 前端 SOLID 反过度设计红线

- **拒绝组件继承**：Vue/React 里不用 `extends` 做业务组件复用，一律用组合（Composable/Hook + Slots/Children）。
- **拒绝为简单展示拆一堆空壳组件**：模板只有 10 行且没有独立状态/交互时，留在原组件里比一个跳转文件更易读。
- **拒绝滥用 `useMemo`/`useCallback`（React）或 `computed` 套娃（Vue）**：没有昂贵计算或明确的引用稳定性需求时，不要为了“性能洁癖”包一层（先测量再优化）。
- **不要为静态映射建策略工厂类**：`statusMap[status]` 一个类型安全的对象字面量就是前端最好的 OCP。

## 按需阅读参考资料（Progressive Disclosure）

根据当前任务选择 1–2 个文件阅读，**不要一次性全部读入**：

- **处理 Vue SFC、React 组件、Hooks/Composables、Props/Slots 设计、状态管理（Pinia/Zustand）、请求竞态与 loading/error/empty、样式与渲染性能、前端 TS 类型规范**：
  必读 [references/frontend-standards.md](references/frontend-standards.md)。
- **审查/设计模块结构，判断是否违反前端版 SOLID，区分真解耦与过度抽象**：
  阅读 [references/solid-principles.md](references/solid-principles.md)。
- **需要执行最小读者负担法则、30 秒测试、懒惰协议与先减法后加法、边界纪律（去掉层层重复判空）、Code Judo（删掉整片分支的重构）、千行文件红线与严格代码审查门槛、视觉对齐截图基线、把重复教训编码进 lint/类型系统**：
  阅读 [references/reader-load-playbook.md](references/reader-load-playbook.md)。做**严格代码审查（如审查 PR / 分支 diff）**或准备做**中等及以上规模重构**时优先阅读。
- **识别坏味道并对照《重构（第 2 版）》24 种坏味道（含前端场景对照表：每种坏味道在 `.vue`/`.tsx` 里长什么样）**：
  阅读 [references/code-smells.md](references/code-smells.md)。
- **动手重构：需要完整 61+5 个手法目录，以及大 Vue 组件拆分、React useEffect 链清理、switch 状态配置化、布尔 Props 收敛等 4 个完整前端实战案例**：
  阅读 [references/refactoring-catalog.md](references/refactoring-catalog.md)。
- **审查通用 JS/TS 表达规范（命名、函数 SLAP 抽象层级、参数设计、条件与卫语句、注释 Why/What、错误处理、不可变更新）**：
  阅读 [references/code-standards.md](references/code-standards.md)。

## 前端标准重构执行流程

完整说明见 [references/reader-load-playbook.md](references/reader-load-playbook.md)，概要七步如下：

1. **钉死行为锁（Pin the contract）**：摸清 Props / Emits / Slots / 路由 / Store / CSS 等外部契约；跑现有测试，并用**特征测试、快照、输入输出对拍脚本或多状态截图基线**锁定当前行为。**只用 typecheck/lint 当验证不够。**
2. **说清目标形态（Target Shape）**：用一句话说明如果今天从零写，这块代码的模块边界、Props/状态形状和调用链应该长什么样（拒绝边改边想、改到哪算哪）。先找有没有 **Code Judo**——能否换一种结构让整片 `if`、模式或状态直接消失？
3. **先减法后加法（Subtract First）**：先删死代码/死分支、内联单调用薄包装层、合并重复校验、砍掉冗余 `any`/`unknown` 防御；把地基清干净再上结构改动。
4. **小步结构移动（Small Steps）**：按“先纯函数 → 再 Composable/Hook → 再 UI 子组件”小步前进，**每步保持行为锁全绿**。内部 API 改签名时同波迁移所有调用方并删掉旧 API（仅跨不可见包或外部公共库保留过渡壳）；重命名后搜索字符串/模板引用检查漏网之鱼。
5. **在真实产物上证明一致（Prove on Real Artifact）**：重构后在真实组件/页面环境验证：单测与类型检查之外，对关键逻辑跑新旧等价对比；涉及视觉/布局调整时用截图 diff 比对关键状态（绝不靠“我看着差不多”）。
6. **读者负担验收（Reader Load Check）**：过一遍**30 秒测试**（“这个数据从哪来、谁能改它”能否 30 秒内答出）、检查层数与隐藏可变状态是否减少；文件行数是否符合项目规范及千行红线。**读者负担没下降或反而上升的部分，直接回滚（revert）。**
7. **整理提交与汇报**：把改动整理为易读的有序切片（如：① 删死代码/减法清理 → ② 纯逻辑抽离与结构重排 → ③ 子组件/接口收尾），每个切片各自行为锁通过。汇报时给出：**目标形态变化 → 用了什么行为锁（Pin）→ 等价性/视觉验证结果 → 读者负担变化（删了多少行、少了几层、少了哪些状态）→ 刻意没改的怪癖**。
