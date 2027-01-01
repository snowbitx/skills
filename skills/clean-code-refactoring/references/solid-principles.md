# SOLID 设计原则深度指南与反过度设计

SOLID 由 Robert C. Martin（Uncle Bob）提出，目的是让软件系统在面对需求变化时更容易修改、理解和扩展。

**核心哲学（必须先内化）**：
- SOLID 是**方向标**，不是**打卡清单**。它解决的核心矛盾是：**耦合失控导致变化成本指数上升**。
- 每项原则都服务于同一个终极判断：**“如果明天业务改了一块规则，我需要动几个不相关的地方？会不会不小心弄坏没改的部分？”**
- 对于没有 OOP 类体系的模块（纯函数文件、React Hooks / Vue Composables、Go 模块），SOLID 同样适用——把“类”替换理解为“模块 / 函数 / 组件 / 包”。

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

注意：不是“一个函数只能做一件事”（那是函数粒度的描述，极端执行容易导致把函数拆成碎片）。SRP 的“一件事”指的是**同一个业务角色/利益相关者的关注点（变化轴，Axis of Change）**。

### 怎么判断违反 SRP（结合《重构》坏味道）
- 对应坏味道：**发散式变化（Divergent Change, 3.7）**、**过大的类（Large Class, 3.20）**、**过长函数（Long Function, 3.3，高低抽象层级混杂时）**。
- 判断问句：“这个文件/类里的代码，分别因为什么不同来源的需求变更而修改？”
  - 如果回答里同时出现：“财务说要调税率公式”、“产品经理说要换列表样式”、“运维说数据库字段要迁移”、“法务说要改隐私协议文案”——这就是典型的多变化轴混杂在一个模块里。

### 重构药方
1. **按变化轴分簇**：列出类/模块中所有字段与方法，观察哪些字段只被哪组方法使用，哪些方法总在同一批业务需求里改动。
2. `Extract Class` / 拆文件模块：把不同变化轴的部分拆成独立模块（如 `OrderPricing` 管计价规则、`OrderRepository` 管持久化、`OrderNotifier` 管通知）。
3. 原类若保留，变成协调者（Facade / 应用服务），只负责串起几个小模块的调用顺序——协调者本身也只有一个变化原因：“业务流程编排顺序变了”。

### 常见误用
- 把 SRP 当成“一个函数只能有一行代码”或“一个文件只能导出一个函数”。围绕同一个内聚概念组织的几个相关操作放在一起，完全符合 SRP。

---

## 2. O — 开闭原则（Open/Closed Principle）

### 准确定义
> “软件实体（类、模块、函数等）应该对扩展开放，对修改封闭。” —— Bertrand Meyer

现实解释：当增加一种新的业务变体时，优先通过**增加新的策略实现/映射项/模块**来完成，而**不需要反复修改已经测试通过的存量分支逻辑**。这样新增变体不会意外弄坏老变体。

### 怎么判断违反 OCP（结合《重构》坏味道）
- 对应坏味道：**重复的 switch（Repeated Switches, 3.12）**、**霰弹式修改（Shotgun Surgery, 3.8）**、散弹式 `if (type === ...)`。
- 判断问句：“每加一个会员等级 / 支付渠道 / 导出格式，是不是都要回来改同一个文件里的一串 `switch(type)`，或者在 N 个文件里搜同一个类型编码改 `if`？”

### 重构药方
- 手法：`Replace Conditional with Polymorphism`、`Replace Type Code with Subclasses`、`Parameterize Function`。
- **关键认知：OCP 不等于“必须用类继承”**。在 TypeScript/JS/Go 中，三种方式都符合 OCP：
  1. **继承多态**：抽象基类/接口 + 子类覆写方法。
  2. **策略表 / 字典分发（Strategy Map）**：`Record<Kind, Handler>`，每种策略是独立函数或对象。适合分支多、无共享状态的函数式场景。
  3. **依赖注入行为函数**：把可变的步骤作为参数传入（`Parameterize Function` 的高阶版），如 `retry(fetcher, { onRetry })`、Express/Vue 生命周期钩子。

