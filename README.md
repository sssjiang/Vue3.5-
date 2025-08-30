# Vue 3.4 父子组件通信示例

这是一个完整的Vue 3.4父子组件通信示例项目，展示了现代Vue.js中组件间数据传递和事件通信的最佳实践，包括最新的`defineModel()`宏。

## 功能特性

### 🔄 父子组件通信
- **Props传递**: 父组件向子组件传递数据
- **事件监听**: 子组件向父组件发送事件
- **双向数据流**: 完整的数据流动演示

### 📱 组件结构
- **App.vue**: 主应用组件
- **Parent.vue**: 父组件，管理状态和监听子组件事件
- **Child.vue**: 子组件，接收props和发送事件
- **VModelParent.vue**: v-model父组件示例
- **VModelChildNew.vue**: 使用defineModel()宏的子组件

### 🎯 通信方式演示

#### 1. Props传递 (父 → 子)
- 字符串消息传递
- 数字计数传递
- 对象用户信息传递

#### 2. 事件发送 (子 → 父)
- 消息发送事件
- 计数递增事件
- 用户信息更新事件

#### 3. v-model双向绑定
- **传统方式**: props + emit (Vue 3.3及以下)
- **新方式**: defineModel()宏 (Vue 3.4+)

#### 4. 状态管理
- 父组件状态控制
- 子组件本地状态
- 响应式数据绑定

## 技术栈

- **Vue 3.4+**: 使用最新的Vue.js版本
- **Composition API**: 现代化的Vue.js API
- **Script Setup**: 简洁的组件语法
- **defineModel()**: Vue 3.4+ 新特性
- **Vite**: 快速的构建工具

## 快速开始

### 安装依赖
```bash
npm install
```

### 启动开发服务器
```bash
npm run dev
```

### 构建生产版本
```bash
npm run build
```

## 代码示例

### 子组件定义Props (传统方式)
```vue
<script setup>
const props = defineProps({
  message: { type: String, default: '默认消息' },
  count: { type: Number, default: 0 },
  user: { type: Object, default: () => ({ name: '默认用户', age: 18 }) }
})
</script>
```

### 子组件发送事件 (传统方式)
```vue
<script setup>
const emit = defineEmits(['message-sent', 'count-incremented', 'user-updated'])

const sendMessage = () => {
  emit('message-sent', 'Hello from child!')
}
</script>
```

### 父组件监听事件 (传统方式)
```vue
<template>
  <Child 
    :message="parentMessage"
    :count="parentCount"
    :user="parentUser"
    @message-sent="handleMessageSent"
    @count-incremented="handleCountIncremented"
    @user-updated="handleUserUpdated"
  />
</template>
```

### v-model双向绑定 (Vue 3.4+ 新方式)
```vue
<!-- 父组件 -->
<template>
  <VModelChildNew v-model="parentValue" />
</template>

<!-- 子组件 -->
<script setup>
const modelValue = defineModel()
// 直接使用 modelValue.value 即可！
</script>
```

### v-model双向绑定 (传统方式)
```vue
<!-- 父组件 -->
<template>
  <VModelChild v-model="parentValue" />
</template>

<!-- 子组件 -->
<script setup>
const props = defineProps({
  modelValue: { type: String, default: '' }
})
const emit = defineEmits(['update:modelValue'])

const updateValue = (event) => {
  emit('update:modelValue', event.target.value)
}
</script>
```

## 学习要点

1. **defineProps**: 定义组件接收的props
2. **defineEmits**: 定义组件发送的事件
3. **defineModel**: Vue 3.4+ 新的v-model实现方式
4. **v-model**: 双向数据绑定
5. **事件处理**: 监听和处理子组件事件
6. **响应式数据**: ref和reactive的使用
7. **组件导入**: 模块化组件管理

## 新旧方式对比

### 🔴 传统方式 (Vue 3.3及以下)
```vue
<script setup>
const props = defineProps({
  modelValue: { type: String, default: '' }
})
const emit = defineEmits(['update:modelValue'])

const updateValue = (event) => {
  emit('update:modelValue', event.target.value)
}
</script>
```

### 🟢 新方式 (Vue 3.4+)
```vue
<script setup>
const modelValue = defineModel()
// 一行代码搞定！
</script>
```

### ✨ 新方式优势
- **代码更简洁**: 减少70%的样板代码
- **自动双向绑定**: 无需手动emit事件
- **类型安全**: 自动推断类型
- **性能优化**: 编译时优化

## 项目结构

```
src/
├── components/
│   ├── Parent.vue              # 父组件 (传统通信)
│   ├── Child.vue               # 子组件 (传统通信)
│   ├── VModelParent.vue        # v-model父组件
│   └── VModelChildNew.vue      # 使用defineModel的子组件
├── App.vue                     # 主应用组件
└── main.js                     # 应用入口
```

## 浏览器支持

- Chrome 87+
- Firefox 78+
- Safari 14+
- Edge 88+

## 版本要求

- **Node.js**: ^20.19.0 || >=22.12.0
- **Vue**: ^3.5.18
- **Vite**: ^7.0.6

## 许可证

MIT License
