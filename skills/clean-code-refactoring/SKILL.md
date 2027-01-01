---
name: clean-code-refactoring
description: 前端代码规范检查、前端 Code Review、Vue 3 / React / TypeScript 组件与 Hooks/Composables 重构、大组件拆分、状态管理优化、识别前端代码坏味道、按 SOLID 原则设计前端模块时使用。融合《重构（第 2 版）》24 种坏味道与重构手法在前端场景的落地。纯后端代码（SQL 表结构、微服务治理、Java/Go 服务端类继承设计）或只跑 eslint/prettier 格式化时不适用。
---

# 前端 Clean Code & Refactoring（《重构 2》× SOLID）

面向**前端工程（TypeScript/JavaScript、Vue 3、React、Pinia/Zustand 等状态管理）**的代码规范、审查与安全重构技能。
底层融合《重构：改善既有代码的设计（第 2 版）》的坏味道与小步重构方法论、SOLID 设计原则，但**全部翻译成组件、Props/Slots、Hooks/Composables、响应式与异步状态的前端语言**。

核心信念：**先保证页面表现与交互行为不变、测试可验证，再改善结构；SOLID 在前端是为了降低组件耦合和心智负担，而不是把组件拆碎或造一堆抽象层。**

优先级：用户明确指令 > 项目 `AGENTS.md` 与既有目录/代码规范 > 本技能建议。格式与基础语法交给项目 ESLint/Prettier/Biome；本技能聚焦**工具查不出来的职责、边界与耦合问题**。

## 适用边界

- **擅长处理**：`.vue` SFC、`.tsx`/`.jsx` 组件、Vue Composables / React 自定义 Hooks、Pinia/Zustand/Redux 状态切片、`api/`/`services/` 请求与数据转换层、表单/表格/弹窗复杂交互模块。
- **不套用后端套路**：前端组件通信优先用 **组合（Composition）、Props 下传、Emits/回调上传、Slots/Children 扩展**，**严禁**为了套 SOLID 去写组件类继承链（`class MyButton extends BaseButton`）、抽象工厂或重型 IoC 容器。Fowler 书里的“类/继承”在前端映射为**模块、组合式函数、配置映射与组件组合**。

## 三种工作模式

1. **代码审查 / 规范检查**（“review 下这个组件/composable”“看看哪里不优雅或违反 SOLID”“只给建议别改”）
   - 只读分析不改代码（除非用户要求修改）。
   - 按优先级输出：`文件:位置 → 坏味道/规范/SOLID 问题 → 前端具体危害（如重复渲染、状态不同步、竞态、改 A 坏 B）→ 推荐重构手法 → 建议方向`。
   - 优先报真问题（状态不一致、`watch`/`useEffect` 死循环或竞态、内存泄漏、布尔 props 爆炸、超大耦合组件），不要盯着无伤大雅的字面量或凑行数。
2. **安全重构**（“拆分这个大组件”“重构这个 hook/composable”“消除重复”“理顺状态逻辑”）
   - 默认**严格保持外部可观察行为不变**：渲染出的 DOM 结构语义与文本、样式类名与布局结构、组件对外 Props / Emits（Vue）或 Props 回调（React）契约、触发的请求时机与参数、路由跳转、本地存储读写、定时器行为。
   - **DOM 结构变更的特殊谨慎**：抽取子组件会改变 DOM 父子嵌套层级，可能影响 scoped CSS 穿透、`:deep()`、Flex/Grid 直接子元素选择器或测试选择器。拆组件时必须检查样式与测试是否依赖原 DOM 层级。
   - 公开组件 Props/Emits 签名变更用**兼容迁移**（保留旧 prop 兼容映射并标注废弃，或先确认所有父组件调用点一起改）；发现现有交互 bug 单独列出报告，**不夹带在重构里偷改**。
3. **新前端模块设计 / 开发规范指导**（“按 SOLID 设计这个表单/弹窗模块”“帮我定一套前端组件规范”）
   - 直接按前端专项规范与前端版 SOLID 落地；只为已真实存在的扩展点留接口，不为“以后万一”预留抽象。

## 《重构（第 2 版）》在前端的铁律与映射

