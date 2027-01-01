# 通用 JS/TS 代码表达规范（Clean Code Standards）

本文件是融合 Clean Code 与《重构（第 2 版）》的**通用 JS/TS 代码表达规范**（命名、函数、条件、注释、错误处理、不可变）。核心目标：**代码首先写给下一个读它的人看，其次才是给编译器执行。**

> 涉及 Vue 组件、React 组件、Hooks/Composables、Props/Emits、watch/useEffect、Pinia/Zustand 状态管理、API 请求与前端类型设计时，请优先阅读同目录的 [frontend-standards.md](frontend-standards.md)。

项目已有 ESLint / Prettier / Biome 等工具规则负责格式与语法约束，优先级高于本文件。本文件聚焦**工具无法自动判断的表达、结构与设计问题**。

## 目录

1. 命名规范
2. 函数与抽象层级（SLAP）
3. 参数与返回值
4. 条件、复杂度与控制流
5. DRY 与重复的正确理解
6. 注释与自解释代码
7. 错误处理与边界契约
8. 数据与状态管理
9. 一致性与代码秩序

---

## 1. 命名规范

- **名副其实，揭示意图**：名字要回答“是什么、为什么存在、怎么用”。不用拼音、无意义缩写或 `a`、`temp`、`data`、`info`、`item`、`obj` 这类泛化词（极短作用域的惯用变量如循环下标 `i`、坐标 `x/y` 除外）。
  - 差：`const d = getTime() - u.t` / `process(data)` / `getData()`
  - 好：`const elapsedSeconds = now() - user.createdAt` / `reconcileInventory(records)` / `fetchActiveSubscriptions()`
- **函数用动词，值与类用名词**：行为用动词短语（`buildOrderPayload`、`validateCoupon`）；对象、结果用名词短语（`OrderPayload`、`ValidationResult`）。避免所有函数都叫 `handleXxx`——`handle` 本身没有传达动作，尽量换成具体动作（`submit`、`retry`、`normalize`）。
- **布尔命名**用 `is` / `has` / `can` / `should` 前缀，避免双重否定：用 `isEnabled` 而不是 `isNotDisabled`。
- **名字诚实反映契约**：返回列表用复数名词；含异步 IO 的函数名避免让人误以为同步纯计算（必要时保留 `fetch`/`load` 等惯例）；查询函数不要藏着修改副作用（见 `Separate Query from Modifier`）。`find` 通常暗示“可能找不到（返回 `undefined`/`null`）”，`get` 通常暗示“应该能拿到，拿不到按约定报错”——与项目既有惯例对齐。
- **一词一义**：同一个业务概念在代码库里固定用一个词，不要一会儿 `User` 一会儿 `Account` 指同一个东西；反过来，**避免同义词混用造成一词多义**。
- **慎用垃圾桶后缀**：`Manager`、`Helper`、`Util`、`Processor`、`Handler` 泛滥是职责不清的信号（比如 `OrderManager` 里塞了下单、库存、发票、短信 50 个方法）。能起出具体领域名（`OrderPricer`、`CouponValidator`、`StockReserver`）就不要用 `Manager`。
- **作用域与命名长度成正比**：5 行函数内局部变量可以简短；跨模块导出的公开 API、全局常量必须完整自解释。

## 2. 函数与抽象层级（SLAP）

- **单一抽象层级（Single Level of Abstraction Principle）**：读一个函数时，内部每一步的抽象高度应该一致。
  - 坏味道典型：函数开头在编排业务流程（“校验参数 → 计算价格 → 创建订单 → 发送通知”），中间突然插进 20 行字符串拼接 SQL、正则替换或位运算解析。高层的“做什么”和低层的“怎么手写位运算”混在一起，读者必须上下换脑子。
  - 解法：`Extract Function` 把低层细节下沉，让顶层函数读起来像一份高层提纲。
- **短小但有独立意义**：
  - Fowler 标准：“函数应该短到你第一次读完就知道它干什么；只要一段代码需要注释解释才能看懂，就把它提炼成一个函数。”
  - **反例警示**：不要机械追求“每函数不超过 10 行”而拆出 30 个只有一行转发、只被调用一次的小函数（`flea code`）。判断标准是：提炼出来的部分是否有一个**比里面那行代码更抽象、更清晰的独立名字**，以及是否减少了阅读者的认知负担。
