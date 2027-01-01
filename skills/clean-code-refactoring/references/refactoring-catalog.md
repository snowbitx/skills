# 重构手法目录与分步指南（《重构（第 2 版）》）

本文件分两部分：
1. **完整目录速查**：第 6–12 章书中全部 **61 个**标准手法（编号、中文原版名、英文名、一句话作用），以及官网目录（refactoring.com/catalog）额外收录的 **5 个**扩展手法。
2. **高价值手法分步操作与代码示例**：针对日常重构最常用到的手法，给出安全操作步骤与 TS/JS 示例，避免“知道名字但下手就改错”。

---

## 第一部分：完整目录速查

### 第 6 章：第一组重构（基础与函数组合）

| 编号 | 中文名 | 英文名 | 一句话作用与场景 |
| --- | --- | --- | --- |
| 6.1 | 提炼函数 | `Extract Function`（旧名 Extract Method） | 把一段能用一个意图说清的代码块提炼成独立函数 |
| 6.2 | 内联函数 | `Inline Function` | 函数体比函数名还直观（纯转发/薄包装）时，把调用处直接换回函数体并删函数 |
| 6.3 | 提炼变量 | `Extract Variable`（旧名 Introduce Explaining Variable） | 把复杂表达式结果存进一个解释含义的局部常量 |
| 6.4 | 内联变量 | `Inline Variable`（旧名 Inline Temp） | 变量名没有比表达式本身多提供信息时，用表达式直接替换变量 |
| 6.5 | 改变函数声明 | `Change Function Declaration`（含 Rename Function / Add Parameter / Remove Parameter / Change Signature） | 改名、增删参数或调整参数顺序；公开接口用“新增+委托+迁移”安全过渡 |
| 6.6 | 封装变量 | `Encapsulate Variable`（旧名 Encapsulate Field / Self-Encapsulate Field） | 用访问函数（getter/setter 或函数）包住对变量的读写，先收口所有访问点 |
| 6.7 | 变量改名 | `Rename Variable` | 让变量名清晰表达它代表的含义（先改局部，公共字段需慎重同步外部 key） |
| 6.8 | 引入参数对象 | `Introduce Parameter Object` | 把总是一起出现的一组参数聚合成一个对象类型/接口 |
| 6.9 | 函数组合成类 | `Combine Functions into Class` | 把操作同一份数据、紧密协作的一组函数和数据收拢成一个类 |
| 6.10 | 函数组合成变换 | `Combine Functions into Transform` | 把对同一份输入数据做连续变换的多个函数组合成一次结构化变换（如深度转换对象） |
| 6.11 | 拆分阶段 | `Split Phase` | 把一个大函数拆成界限分明的前后两段（如“解析原始数据”与“计算业务结果”），两段之间用显式中间数据结构传递 |

### 第 7 章：封装

| 编号 | 中文名 | 英文名 | 一句话作用与场景 |
| --- | --- | --- | --- |
| 7.1 | 封装记录 | `Encapsulate Record`（旧名 Replace Record with Data Class） | 对普通对象字面量/Map 字段的直接点属性读写，收敛到统一的 getter/setter 函数 |
| 7.2 | 封装集合 | `Encapsulate Collection` | 不暴露内部数组/Map 可变引用，提供受控的增删方法与只读视图 |
| 7.3 | 以对象取代基本类型 | `Replace Primitive with Object`（旧名 Replace Data Value with Object / Replace Type Code with Class） | 把简单字符串/数字升级为承载领域规则与行为的值对象（如 `Money`、`DateRange`） |
| 7.4 | 以查询取代临时变量 | `Replace Temp with Query` | 用纯函数/getter 计算取代只赋值一次的中间临时变量，消除多余状态 |
| 7.5 | 提炼类 | `Extract Class` | 当一个类承担两类职责时，把相关字段和方法拆出去组成新类 |
| 7.6 | 内联类 | `Inline Class` | 类不再承担独立职责（太琐碎或重构后剩下的空壳）时，把它合并进使用它的类 |
| 7.7 | 隐藏委托关系 | `Hide Delegate` | 在持有委托对象的类上封装一个直达方法，外部调用方不必再穿透 `a.getB().doC()` |
| 7.8 | 移除中间人 | `Remove Middle Man` | 如果一个类大部分方法都只是转发委托，让调用方直接访问被委托对象，删掉转发方法 |
| 7.9 | 替换算法 | `Substitute Algorithm` | 用更清晰或更高效的算法整体替换某个函数体内的算法实现（先确保测试锁定行为，再替换） |

