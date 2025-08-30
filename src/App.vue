<script setup>
import Parent from './components/Parent.vue'
import VModelParent from './components/VModelParent.vue'
</script>

<template>
  <div id="app">
    <header class="app-header">
      <h1>Vue 3.4 父子组件通信示例</h1>
      <p>演示props传递、事件监听、v-model双向绑定和组件间数据流</p>
    </header>
    
    <main>
      <!-- 原有的父子组件通信示例 -->
      <Parent />
      
      <!-- 新增的v-model双向绑定示例 -->
      <VModelParent />
    </main>
    
    <footer class="app-footer">
      <p>Vue 3.4 + Composition API + Script Setup + v-model</p>
    </footer>
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  min-height: 100vh;
  color: #333;
}

#app {
  min-height: 100vh;
}

.app-header {
  text-align: center;
  padding: 40px 20px;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(10px);
  box-shadow: 0 2px 20px rgba(0, 0, 0, 0.1);
}

.app-header h1 {
  color: #2c3e50;
  margin-bottom: 10px;
  font-size: 2.5rem;
  font-weight: 300;
}

.app-header p {
  color: #7f8c8d;
  font-size: 1.1rem;
}

main {
  padding: 20px;
}

.app-footer {
  text-align: center;
  padding: 20px;
  background: rgba(255, 255, 255, 0.9);
  color: #7f8c8d;
  font-size: 0.9rem;
}
</style>
