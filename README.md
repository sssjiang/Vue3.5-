# Vue 3.4 父子组件通信示例

这是一个完整的Vue 3.4父子组件通信示例项目，展示了现代Vue.js中组件间数据传递和事件通信的最佳实践。

## 功能特性

### 🔄 父子组件通信
- **Props传递**: 父组件向子组件传递数据
- **事件监听**: 子组件向父组件发送事件
- **双向数据流**: 完整的数据流动演示

### 📱 组件结构
- **App.vue**: 主应用组件
- **Parent.vue**: 父组件，管理状态和监听子组件事件
- **Child.vue**: 子组件，接收props和发送事件

### 🎯 通信方式演示

#### 1. Props传递 (父 → 子)
- 字符串消息传递
- 数字计数传递
- 对象用户信息传递

#### 2. 事件发送 (子 → 父)
- 消息发送事件
- 计数递增事件
- 用户信息更新事件

#### 3. 状态管理
- 父组件状态控制
- 子组件本地状态
- 响应式数据绑定

## 技术栈

- **Vue 3.4+**: 使用最新的Vue.js版本
- **Composition API**: 现代化的Vue.js API
- **Script Setup**: 简洁的组件语法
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

### 子组件定义Props
```vue
<script setup>
const props = defineProps({
  message: { type: String, default: '默认消息' },
  count: { type: Number, default: 0 },
  user: { type: Object, default: () => ({ name: '默认用户', age: 18 }) }
})
</script>
```

### 子组件发送事件
```vue
<script setup>
const emit = defineEmits(['message-sent', 'count-incremented', 'user-updated'])

const sendMessage = () => {
  emit('message-sent', 'Hello from child!')
}
</script>
```

### 父组件监听事件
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

## 学习要点

1. **defineProps**: 定义组件接收的props
2. **defineEmits**: 定义组件发送的事件
3. **v-model**: 双向数据绑定
4. **事件处理**: 监听和处理子组件事件
5. **响应式数据**: ref和reactive的使用
6. **组件导入**: 模块化组件管理

## 项目结构

```
src/
├── components/
│   ├── Parent.vue      # 父组件
│   └── Child.vue       # 子组件
├── App.vue             # 主应用组件
└── main.js             # 应用入口
```

## 浏览器支持

- Chrome 87+
- Firefox 78+
- Safari 14+
- Edge 88+

## 许可证

MIT License
