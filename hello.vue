<template>
    <div class="container">
      <header>
        <h1>Hello, World!</h1>
        <p class="subtitle">我的第一个前端页面</p>
      </header>
      
      <div class="content">
        <div class="card">
          <h2><i class="fas fa-code"></i> 前端技术展示</h2>
          <p>这是一个简单的Hello World页面，展示了HTML、CSS和JavaScript的基础用法。</p>
          
          <div class="counter">
            <button class="btn" @click="decrement"><i class="fas fa-minus"></i></button>
            <div class="counter-value">{{ count }}</div>
            <button class="btn" @click="increment"><i class="fas fa-plus"></i></button>
          </div>
          
          <div class="input-group">
            <input type="text" v-model="name" placeholder="请输入你的名字">
          </div>
          
          <button class="btn" @click="greet" style="width: 100%">
            <i class="fas fa-hand-wave"></i> 打招呼
          </button>
          
          <div class="message" v-if="showMessage">{{ greetingMessage }}</div>
        </div>
        
        <div class="features">
          <div class="feature">
            <i class="fas fa-desktop"></i>
            <h3>响应式设计</h3>
            <p>适配各种屏幕尺寸</p>
          </div>
          <div class="feature">
            <i class="fas fa-palette"></i>
            <h3>现代UI</h3>
            <p>简洁美观的界面设计</p>
          </div>
          <div class="feature">
            <i class="fas fa-bolt"></i>
            <h3>交互功能</h3>
            <p>计数器与用户问候</p>
          </div>
        </div>
      </div>
      
      <footer>
        <p>© 2023 前端Hello World | 使用Vue.js构建</p>
      </footer>
    </div>
  </template>
  
  <script>
  export default {
    name: 'HelloWorld',
    data() {
      return {
        count: 0,
        name: '',
        showMessage: false,
        greetingMessage: ''
      }
    },
    methods: {
      increment() {
        this.count++;
      },
      decrement() {
        this.count--;
      },
      greet() {
        const name = this.name || '朋友';
        this.greetingMessage = `你好，${name}！欢迎来到前端世界！`;
        this.showMessage = true;
        
        // 5秒后隐藏消息
        setTimeout(() => {
          this.showMessage = false;
        }, 5000);
      }
    }
  }
  </script>
  
  <style scoped>
  * {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  }
  
  body {
    background: linear-gradient(135deg, #6e8efb, #a777e3);
    color: #333;
    min-height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    padding: 20px;
  }
  
  .container {
    max-width: 800px;
    width: 100%;
    background: white;
    border-radius: 20px;
    box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
    overflow: hidden;
  }
  
  header {
    background: #4e54c8;
    color: white;
    padding: 30px;
    text-align: center;
  }
  
  h1 {
    font-size: 2.5rem;
    margin-bottom: 10px;
    animation: pulse 2s infinite;
  }
  
  .subtitle {
    font-size: 1.2rem;
    opacity: 0.9;
  }
  
  .content {
    padding: 30px;
  }
  
  .card {
    background: #f8f9fa;
    border-radius: 15px;
    padding: 25px;
    margin-bottom: 25px;
    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
  }
  
  .card h2 {
    color: #4e54c8;
    margin-bottom: 15px;
    display: flex;
    align-items: center;
    gap: 10px;
  }
  
  .btn {
    background: #4e54c8;
    color: white;
    border: none;
    padding: 12px 25px;
    border-radius: 8px;
    cursor: pointer;
    font-size: 1rem;
    transition: all 0.3s;
    margin: 10px 5px;
  }
  
  .btn:hover {
    background: #3a3eb9;
    transform: translateY(-2px);
    box-shadow: 0 5px 15px rgba(78, 84, 200, 0.3);
  }
  
  .counter {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 15px;
    margin: 20px 0;
  }
  
  .counter-value {
    font-size: 2rem;
    font-weight: bold;
    color: #4e54c8;
    min-width: 50px;
    text-align: center;
  }
  
  .input-group {
    margin: 20px 0;
  }
  
  input {
    width: 100%;
    padding: 12px 15px;
    border: 2px solid #ddd;
    border-radius: 8px;
    font-size: 1rem;
    transition: border 0.3s;
  }
  
  input:focus {
    border-color: #4e54c8;
    outline: none;
  }
  
  .message {
    text-align: center;
    padding: 15px;
    border-radius: 8px;
    margin: 20px 0;
    background: #e9f7ef;
    color: #2e7d32;
  }
  
  footer {
    text-align: center;
    padding: 20px;
    background: #f1f3f5;
    color: #6c757d;
  }
  
  .features {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
    margin: 30px 0;
  }
  
  .feature {
    text-align: center;
    padding: 20px;
    background: white;
    border-radius: 10px;
    box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
  }
  
  .feature i {
    font-size: 2.5rem;
    color: #4e54c8;
    margin-bottom: 15px;
  }
  
  @keyframes pulse {
    0% { transform: scale(1); }
    50% { transform: scale(1.05); }
    100% { transform: scale(1); }
  }
  
  @media (max-width: 600px) {
    h1 {
      font-size: 2rem;
    }
    
    .content {
      padding: 20px;
    }
    
    .features {
      grid-template-columns: 1fr;
    }
  }
  </style>