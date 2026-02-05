<template>
  <header class="header">
    
    <h1>残業ヒーロールーレット</h1>
    <p>フェアでスマートな選択システム<div class="header-badge">アウン</div></p>
    <div class="header-decoration">
      <span class="deco-line"></span>
      <span class="deco-diamond">◆</span>
      <span class="deco-line"></span>
    </div>
  </header>
</template>

<style scoped>
.header {
  text-align: center;
  color: white;
  margin-bottom: 50px;
  position: relative;
  padding-top: 20px;
}

.header-badge {
  display: inline-block;
  background: linear-gradient(135deg, #daa520 0%, #b8860b 100%);
  color: #1a1a2e;
  font-size: 0.7em;
  font-weight: 700;
  letter-spacing: 3px;
  padding: 6px 20px;
  border-radius: 20px;
  margin-bottom: 20px;
  font-family: 'Inter', sans-serif;
}

.header h1 {
  font-family: 'Playfair Display', serif;
  font-size: 4em;
  font-weight: 700;
  margin-bottom: 15px;
  background: linear-gradient(145deg, #fff8dc 0%, #ffd700 25%, #daa520 50%, #ffd700 75%, #fff8dc 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  letter-spacing: 3px;
  position: relative;
  display: inline-block;
  line-height: 1.1;
}

.header p {
  font-size: 1.1em;
  font-weight: 400;
  letter-spacing: 4px;
  color: rgba(218, 165, 32, 0.7);
  text-transform: uppercase;
  margin-bottom: 25px;
}

.header-decoration {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
}

.deco-line {
  width: 80px;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(218, 165, 32, 0.5), transparent);
}

.deco-diamond {
  color: rgba(218, 165, 32, 0.6);
  font-size: 0.8em;
}

@media (max-width: 1024px) {
  .header {
    margin-bottom: 35px;
  }
  
  .header h1 {
    font-size: 3.2em;
  }
}

@media (max-width: 768px) {
  .header {
    margin-bottom: 25px;
    padding-top: 10px;
  }
  
  .header h1 {
    font-size: 2.5em;
    letter-spacing: 2px;
  }
  
  .header p {
    font-size: 0.9em;
    letter-spacing: 2px;
  }
  
  .header-badge {
    font-size: 0.65em;
    padding: 5px 15px;
    letter-spacing: 2px;
  }
  
  .deco-line {
    width: 50px;
  }
}

@media (max-width: 480px) {
  .header h1 {
    font-size: 1.8em;
    letter-spacing: 1px;
  }
  
  .header p {
    font-size: 0.75em;
    letter-spacing: 1px;
  }
  
  .deco-line {
    width: 30px;
  }
}
</style>
