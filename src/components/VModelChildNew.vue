<template>
  <div class="vmodel-child-new">
    <h4>子组件 (使用 defineModel)</h4>
    
    <div class="child-content">
      <div class="value-display">
        <strong>接收到的值:</strong> {{ modelValue }}
      </div>
      
      <div class="input-section">
        <label>修改值:</label>
        <input 
          v-model="modelValue"
          placeholder="输入新值"
          class="input"
        />
      </div>
      
      <div class="button-section">
        <button @click="setRandomValue" class="btn">随机值</button>
        <button @click="resetValue" class="btn">重置</button>
        <button @click="clearValue" class="btn">清空</button>
        <button @click="reverseValue" class="btn">反转</button>
      </div>
      
      <div class="info-box">
        <p><strong>Vue 3.4+ 新特性:</strong></p>
        <ul>
          <li>使用 defineModel() 宏</li>
          <li>自动双向绑定</li>
          <li>无需手动 emit 事件</li>
          <li>代码更简洁</li>
        </ul>
      </div>
    </div>
  </div>
</template>

<script setup>
// Vue 3.4+ 推荐的实现方式
const modelValue = defineModel()

// 设置随机值
const setRandomValue = () => {
  const randomValues = ['随机值1', '随机值2', '随机值3', '随机值4', '随机值5']
  const randomIndex = Math.floor(Math.random() * randomValues.length)
  modelValue.value = randomValues[randomIndex]
}

// 重置值
const resetValue = () => {
  modelValue.value = 'Hello from Parent'
}

// 清空值
const clearValue = () => {
  modelValue.value = ''
}

// 反转值
const reverseValue = () => {
  if (modelValue.value) {
    modelValue.value = modelValue.value.split('').reverse().join('')
  }
}
</script>

<style scoped>
.vmodel-child-new {
  border: 2px solid #27ae60;
  border-radius: 6px;
  padding: 15px;
  margin: 15px 0;
  background-color: #e8f5e8;
}

h4 {
  color: #27ae60;
  margin: 0 0 15px 0;
  text-align: center;
}

.child-content {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.value-display {
  padding: 10px;
  background-color: white;
  border: 1px solid #bdc3c7;
  border-radius: 4px;
  font-size: 14px;
}

.input-section {
  display: flex;
  align-items: center;
  gap: 10px;
}

.input-section label {
  min-width: 60px;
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

.button-section {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.btn {
  background-color: #27ae60;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 12px;
  flex: 1;
  min-width: 70px;
}

.btn:hover {
  background-color: #229954;
}

.info-box {
  padding: 10px;
  background-color: #d5f4e6;
  border: 1px solid #27ae60;
  border-radius: 4px;
  font-size: 12px;
}

.info-box p {
  margin: 0 0 8px 0;
  font-weight: bold;
  color: #27ae60;
}

.info-box ul {
  margin: 0;
  padding-left: 20px;
  color: #2c3e50;
}

.info-box li {
  margin: 2px 0;
}
</style>
