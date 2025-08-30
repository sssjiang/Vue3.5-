<template>
  <div class="vmodel-parent">
    <h3>父组件</h3>
    
    <div class="parent-controls">
      <label>父组件值: {{ parentValue }}</label>
      <input v-model="parentValue" placeholder="修改父组件值" class="input" />
    </div>
    
    <!-- 使用v-model绑定子组件 -->
    <VModelChildNew v-model="parentValue" />
    
    <div class="info">
      <p>当前值: <strong>{{ parentValue }}</strong></p>
      <p class="note">使用 Vue 3.4+ defineModel() 宏实现双向绑定</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import VModelChildNew from './VModelChildNew.vue'

// 父组件的状态
const parentValue = ref('Hello from Parent')
</script>

<style scoped>
.vmodel-parent {
  border: 2px solid #3498db;
  border-radius: 8px;
  padding: 20px;
  margin: 20px 0;
  background-color: #ebf3fd;
}

h3 {
  color: #3498db;
  margin-top: 0;
  text-align: center;
}

.parent-controls {
  margin: 15px 0;
  display: flex;
  align-items: center;
  gap: 10px;
}

.parent-controls label {
  min-width: 100px;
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

.info {
  margin-top: 15px;
  padding: 10px;
  background-color: white;
  border-radius: 4px;
  text-align: center;
}

.info p {
  margin: 5px 0;
  font-size: 16px;
}

.note {
  font-size: 12px;
  color: #7f8c8d;
  font-style: italic;
}
</style>
