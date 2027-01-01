# Vue 3 Patterns Reference

## 类型安全的 Props 默认值（Vue 3.5+）

Vue 3.5 及以上支持解构响应式与默认值，无需 `withDefaults`：

```vue
<script setup lang="ts">
const { title, pageSize = 20 } = defineProps<{
  title: string
  pageSize?: number
}>()
</script>
```

Vue 3.4 及更早版本使用 `withDefaults`：

```ts
const props = withDefaults(defineProps<{
  title: string
  pageSize?: number
}>(), {
  pageSize: 20,
})
```

## 双向绑定 `defineModel`

```vue
<script setup lang="ts">
const modelValue = defineModel<string>({ required: true })
</script>

<template>
  <input :value="modelValue" @input="modelValue = ($event.target as HTMLInputElement).value">
</template>
```

## Composable 约定

- 命名以 `use` 开头，如 `usePagination`。
- 输入支持 `MaybeRefOrGetter<T>`，内部用 `toValue(source)` 统一读取，方便调用方传 ref、普通值或 getter。
- 返回值中的状态使用 `ref` / `computed` 而不是直接返回普通对象，方便解构且保持响应式。
- 需要接收外部生命周期副作用时（如事件监听、轮询），在 composable 内调用 `onScopeDispose` 清理，兼容组件外 `effectScope` 调用。

## 泛型组件

Vue 3.3+ 支持 `<script setup generic="T">`：

```vue
<script setup lang="ts" generic="T extends { id: string | number }">
defineProps<{
  items: T[]
}>()

defineSlots<{
  default: (props: { item: T, index: number }) => any
}>()
</script>
```

## 常见坑

- 从 Pinia store 直接解构 state/getters 会丢失响应式，使用 `storeToRefs`；actions 可以直接解构。
- `watch(() => props.xxx, ...)` 需要传 getter 函数；监听 `reactive` 对象属性时避免误传整个非 getter 对象。
- 动态路由/异步组件加载后的状态不要在全局单例 composable 里残留，组件级 composable 每次调用应返回独立状态（除非显式设计为共享单例）。
