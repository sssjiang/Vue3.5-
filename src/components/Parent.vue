<template>
  <div class="parent-component">
    <h2>父组件</h2>
    
    <!-- 父组件状态控制 -->
    <div class="parent-controls">
      <h3>父组件状态控制：</h3>
      
      <div class="control-group">
        <label>消息：</label>
        <input v-model="parentMessage" placeholder="输入要传递给子组件的消息" class="input" />
      </div>
      
      <div class="control-group">
        <label>计数：</label>
        <button @click="decrementCount" class="btn">-</button>
        <span class="count-display">{{ parentCount }}</span>
        <button @click="incrementCount" class="btn">+</button>
      </div>
      
      <div class="control-group">
        <label>用户姓名：</label>
        <input v-model="parentUser.name" placeholder="用户姓名" class="input" />
      </div>
      
      <div class="control-group">
        <label>用户年龄：</label>
        <input v-model.number="parentUser.age" type="number" placeholder="用户年龄" class="input" />
      </div>
    </div>

    <!-- 子组件 -->
    <Child 
      :message="parentMessage"
      :count="parentCount"
      :user="parentUser"
      @message-sent="handleMessageSent"
      @count-incremented="handleCountIncremented"
      @user-updated="handleUserUpdated"
    />

    <!-- 事件日志 -->
    <div class="event-log">
      <h3>事件日志：</h3>
      <div class="log-entries">
        <div v-for="(log, index) in eventLogs" :key="index" class="log-entry">
          <span class="timestamp">{{ log.timestamp }}</span>
          <span class="event-type">{{ log.type }}</span>
          <span class="event-data">{{ log.data }}</span>
        </div>
      </div>
      <button @click="clearLogs" class="btn clear-btn">清空日志</button>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import Child from './Child.vue'

// 父组件状态
const parentMessage = ref('来自父组件的问候！')
const parentCount = ref(0)
const parentUser = reactive({
  name: '张三',
  age: 25
})

// 事件日志
const eventLogs = ref([])

// 父组件方法
const incrementCount = () => {
  parentCount.value++
}

const decrementCount = () => {
  parentCount.value--
}

// 处理子组件事件
const handleMessageSent = (message) => {
  addLog('消息事件', message)
}

const handleCountIncremented = (newCount) => {
  parentCount.value = newCount
  addLog('计数事件', `计数更新为: ${newCount}`)
}

const handleUserUpdated = (newUser) => {
  Object.assign(parentUser, newUser)
  addLog('用户更新事件', `用户更新为: ${newUser.name}, ${newUser.age}岁`)
}

// 添加日志
const addLog = (type, data) => {
  const timestamp = new Date().toLocaleTimeString()
  eventLogs.value.unshift({
    timestamp,
    type,
    data
  })
  
  // 限制日志数量
  if (eventLogs.value.length > 10) {
    eventLogs.value = eventLogs.value.slice(0, 10)
  }
}

// 清空日志
const clearLogs = () => {
  eventLogs.value = []
}
</script>

<style scoped>
.parent-component {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
}

h2 {
  color: #2c3e50;
  text-align: center;
  margin-bottom: 30px;
}

h3 {
  color: #34495e;
  margin-bottom: 15px;
}

.parent-controls {
  background-color: #ecf0f1;
  padding: 20px;
  border-radius: 8px;
  margin-bottom: 20px;
}

.control-group {
  margin: 15px 0;
  display: flex;
  align-items: center;
  gap: 10px;
}

.control-group label {
  min-width: 80px;
  font-weight: bold;
  color: #2c3e50;
}

.input {
  flex: 1;
  padding: 8px;
  border: 1px solid #bdc3c7;
  border-radius: 4px;
  font-size: 14px;
}

.btn {
  background-color: #3498db;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
}

.btn:hover {
  background-color: #2980b9;
}

.count-display {
  font-size: 18px;
  font-weight: bold;
  color: #2c3e50;
  margin: 0 15px;
  min-width: 30px;
  text-align: center;
}

.event-log {
  background-color: #f8f9fa;
  padding: 20px;
  border-radius: 8px;
  margin-top: 20px;
}

.log-entries {
  max-height: 200px;
  overflow-y: auto;
  margin-bottom: 15px;
}

.log-entry {
  display: flex;
  gap: 15px;
  padding: 8px;
  border-bottom: 1px solid #dee2e6;
  font-size: 14px;
}

.timestamp {
  color: #6c757d;
  font-size: 12px;
  min-width: 80px;
}

.event-type {
  color: #007bff;
  font-weight: bold;
  min-width: 80px;
}

.event-data {
  color: #495057;
  flex: 1;
}

.clear-btn {
  background-color: #dc3545;
}

.clear-btn:hover {
  background-color: #c82333;
}
</style>