- **内聚与副作用边界**：一个函数要么返回计算结果（查询），要么执行一次明确的外部修改（命令），尽量避免混合（见 `Separate Query from Modifier` 与 CQS 命令查询分离）。

## 3. 参数与返回值

- **参数越少越好**：1 个最理想，2 个正常，3 个要警惕，4 个以上通常意味着缺了一个领域对象（`Introduce Parameter Object`）或把整对象拆散了传（`Preserve Whole Object`）。
- **多个同类型相邻参数是定时炸弹**：如 `createRange(start: number, end: number)` 还勉强能靠位置猜，`transfer(from: string, to: string, currency: string, amount: number)` 一旦把 `from` 和 `to` 顺序写反，TypeScript 编译器都不会报错（因为都是 `string`）。用对象参数 `{ fromAccount, toAccount, amount }` 或品牌类型消除顺序歧义。
- **拒绝布尔标记参数（Flag Argument）**：`render(chart, true)` 调用处根本看不出 `true` 干嘛。用 `Remove Flag Argument` 拆成 `renderPreview(chart)` / `renderFinal(chart)`，或传有意义的模式枚举。
- **不修改入参**：函数不要悄悄修改传进来的对象属性或 `push` 调用方的数组（除非函数名明确声明，如 `sortInPlace`，而更好的做法是默认返回新数组）。
- **返回新值而非原地修改**：当函数接收一个数据并产出变换结果时，直接返回新对象/新值（`Return Modified Value` 思路），调用方写 `const next = applyDiscount(cart)` 比 `applyDiscount(cart); // cart 已被改了` 好推理得多。
- **返回值类型保持一致**：不要一个函数有时返回对象、有时返回 `false`、有时抛异常三种混用（如 `T | false | null`），让调用方被迫写复杂防御判断。

## 4. 条件、复杂度与控制流

- **卫语句优先（Guard Clauses）**：把“不满足条件就退出”的边界情况放在函数开头用 `return` / `throw` 处理掉，主流程保持平坦、左对齐。对应 `Replace Nested Conditional with Guard Clauses`。
- **把复杂判断提炼成有名字的函数或常量**：`if (!order.isExpired() && order.user.hasActiveSubscription() && order.items.every(...))` 提炼为 `isEligibleForRenewal(order)`（`Decompose Conditional` + `Extract Function`），`if` 条件读起来就是业务语言。
- **少写多层嵌套三元表达式**：一行内简单二选一可以用 `a ? b : c`；超过一层嵌套就改成 `if` 或查表映射，可读性立刻提升。
- **消灭魔法值**：`86400`、`0.85`、`'SUCCESS'`、`7` 这类有业务含义的字面量提取为具名常量或联合类型/枚举，并集中在配置或领域模块维护。注意：`0`、`1`、`100` 在纯数学计算或无特殊业务含义处不必强行常量化。
- **识别认知复杂度来源**：嵌套深度、跨层 `break`/`continue`、在循环过程中途修改循环条件、隐藏共享状态，比单纯的 `if` 个数更伤可读性。把不同维度的判断拆开（先归一化状态，再决策），而不是写一个 `a && (b || c) && !(d && e)` 的超长复合条件。

## 5. DRY 与重复的正确理解

- **DRY 的本质是“单一事实来源（Single Source of Truth）”**：同一业务规则（例如“会员打几折”）只能有一份权威实现，改规则时只改一处。
- **DRY ≠ 消灭所有代码相似性**：
  - 两段代码今天长得像，但它们属于**两个独立变化轴**（例如“给用户发短信模板”和“给商户发短信模板”，今天文案恰好一样，明天产品就要分别改它们），强行合并成带参数的版本，未来只会长出越来越多的 `if (isMerchant)` 分支。
  - 这叫**错误抽象（Wrong Abstraction）**，修复成本远高于保留一点点重复。
- **Rule of Three（事不过三）**：第一次看到相似代码记下来，第二次观察它们的变化原因是否一致，第三次真正收敛抽象。已在同一模块/同一对象内、共享同一变化源的重复（`Duplicated Code`）则尽早提取。

## 6. 注释与自解释代码