### 第 8 章：搬移特性

| 编号 | 中文名 | 英文名 | 一句话作用与场景 |
| --- | --- | --- | --- |
| 8.1 | 搬移函数 | `Move Function`（旧名 Move Method） | 把函数移到它使用最多、关系最密切的那个类或模块中，减少跨模块耦合 |
| 8.2 | 搬移字段 | `Move Field` | 把字段移到它更常被使用或最该拥有它的对象中 |
| 8.3 | 搬移语句到函数 | `Move Statements into Function` | 调用某个公共函数时前后总有相同的语句，把这些语句下沉进公共函数体 |
| 8.4 | 搬移语句到调用者 | `Move Statements to Callers` | 函数与部分调用方有分歧时，把分歧语句移回调用者，为后续提炼做准备 |
| 8.5 | 以函数调用取代内联代码 | `Replace Inline Code with Function Call` | 函数里手写的几行逻辑已有现成函数能做时，替换成函数调用 |
| 8.6 | 移动语句 | `Slide Statements` | 把相关语句聚拢到一起（如把变量声明挪到使用处附近），方便后续提取 |
| 8.7 | 拆分循环 | `Split Loop` | 一个循环做了两件互不依赖的事时，拆成两个循环，让每个循环职责单一 |
| 8.8 | 以管道取代循环 | `Replace Loop with Pipeline` | 把 `for` 循环改写为 `map` / `filter` / `reduce` 等集合处理管道 |
| 8.9 | 移除死代码 | `Remove Dead Code` | 删掉不再被调用的函数、字段、注释掉的代码；不要留着“以防万一” |

### 第 9 章：重新组织数据

| 编号 | 中文名 | 英文名 | 一句话作用与场景 |
| --- | --- | --- | --- |
| 9.1 | 拆分变量 | `Split Variable`（含旧名 Split Temp） | 一个变量在函数里被重复赋值承担不同用途时，拆成多个只赋一次值的独立变量 |
| 9.2 | 字段改名 | `Rename Field` | 给字段改更贴切的名字（注意序列化 JSON/数据库列名映射兼容） |
| 9.3 | 以查询取代派生变量 | `Replace Derived Variable with Query` | 不保存可由其他数据推导出来的变量，改为实时计算的函数/getter |
| 9.4 | 将引用对象改为值对象 | `Change Reference to Value` | 共享可变引用导致改一处影响多处时，改为独立值副本，实现按值传递与不可变性 |
| 9.5 | 将值对象改为引用对象 | `Change Value to Reference` | 原本各自拷贝的值，改为共享同一个实例引用（如统一 Currency 注册对象），保证同一实体全局唯一身份 |

### 第 10 章：简化条件逻辑

| 编号 | 中文名 | 英文名 | 一句话作用与场景 |
| --- | --- | --- | --- |
| 10.1 | 分解条件表达式 | `Decompose Conditional` | 把复杂 `if (cond)` 拆成 `isXxx()`、`thenBranch()`、`elseBranch()` 语义函数 |
| 10.2 | 合并条件表达式 | `Consolidate Conditional Expression` | 多个分支返回相同结果时，用 `||`/`&&` 合并并提炼成语义化布尔函数 |
| 10.3 | 以卫语句取代嵌套条件表达式 | `Replace Nested Conditional with Guard Clauses` | 用提前 `return`/`throw`/`continue` 处理边缘情况，摊平深层嵌套 |
| 10.4 | 以多态取代条件表达式 | `Replace Conditional with Polymorphism` | 用子类多态、策略对象或映射表多态替代反复出现的同一类型 switch（OCP） |
| 10.5 | 引入特例 | `Introduce Special Case`（旧名 Introduce Null Object） | 把到处判空 `if (obj == null)` 的默认分支封装成特例对象/统一默认返回 |
| 10.6 | 引入断言 | `Introduce Assertion` | 把“变量一定非空/大于 0”的隐含假设写成显式断言或抛错检查 |

### 第 11 章：重构 API