### 常见误用（过度设计重灾区）
- **见到任何 `if` 或 `switch` 都要改成多态类继承**：只有 2 个分支、全项目只有一处用到的 `if (env === 'dev')` 是最直白清晰的代码。为了 OCP 造 4 个类 + 1 个接口 + 1 个工厂，严重违背 KISS/YAGNI。
- **为假想中的变化轴预留抽象**：今天只有微信支付，就硬造 `PaymentStrategyFactory` 说“万一以后要支持比特币呢”。OCP 保护的是**已经识别出的真实变化趋势**，不是算命。

---

## 3. L — 里氏替换原则（Liskov Substitution Principle）

### 准确定义（契约视角，最易被误解）
子类型对象 `S` 能替换基类型 `T` 出现在程序的任意位置，而不让调用方察觉到行为不符合契约。落到代码契约上有四条硬规则：

1. **前置条件不能加强（Preconditions cannot be strengthened）**：
   - 父类方法接受 `0 ~ 100` 的输入，子类重写后却要求必须是 `> 50` 的偶数否则抛错——违反 LSP。子类只能接收**等于或更宽泛**的输入。
2. **后置条件不能削弱（Postconditions cannot be weakened）**：
   - 父类承诺 `getSortedItems()` 返回按价格升序的数组，子类重写后返回未排序数组——违反 LSP。子类必须兑现**相同或更严格**的结果承诺。
3. **不抛契约外的异常**：
   - 父类方法只抛声明的业务异常，子类重写后因为不支持该操作直接抛 `NotImplementedError` / `UnsupportedOperationError`——违反 LSP。调用方按父类契约正常调用却意外崩掉。
4. **保持父类的不变量与历史约束**：
   - 经典案例“正方形继承矩形”：`Rectangle` 允许 `setWidth(w)` 只改宽度不改高度；`Square.setWidth(w)` 为了保持正方形把高度也改了。调用方写通用的 `resize(rect)`（先设宽 5 再设高 4，预期面积 20）传入 `Square` 时，面积变成 25——**这就是 LSP 被破坏的铁证**。

### 怎么判断违反 LSP（结合《重构》坏味道）
- 对应坏味道：**被拒绝的遗赠（Refused Bequest, 3.23）**；调用方代码里出现 `if (x instanceof SubClass)` 专门给某个子类的怪癖打补丁。
- 审查利器：在 TS 代码中搜索 `as any` 或 `as unknown as`——如果子类实现靠强转空对象 `{} as T` 来蒙混接口检查，运行时一定会在某处爆炸，这几乎总是隐性 LSP 违反。

### 重构药方
- 子类只有部分方法用得上：`Push Down Method` / `Push Down Field` 把特殊方法移出父接口，只放到真正需要它的子类里（同时也在践行 ISP）。
- 继承层次分错：`Extract Superclass` 把真正的公共契约抽成干净的父类；或用 `Replace Subclass with Delegate` / `Replace Superclass with Delegate` **改成组合**。
- 继承概念本身冲突（如 Square/Rectangle）：**放弃继承，改用组合或独立接口**。用 TS 的 `interface AreaMeasurable { area(): number }` 让 `Rectangle` 和 `Square` 各自独立实现，不共享 `setWidth` 契约，冲突自然消失。

---

## 4. I — 接口隔离原则（Interface Segregation Principle）

### 准确定义
> “客户端不应该被迫依赖于它不使用的接口。”

核心思想：**按“使用方（Client）的角色和用途”切分接口，而不是按“实现方的类结构”切分接口。** 一个 20 个方法的胖接口，只读报表模块只用其中 1 个查询方法，却被迫依赖整个胖接口：一旦另外 19 个写方法的签名变了，只读模块也得跟着改编译和 mock，这就是不必要的耦合。

### 怎么判断违反 ISP
- **实现方**：为了完成一个接口，不得不写一堆 `throw new Error('not supported')` 或空方法 `{}`（同时违反 LSP 的前兆）。
- **调用方**：函数签名接收一个巨型对象 `service: OrderSystem`，函数体里只调了 `service.findOrderById(id)`，写单测时被迫 mock 整个 `OrderSystem`。
- **前端场景**：组件 props 接收了整个 `store` 或整个 `userContext`（30 个字段、10 个方法），组件只用 2 个字段——结果其他 28 个字段变化时，这个组件跟着无效重渲染（Vue/React 性能隐患）。