### 小步重构铁律

- **两顶帽子（Two Hats）**：重构时不改业务逻辑、不改交互表现。看到 bug 记在旁边单列，重构验证绿了再单独修。
- **预备性重构（Make the change easy）**：加新字段/新 tab/新校验规则前如果原组件已经一坨乱麻，先小步把这块逻辑抽干净，再加新需求。
- **小步前进、每步可验证**：
  - 先跑项目现有测试与类型检查（查 `package.json` scripts，Vue 项目通常是 `vue-tsc --noEmit` + `vitest run`，React 通常是 `tsc --noEmit` + `vitest run`）。
  - 遗留组件缺测试且允许改测试：先用 Vitest + `@vue/test-utils` / Testing Library 写**特征测试**（覆盖 props 变化、用户点击/输入、emit 回调参数、接口返回渲染与 loading/error 分支）锁定现状行为。
  - 每次只做 1–2 个原子手法（先提取纯函数 → 再提取 composable/hook → 再拆展示子组件），**每步跑 `typecheck` 和相关测试**。
  - 顺序原则：**先抽逻辑，后拆 UI**。先把不依赖 DOM 的计算/校验/数据格式化提炼成纯函数，再把带状态副作用的部分收进 composable/hook，最后把模板拆成职责单一的子组件——切忌一上来把 500 行模板剪成 6 个文件互相传 20 个 props。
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
- **识别坏味道并对照《重构（第 2 版）》24 种坏味道（含前端场景对照表：每种坏味道在 `.vue`/`.tsx` 里长什么样）**：
  阅读 [references/code-smells.md](references/code-smells.md)。
- **动手重构：需要完整 61+5 个手法目录，以及大 Vue 组件拆分、React useEffect 链清理、switch 状态配置化、布尔 Props 收敛等 4 个完整前端实战案例**：
  阅读 [references/refactoring-catalog.md](references/refactoring-catalog.md)。
- **审查通用 JS/TS 表达规范（命名、函数 SLAP 抽象层级、参数设计、条件与卫语句、注释 Why/What、错误处理、不可变更新）**：
  阅读 [references/code-standards.md](references/code-standards.md)。

## 前端标准重构执行流程

1. **摸清组件契约与外部依赖**：
   - 读目标 `.vue`/`.tsx`/composable/hook 文件及子组件。
   - 用 `rg` 找出所有父组件调用处（`<MyComp` / `import MyComp` / 函数调用），记录对外的 **Props、Emits/回调、Slots、暴露的方法（`defineExpose` / `ref`）** 以及依赖的全局 Store、路由、i18n、CSS 选择器。
2. **建立验证基线**：
   - 读 `package.json` scripts 找到真实的 `test`、`typecheck`（`vue-tsc` / `tsc`）、`lint` 命令并运行确认基线通过。
   - 缺关键测试且允许补测试时，用项目已有的测试框架补交互特征测试（渲染文本、点击后 emit 的参数、接口 resolve/reject 后的 UI 状态）。
3. **诊断并制定原子步骤计划**（按“先逻辑、后状态、再 UI”排序）：
   - 示例计划：`Extract Function` 抽出价格计算与表单格式化纯函数 → `Split Phase` 把后端 DTO 转成视图模型 → 提取 `useOrderForm` composable（内聚校验与提交副作用）→ 拆 `OrderPriceSummary` 子组件 → 类型检查与测试。
4. **小步改、步步跑**：
   - 每执行 1–2 步就跑测试与类型检查；红了立即停下修当步或退回上一小步，绝不带错往下叠。
   - 移动文件/改导出名后全局搜索引用同步更新；检查 CSS `scoped`、组件样式引入路径、自动导入（Vue `auto-import`）配置是否覆盖新文件位置。
5. **交付核对与汇报**：
   - 检查 diff 没有格式化风暴、没有改业务行为、没有残留 `console.log` / 注释死代码 / 多余 `any`。
   - 汇报结构：识别到的前端坏味道/SOLID 点 → 应用了哪些《重构》手法（可用原名） → 运行了哪些验证命令与结果 → 刻意未改的历史怪癖或单独发现的 bug。