| 编号 | 中文名 | 英文名 | 一句话作用与场景 |
| --- | --- | --- | --- |
| 11.1 | 将查询函数和修改函数分离 | `Separate Query from Modifier`（CQS） | 把“修改状态”和“返回值供读取”混在一起的函数拆成两个独立函数 |
| 11.2 | 函数参数化 | `Parameterize Function`（旧名 Parameterize Method） | 几个函数逻辑几乎一样只是字面量不同，合并为一个函数并提取参数 |
| 11.3 | 移除标记参数 | `Remove Flag Argument`（旧名 Replace Parameter with Explicit Methods） | 删掉布尔/模式开关参数，拆成有明确语义的独立公开函数 |
| 11.4 | 保持对象完整 | `Preserve Whole Object` | 从对象里拆出多个字段作参数时，改为直接传这个对象本身 |
| 11.5 | 以查询取代参数 | `Replace Parameter with Query` | 参数值可在函数内部由已有数据算出（便宜无副作用）时，不必强迫调用方传入 |
| 11.6 | 以参数取代查询 | `Replace Query with Parameter` | 函数内部查全局状态或外部数据时，改为调用方算好后传入（消除隐式依赖，变纯函数） |
| 11.7 | 移除设值函数 | `Remove Setting Method` | 移除对象创建后不该被外部改的字段的 setter，保护不变量 |
| 11.8 | 以工厂函数取代构造函数 | `Replace Constructor with Factory Function` | 用工厂函数取代 `new`：可按条件返回子类/缓存实例，封装灵活创建逻辑 |
| 11.9 | 以命令取代函数 | `Replace Function with Command`（旧名 Replace Method with Method Object） | 函数太大、局部变量太多拆不开时，把函数及局部变量封装成命令对象/闭包上下文，子步骤拆成方法 |
| 11.10 | 以函数取代命令 | `Replace Command with Function` | 命令对象只是包了一层函数调用、没有额外状态时，打回普通函数 |

### 第 12 章：处理继承关系

| 编号 | 中文名 | 英文名 | 一句话作用与场景 |
| --- | --- | --- | --- |
| 12.1 | 函数上移 | `Pull Up Method` | 子类中相同的方法移到父类（先消除方法体细节差异） |
| 12.2 | 字段上移 | `Pull Up Field` | 子类相同含义的字段提升到父类 |
| 12.3 | 构造函数本体上移 | `Pull Up Constructor Body` | 子类构造函数中重复初始化父类字段的逻辑上移到父类 |
| 12.4 | 函数下移 | `Push Down Method` | 父类方法只有部分子类用到，下移到真正需要的子类（修复被拒绝的遗赠） |
| 12.5 | 字段下移 | `Push Down Field` | 父类字段只有部分子类用，下移到对应子类 |
| 12.6 | 以子类取代类型码 | `Replace Type Code with Subclasses`（含旧名 Extract Subclass / Replace Type Code with State/Strategy） | 用 `type` 编码决定不同行为时改为子类/类型对象，用多态替代分支 |
| 12.7 | 移除子类 | `Remove Subclass`（旧名 Replace Subclass with Fields） | 子类之间只剩固定字段值差异、行为已相同，合并回父类用字段值替代 |
| 12.8 | 提炼超类 | `Extract Superclass` | 两个类有相似字段和方法时，提取共同超类/基类容纳共性 |
| 12.9 | 折叠继承体系 | `Collapse Hierarchy` | 父子类几乎没差别时合并，消除多余继承层级 |
| 12.10 | 以委托取代子类 | `Replace Subclass with Delegate` | 子类想借用另一对象实现但受继承/LSP 限制时，改为持有引用并委托（组合） |
| 12.11 | 以委托取代超类 | `Replace Superclass with Delegate`（旧名 Replace Inheritance with Delegation） | 继承父类只为复用代码（非 is-a）时，改为内部持有实例并窄接口委托 |

### 官网目录补充收录的 5 个手法（不在纸质书第 6–12 章编号内，实战中非常常用）

| 中文参考名 | 英文名 | 一句话作用与场景 |
| --- | --- | --- |
| 以符号常量取代魔法字面量 | `Replace Magic Literal`（旧名 Replace Magic Number with Symbolic Constant） | 用有业务含义的具名常量替代代码里散落的特殊数字/字符串 |
| 以 break/return 取代控制标记 | `Replace Control Flag with Break`（旧名 Remove Control Flag） | 循环里的 `let found = false` 标志位改为找到后直接 `break` 或 `return` |
| 以异常取代错误码 | `Replace Error Code with Exception` | 出错返回 `-1`/`null`/特殊码改为抛异常，使正常返回路径不被错误处理打断 |
| 以预检查取代异常 | `Replace Exception with Precheck`（旧名 Replace Exception with Test） | 对可提前判定的正常边界情况，在调用前先用条件检查拦住，不靠 `try-catch` 当分支 |
| 返回修改后的值 | `Return Modified Value` | 函数更新参数数据时，返回更新后的副本/结果供调用方使用，而不是悄悄改入参影响外部 |

