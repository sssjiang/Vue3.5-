<template>
  <div class="child-component">
    <h3>子组件</h3>
    
    <!-- 接收父组件传递的props -->
    <div class="props-section">
      <h4>从父组件接收的数据：</h4>
      <p><strong>消息：</strong>{{ message }}</p>
      <p><strong>计数：</strong>{{ count }}</p>
      <p><strong>用户信息：</strong>{{ user.name }} - {{ user.age }}岁</p>
    </div>

    <!-- 向父组件发送事件 -->
    <div class="events-section">
      <h4>向父组件发送事件：</h4>
      <button @click="sendMessage" class="btn">发送消息</button>
      <button @click="incrementCount" class="btn">增加计数</button>
      <button @click="updateUser" class="btn">更新用户信息</button>
    </div>

    <!-- 本地状态 -->
    <div class="local-state">
      <h4>本地状态：</h4>
      <input v-model="localMessage" placeholder="输入本地消息" class="input" />
      <p>本地消息: {{ localMessage }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

// 定义props - 从父组件接收数据
const props = defineProps({
  message: {
    type: String,
    default: '默认消息'
  },
  count: {
    type: Number,
    default: 0
  },
  user: {
    type: Object,
    default: () => ({ name: '默认用户', age: 18 })
  }
})

// 定义emits - 向父组件发送事件
const emit = defineEmits(['message-sent', 'count-incremented', 'user-updated'])

// 本地状态
const localMessage = ref('')

// 事件处理函数
const sendMessage = () => {
  emit('message-sent', `子组件发送的消息: ${localMessage.value || 'Hello from child!'}`)
}

const incrementCount = () => {
  emit('count-incremented', props.count + 1)
}

const updateUser = () => {
  const newUser = {
    name: `用户${Date.now()}`,
    age: Math.floor(Math.random() * 50) + 18
  }
  emit('user-updated', newUser)
}
</script>

<style scoped>
.child-component {
  border: 2px solid #42b883;
  border-radius: 8px;
  padding: 20px;
  margin: 20px 0;
  background-color: #f8f9fa;
}

.props-section, .events-section, .local-state {
  margin: 15px 0;
  padding: 15px;
  border: 1px solid #ddd;
  border-radius: 5px;
  background-color: white;
}

h3 {
  color: #42b883;
  margin-top: 0;
}

h4 {
  color: #666;
  margin-bottom: 10px;
}

.btn {
  background-color: #42b883;
  color: white;
  border: none;
  padding: 8px 16px;
  margin: 5px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.btn:hover {
  background-color: #369870;
}

.input {
  width: 100%;
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  margin: 5px 0;
  box-sizing: border-box;
}

p {
  margin: 5px 0;
}
</style>