### 重构药方（TS 中有极简利器）
- **在调用方模块声明窄接口（接口倒置归属）**：不需要拆碎原实现类，直接在消费方模块声明“我只需要你长这样”。TS 的结构类型系统（Structural Typing）原生支持：
  ```ts
  // 在只读报表模块内部声明自己的最小需求
  interface OrderLookup {
    findOrderById(id: string): Promise<Order | null>
  }

  export async function generateReport(repo: OrderLookup) {
    // ...
  }
  ```
  任何拥有 `findOrderById` 方法的对象（包括原来的巨型 `OrderRepository`）都可以直接传进来，零适配成本，天然同时满足 ISP 与 DIP。
- **类型工具辅助**：`type ReadonlyOrderRepo = Pick<OrderRepo, 'findOrderById'>`。
- **函数参数更彻底**：如果只需要一个值或一次异步拉取，直接把参数定义为 `fetchOrders: () => Promise<Order[]>`，连接口名都不用起。
- **组件 props 瘦身**：只声明组件模板/逻辑里真正用到的 props 字段与 emit 回调，不把整个 Router/Store 传进去。

---

## 5. D — 依赖倒置原则（Dependency Inversion Principle）

### 准确定义（两层含义缺一不可）
1. **高层模块不应该依赖低层模块，两者都应该依赖抽象**：
   - 高层 = 业务政策与核心规则（“下单要扣库存并发券”）。
   - 低层 = 具体技术实现细节（“MySQL 执行 SQL”、“调顺丰 HTTP API”、“发 Kafka 消息”）。
   - 没有 DIP 时：核心业务函数里直接 `import axios` 拼 URL、拼 SQL、调用具体第三方 SDK。结果业务规则改不了底层细节也跟着动；想写个不连数据库、不发网络请求的快速单测极其困难。
2. **抽象不应该依赖于细节，细节应该依赖于抽象（端口归高层所有）**：
   - 接口（Port）应该由**使用它的业务方**定义，用**业务语言**命名（如 `PaymentGateway.charge(orderId, amount)`），而不是照抄第三方 SDK 的类方法签名（如 `HttpClient.post(url, headers, body)`）。
   - 如果所谓的接口只是把某个 SDK 的 15 个方法原样搬了一遍，那你的抽象依然被低层细节绑架了。

### DIP ≠ 必须用重型 DI 容器
在 TS/JS/Go 中，**构造函数参数、工厂函数闭包参数就是最简单可靠的依赖注入**，完全不需要引入 IoC 容器框架：

```ts
// 1. 抽象由高层业务定义（放在 domain 层）
export interface OrderRepository {
  save(order: Order): Promise<void>
}

// 2. 高层业务策略通过参数接收抽象（带默认值的生产依赖也可缺省注入）
export function createOrderService(
  repo: OrderRepository,
  now: () => Date = () => new Date(),
) {
  return {
    async place(order: Order) {
      const stamped = { ...order, createdAt: now() }
      await repo.save(stamped)
      return stamped
    },
  }
}

// 3. 低层具体实现放在 infrastructure 层，依赖 domain 定义的接口
export class MySqlOrderRepository implements OrderRepository {
  async save(order: Order) { /* 执行 SQL */ }
}

// 4. 组装根（Composition Root：main.ts / server.ts）负责把具体实现接进来
const orderService = createOrderService(new MySqlOrderRepository())
```
上面 `now: () => Date = () => new Date()` 连系统时间这个隐式全局依赖也解耦了：测试时传入 `() => new Date('2027-01-01')` 就能 100% 稳定测试时间字段。

### 常见误用
- **到处 `new` 对象 = 违反 DIP？错。** 业务内部 `new Money(10)`、创建不可变值对象、创建内部纯逻辑对象直接 `new` 天经地义。DIP 针对的是**跨边界的、易变的、基础设施级的外部依赖**（DB、HTTP、文件系统、消息队列、第三方 SDK、系统时钟/随机源）。
- **模块之间完全不能 import？错。** 大家 import 同一份接口/类型定义正是 DIP 想要的；DIP 禁止的是高层直接 import **低层的具体实现类并硬编码依赖它**。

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