- **用代码表达 What，用注释解释 Why 和 Contract**：
  - 差注释（噪音）：
    ```ts
    // 遍历用户列表
    for (const u of users) {
    ```
  - 好重构：提取函数 `listActiveUsers(users)`，删掉废话注释。
  - 好注释（不可替代）：
    ```ts
    // 微信商户平台要求回调必须在 5s 内响应，因此验签后先入队异步发货，失败由定时任务重试
    ```
- **优先用类型与断言代替口头约定**：
  - 注释写“注意：传入的 price 不能为负” → 改成联合类型、具名值对象，或写 `if (price < 0) throw new RangeError(...)`（`Introduce Assertion`）。
- **死代码注释一律删除**：注释掉的函数、旧版实现交给 Git 历史保管，留在代码里只会误导后来人以为“这段还有用不能删”。

## 7. 错误处理与边界契约

- **不要让 null / undefined 在内部无限传播**：
  - 在系统边界（API 入口、外部响应解析处）尽早做校验与解析（Parse, don't validate），把外部“什么都能是”的脏数据转换成内部可信的类型与结构。
  - 内部模块之间优先使用非空契约；确有可能缺失时，在离缺失最近的地方显式处理。
- **使用与项目一致的异常/错误机制，不要混用两套**：
  - 项目习惯抛异常（exceptions）就用自定义错误类/标准错误抛出，不要有的地方抛异常、有的地方返回 `null`、有的地方返回 `{ code: -1, msg: ... }`。
  - 如果项目本身采用 Result 模式（`Result<T, E>` / `[data, error]`），遵循项目惯例即可。
- **不要吞异常**：`try { ... } catch (e) {}` 或 `catch (e) { console.log(e) }` 后继续装作正常执行，是最危险的错误处理（bug 被掩盖，后续出现莫名其妙的次生错误）。要么处理恢复，要么附带上下文重新抛出。
- **不要过度捕获再原样抛出**：只为了 `console.log` 打印一下然后又 `throw e` 的 catch 块价值不大（除非需要补充关键上下文或清理资源）。
- **失败要尽早、信息要明确**：错误消息说明“什么操作、因为什么失败、关键上下文 ID 是什么”（注意不要打印密码、token 等敏感信息）。

## 8. 数据与状态管理

- **派生状态用计算，不要存储后手动同步**：
  - `fullName = firstName + lastName`、`total = items.reduce(...)` 这类能从源头推导的值，写成 getter / computed / 纯函数（`Replace Derived Variable with Query`）。存两份数据就得维护同步逻辑，漏同步一次就是线上 bug。只有实测存在性能瓶颈时才引入缓存，并做好失效机制。
- **一个变量只表达一个意思**：
  - 禁止在函数里用同一个 `let result` 先装原始响应、又装过滤后的列表、再装最终格式化字符串。用 `Split Variable`（拆分变量）拆成 `rawResponse`、`matchedItems`、`formattedResult`，并全部用 `const`。
- **封装集合（Encapsulate Collection）**：
  - 类的内部数组/Map 不要直接通过 `getItems()` 把内部引用原样交出去让外面随便 `push` / `splice`。返回只读视图（`readonly T[]` 类型约束）或通过领域方法（`addItem`、`removeItem`）受控修改。
- **不可变优先（Immutability by Default）**：
  - 能用 `const` 就不用 `let`；更新对象/数组优先展开拷贝或不可变方法（如 `map`、`filter`），尤其是跨组件/跨模块共享的状态（React/Vue state、Redux 等）。
  - 区分**值对象**（`Money(100, 'CNY')` 等于另一个 `Money(100, 'CNY')`，按值比较，不可变）与**实体/引用对象**（订单 `Order#123` 代表同一条持续演化的业务记录，按标识比较，`Change Value to Reference` / `Change Reference to Value`）。

## 9. 一致性与代码秩序

- **遵循本地惯例**：修改一个文件前，先看这个文件和相邻文件的写法（导出方式、命名习惯、错误风格、目录组织），不要把自己的个人偏好强加到一个风格统一的代码库。
- **垂直邻近原则**：
  - 变量在离使用它最近的地方声明（不要函数第一行堆 20 个变量声明）。
  - 相关的辅助函数放在调用它的函数旁边（下方）。
  - 相关的代码放在一起，不相关的用空行隔开段落。
- **格式化交给自动化工具**：每次提交前跑项目的 lint / format 脚本，不要手工调整缩进和换行，也不要在无自动格式化的仓库里制造大片与任务无关的纯格式 diff。
