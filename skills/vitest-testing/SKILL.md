---
name: vitest-testing
description: 使用 Vitest 为 TypeScript/JavaScript、Vue 3 组件或工具函数编写、修复、审查和运行单元测试时使用，涵盖用例设计、mock 策略、组件挂载断言与覆盖率补齐。
---

# Vitest Testing

为目标仓库编写可维护、可重复执行的 Vitest 测试。先检查测试基础设施，再补测试，最后实际运行验证。

## 工作流程

1. 阅读 `package.json`、`vitest.config.*`（或 `vite.config.*` 中的 `test` 字段）以及现有测试文件，确认：
   - 测试环境（`node` 还是 `happy-dom` / `jsdom`）
   - 是否安装了 `@vue/test-utils`（测 Vue 组件时）、测试脚本命令与覆盖率配置
2. 明确要验证的行为与边界：正常路径、边界值、错误分支、异步状态。
3. 编写测试并运行对应测试文件，失败时先区分“实现缺陷”还是“测试预期错误”，不要为了让测试通过而篡改合理预期。

## 编写准则

- 测试行为而非内部实现细节；从公开输入、返回值、DOM 输出或对外副作用断言。
- 一个用例聚焦一个行为点，用描述清晰的 `it('...')` 说明场景与预期，例如 `it('returns empty list when keyword has no match', ...)`。
- 使用 `describe` 按模块或方法分组；共享前置数据用 `beforeEach` 创建全新实例，避免用例间状态污染。
- 边界与异常用例优先覆盖：空值、0、超长输入、并发/重复调用、Promise reject、网络超时。

## Mock 策略

- 优先使用 `vi.fn()`、`vi.spyOn()` 做局部 mock；模块级替换用 `vi.mock()`，注意其提升（hoisting）特性。
- 全局副作用（定时器、时间、随机数）用 `vi.useFakeTimers()` 与 `vi.setSystemTime()`，并在用例后 `vi.useRealTimers()` 还原。
- 每个用例后通过 `afterEach(() => vi.restoreAllMocks())` 清理 spy，避免 mock 泄漏。
- 外部网络请求优先在 API/service 边界 mock，而不是直接 mock 全局 `fetch`（除非项目已有此惯例）。

## Vue 组件测试（使用 `@vue/test-utils`）

- 使用 `mount`（需要子组件渲染）或 `shallowMount`（隔离重型子组件），通过 props 传入数据、触发 `trigger('click')` / `setValue` 驱动交互。
- 异步更新后使用 `await wrapper.vm.$nextTick()` 或 `flushPromises()`。
- 断言 DOM 文本、元素存在性、emit 事件（`wrapper.emitted()`），不要直接断言组件内部私有变量。
- 传入了 `Teleport`、`Transition` 或 UI 库弹窗时，检查是否需要全局 `stubs` 配置或挂载到文档 body 并清理。
