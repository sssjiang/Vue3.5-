<template>
  <div class="vmodel-child">
    <h4>子组件</h4>
    
    <div class="child-content">
      <div class="value-display">
        <strong>接收到的值:</strong> {{ modelValue }}
      </div>
      
      <div class="input-section">
        <label>修改值:</label>
        <input 
          :value="modelValue" 
          @input="updateValue"
          placeholder="输入新值"
          class="input"
        />
      </div>
      
      <div class="button-section">
        <button @click="setRandomValue" class="btn">随机值</button>
        <button @click="resetValue" class="btn">重置</button>
        <button @click="clearValue" class="btn">清空</button>
      </div>
    </div>
  </div>
</template>

<script setup>
// 定义props - 接收父组件的值
const props = defineProps({
  modelValue: {
    type: String,
    default: ''
  }
})

// 定义emits - 向父组件发送更新事件
const emit = defineEmits(['update:modelValue'])

// 更新值的方法
const updateValue = (event) => {
  emit('update:modelValue', event.target.value)
}

// 设置随机值
const setRandomValue = () => {
  const randomValues = ['随机值1', '随机值2', '随机值3', '随机值4', '随机值5']
  const randomIndex = Math.floor(Math.random() * randomValues.length)
  emit('update:modelValue', randomValues[randomIndex])
}

// 重置值
const resetValue = () => {
  emit('update:modelValue', 'Hello from Parent')
}

// 清空值
const clearValue = () => {
  emit('update:modelValue', '')
}
</script>

<style scoped>
.vmodel-child {
  border: 2px solid #e74c3c;
  border-radius: 6px;
  padding: 15px;
  margin: 15px 0;
  background-color: #fdf2f2;
}

h4 {
  color: #e74c3c;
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
  gap: 10px;
}

.btn {
  background-color: #e74c3c;
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  flex: 1;
}

.btn:hover {
  background-color: #c0392b;
}
</style>