---

## 第二部分：高价值手法分步操作与示例

以下示例用 TS/JS 表达，步骤对 Java/Python/Go 等同样适用。

### 1. `Extract Function`（提炼函数）—— 基石手法

**分步步骤**：
1. 选中一段连续代码，确认它的意图能用一个短语命名。
2. 检查这段代码读写了哪些外部变量：
   - 只读的外部变量 → 作为新函数的参数传入（若属于当前类字段则直接用 `this`）。
   - 在块内被赋值且块外还要继续用 → 作为新函数返回值返回（多个变量要传出时先重新组织逻辑或用对象返回）。
3. 在原地调用新函数，替换原代码块。
4. 立即跑测试验证。确认无误后再检查新函数内是否有魔法值或坏命名。

**示例**：
```ts
// Before
function printOwing(invoice: Invoice) {
  console.log('***********************')
  console.log('**** Customer Owes ****')
  console.log('***********************')
  const outstanding = invoice.amount - invoice.creditUsed
  console.log(`name: ${invoice.customerName}`)
  console.log(`amount: ${outstanding}`)
}

// After: 名字取代原来的解释性内容
function printOwing(invoice: Invoice) {
  printBanner()
  const outstanding = calculateOutstanding(invoice)
  printDetails(invoice.customerName, outstanding)
}

function printBanner() {
  console.log('***********************')
  console.log('**** Customer Owes ****')
  console.log('***********************')
}

function calculateOutstanding(invoice: Invoice): number {
  return invoice.amount - invoice.creditUsed
}

function printDetails(customerName: string, outstanding: number) {
  console.log(`name: ${customerName}`)
  console.log(`amount: ${outstanding}`)
}
```
> 日常业务代码里最值得提炼的是 `calculateOutstanding` 这类业务块，而不是机械地把每一行都拆成函数（避免产生只调用一次的跳蚤代码 flea code）。

### 2. `Extract Variable`（提炼变量）—— 给复杂表达式起名字

```ts
// Before：读者得在脑子里算优先级才能明白这个判断在干嘛
if (platform.toUpperCase().indexOf('MAC') > -1 && browser.toUpperCase().indexOf('IE') > -1 && wasInitialized() && resize > 0) {
  // ...
}

// After：条件拆成有名字的布尔值
const isMacOS = platform.toUpperCase().includes('MAC')
const isIEBrowser = browser.toUpperCase().includes('IE')
const shouldApplyStyles = isMacOS && isIEBrowser && wasInitialized() && resize > 0
if (shouldApplyStyles) {
  // ...
}
```

### 3. `Change Function Declaration`（改变函数声明）—— 安全改公开函数签名

直接改一个被 50 个地方调用的函数名/参数顺序，很容易漏改或破坏外部调用者。

**安全迁移步骤（Expand-Contract / 先加后删）**：
1. 新建目标函数（新名字/新签名）。
2. 让旧函数内部直接调用新函数（保留旧签名不动）。
3. 编译通过确认无误后，逐个调用方迁移到新函数，每迁一批跑测试。
4. 确认没有任何调用方引用旧函数（全局搜索确认；公共库确认版本策略允许废弃后），再删除旧函数。

**Remove Flag Argument 示例**：
```ts
// Before：调用处 deliver(order, true) 完全不知所云
function deliver(order: Order, express: boolean) {
  if (express) { /* 空运逻辑 */ } else { /* 普通快递逻辑 */ }
}

// After：拆出语义化入口，内部复用核心实现
function deliverByExpress(order: Order) {
  deliverWithCarrier(order, { method: 'air' })
}
function deliverByStandard(order: Order) {
  deliverWithCarrier(order, { method: 'ground' })
}
function deliverWithCarrier(order: Order, carrier: { method: 'air' | 'ground' }) {
  // 内部统一实现
}
```

### 4. `Replace Nested Conditional with Guard Clauses`（以卫语句取代嵌套条件）

