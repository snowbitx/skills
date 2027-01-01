---
name: vue3-best-practices
description: 编写、审查、修复或重构 Vue 3 + TypeScript 代码时使用，涵盖 Composition API、script setup、响应式状态、props/emits/slots 类型声明、composables 设计与性能优化。纯 JavaScript 项目或 React/Vue 2 项目不适用。
---

# Vue 3 Best Practices

编写 Vue 3 代码时默认使用 `<script setup lang="ts">` 与 Composition API，遵循目标仓库既有的目录、命名与 UI 组件库约定。

## 工作流程

1. 先查看项目约定：检查 `package.json` 中的 Vue 版本（是否 ≥ 3.3/3.4）、UI 库（如 Element Plus、Ant Design Vue）以及同目录已有组件写法。
2. 按下方核心准则实现或审查代码；涉及复杂类型、泛型组件、Slots 类型推断或性能问题细节时，阅读 [references/vue-patterns.md](references/vue-patterns.md)。
3. 完成后按项目配置运行类型检查（如 `vue-tsc --noEmit`）与测试。

## 核心准则

### 组件与 Script Setup

- 单文件组件顺序遵循项目风格；无特殊约定时使用 `<script setup lang="ts">` → `<template>` → `<style scoped>`。
- 组件名使用多词 PascalCase，避免与原生 HTML 标签冲突。
- 优先组合式函数（composables）抽取可复用逻辑，而不是滥用 mixin 或全局状态。

### Props、Emits 与 Slots

- 使用基于类型的声明：`defineProps<{ ... }>()`、`defineEmits<{ ... }>()`、`withDefaults()`（Vue 3.5+ 优先使用响应式解构默认值）。
- 不在子组件中直接修改 props；需要双向绑定表单值时使用 `defineModel<T>()`。
- 事件命名使用 kebab-case（模板中）或语义化动词短语，类型声明用 `defineEmits<{ change: [value: string] }>()` 元组语法。

### 响应式与副作用

- 基本类型用 `ref`，复杂表单对象或需要整组替换的结构按场景选择 `ref` 或 `reactive`；不要解构 `reactive` 导致丢失响应式。
- DOM 操作或第三方库集成使用 `shallowRef` / `shallowReactive` 避免深层代理开销。
- 副作用清理（定时器、事件监听、请求取消）放在 `onScopeDispose` / `onUnmounted` 中。
- 派生状态优先用 `computed`，不要用 `watch` + 额外 `ref` 同步。`watch` 默认使用非深度监听，只有确有必要才开 `deep: true`。

### 性能与可维护性

- `v-for` 必须绑定稳定且唯一的 `:key`，禁止用数组下标作为可增删列表的 key。
- 避免在同一元素上同时使用 `v-if` 和 `v-for`；用计算属性先过滤列表。
- 大列表或长列表项考虑虚拟滚动或 `v-memo`；重型子树避免不必要的重新渲染。
- 保持模板简洁：复杂条件与格式化逻辑移到 `computed` 或纯函数，不在模板里写复杂表达式。