```ts
// Before：多层嵌套，正常路径被挤在最里面
function calculateFee(user: User | null, amount: number): number {
  if (user !== null) {
    if (user.isVip) {
      return amount * 0.8
    } else {
      if (amount > 100) {
        return amount * 0.95
      } else {
        return amount
      }
    }
  } else {
    throw new Error('User required')
  }
}

// After：异常分支用卫语句挡在门外，主干一目了然
function calculateFee(user: User | null, amount: number): number {
  if (!user) throw new Error('User required')
  if (user.isVip) return amount * 0.8
  if (amount > 100) return amount * 0.95
  return amount
}
```
**注意**：如果原嵌套分支出口处做了统一清理（如关闭句柄、释放锁），改提前 `return` 时**必须保留清理逻辑**（用 `try/finally` 或在提取函数外层统一清理），不能因为追求扁平而漏掉副作用回收。

### 5. `Split Phase`（拆分阶段）—— 解开“数据解析”与“业务计算”死结

典型场景：一段函数一边从原始 JSON/表单里扒字段转换数字，一边算税率、折扣，混在一起无法单独测试算法。

1. 识别第一阶段产出的数据与第二阶段消费的数据边界。
2. 提炼一个中间数据结构（plain object 即可）。
3. 第一阶段 `parseInput(raw)` 只产出中间结构；第二阶段 `computePricing(parsed)` 只接收中间结构计算结果。

```ts
// Before
function priceOrder(rawBody: any) {
  const qty = Number(rawBody.qty_str)
  const unit = Number(rawBody.price_cents) / 100
  const subtotal = qty * unit
  return subtotal > 100 ? subtotal * 0.9 : subtotal
}

// After
function priceOrder(rawBody: unknown) {
  const orderData = parseOrderInput(rawBody)
  return calculateOrderPrice(orderData)
}

function parseOrderInput(raw: any): { quantity: number; unitPrice: number } {
  return {
    quantity: Number(raw.qty_str),
    unitPrice: Number(raw.price_cents) / 100,
  }
}

function calculateOrderPrice(input: { quantity: number; unitPrice: number }): number {
  const subtotal = input.quantity * input.unitPrice
  return subtotal > 100 ? subtotal * 0.9 : subtotal
}
```

### 6. `Replace Conditional with Polymorphism`（以多态取代条件表达式）

支持**两种实现形式**：继承多态（书中主体形式）和策略/映射表多态（JS/TS 更轻量、同样满足 OCP）。当且仅当**同类型分支重复出现、或不同分支需要独立演化出复杂行为**时使用。

**分步步骤**：
1. 若条件逻辑嵌在大函数中间，先 `Extract Function` 把整段条件块提炼成独立函数。
2. 若已有多处重复判断，把所有重复判断点替换为调用这个函数（先统一行为）。
3. 建立多态载体（基类+子类，或 `Record<Type, Strategy>` 映射表），把每个分支逻辑搬入对应策略项。
4. 顶层只根据类型选择策略执行。

**TS 策略映射表示例**：
```ts
type Channel = 'wechat' | 'alipay' | 'card'

interface PayStrategy {
  feeRate: number
  pay(amount: number): string
}

const strategies: Record<Channel, PayStrategy> = {
  wechat: { feeRate: 0.006, pay: (amount) => `wechat:${amount}` },
  alipay: { feeRate: 0.0055, pay: (amount) => `alipay:${amount}` },
  card:   { feeRate: 0.012, pay: (amount) => `card:${amount}` },
}

export function processPayment(channel: Channel, amount: number): string {
  return strategies[channel].pay(amount)
}
```
新增 `'unionpay'` 时只需在 `strategies` 中增加一项，`Record<Channel, PayStrategy>` 会在编译期强制保证所有分支都被实现，类型安全且满足 OCP。

### 7. 治理可变数据的组合技

1. `Encapsulate Variable`：把全局或直接裸露的字段读写收口到函数，以后改存储方式只改访问函数。
2. `Split Variable`：把被复用的 `let temp` 拆成各自独立的 `const`，一个变量只表达一个概念。
3. `Replace Derived Variable with Query`：把本可由其他状态实时算出的缓存变量删掉，改为纯函数/getter 实时计算，从源头消灭“状态不同步 bug”。

### 8. 继承改造组合技：`Replace Subclass with Delegate` / `Push Down Method`

当发现继承违反 LSP（如子类重写方法抛错或行为反常）时：
1. 在子类中新增字段持有原父类/目标类实例（`private delegate`）。
2. 在子类中显式实现原接口方法，委托给 `this.delegate`。
3. 把原本依赖继承得来的方法逐个改为显式委托方法，补齐测试确保调用行为一致。
4. 确认子类不再依赖 `extends` 后，去掉 `extends`，改为普通类实现窄接口（组合）。
5. 清理父类上已无子类使用的方法（`Push Down Method` 或删除死代码）。
