<template>
  <div class="modal-overlay" @click="$emit('close')">
    <canvas ref="fireworksCanvas" class="fireworks-canvas"></canvas>
    <div class="modal-content" @click.stop>
      <div class="modal-decoration top">
        <span class="deco-line"></span>
        <span class="deco-diamond">◆</span>
        <span class="deco-line"></span>
      </div>
      
      <div class="result-badge">選択完了</div>
      <div class="result-title">本日の残業ヒーロー</div>
      <div class="result-name">{{ playerName }}</div>
      <div class="result-message">{{ message }}</div>
      
      <div class="modal-decoration bottom">
        <span class="deco-line"></span>
        <span class="deco-diamond">◆</span>
        <span class="deco-line"></span>
      </div>
      
      <button class="btn btn-primary btn-close" @click="$emit('close')">
        続ける
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

defineProps({
  playerName: String,
  message: String
})

defineEmits(['close'])

const fireworksCanvas = ref(null)
let animationId = null
let particles = []

class Particle {
  constructor(x, y, color) {
    this.x = x
    this.y = y
    this.color = color
    this.velocity = {
      x: (Math.random() - 0.5) * 8,
      y: (Math.random() - 0.5) * 8
    }
    this.alpha = 1
    this.decay = Math.random() * 0.015 + 0.015
    this.size = Math.random() * 3 + 2
  }

  update() {
    this.velocity.y += 0.1
    this.x += this.velocity.x
    this.y += this.velocity.y
    this.alpha -= this.decay
  }

  draw(ctx) {
    ctx.save()
    ctx.globalAlpha = this.alpha
    ctx.fillStyle = this.color
    ctx.beginPath()
    ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2)
    ctx.fill()
    ctx.restore()
  }
}

const createFirework = (x, y) => {
  const colors = [
    '#ffd700', '#ffed4e', '#ff6b6b', '#4ecdc4', 
    '#45b7d1', '#f7b731', '#5f27cd', '#00d2d3',
    '#daa520', '#fff8dc', '#ffa502', '#ff6348'
  ]
  const particleCount = 50
  
  for (let i = 0; i < particleCount; i++) {
    const color = colors[Math.floor(Math.random() * colors.length)]
    particles.push(new Particle(x, y, color))
  }
}

const animate = (ctx, canvas) => {
  ctx.fillStyle = 'rgba(10, 10, 20, 0.1)'
  ctx.fillRect(0, 0, canvas.width, canvas.height)

  particles = particles.filter(particle => particle.alpha > 0)

  particles.forEach(particle => {
    particle.update()
    particle.draw(ctx)
  })

  if (Math.random() < 0.1) {
    const x = Math.random() * canvas.width
    const y = Math.random() * canvas.height * 0.6
    createFirework(x, y)
  }

  animationId = requestAnimationFrame(() => animate(ctx, canvas))
}

onMounted(() => {
  if (fireworksCanvas.value) {
    const canvas = fireworksCanvas.value
    const ctx = canvas.getContext('2d')
    
    canvas.width = window.innerWidth
    canvas.height = window.innerHeight

    // Initial fireworks
    for (let i = 0; i < 3; i++) {
      setTimeout(() => {
        const x = Math.random() * canvas.width
        const y = Math.random() * canvas.height * 0.5
        createFirework(x, y)
      }, i * 200)
    }

    animate(ctx, canvas)
  }
})

onUnmounted(() => {
  if (animationId) {
    cancelAnimationFrame(animationId)
  }
  particles = []
})
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: rgba(10, 10, 20, 0.9);
  backdrop-filter: blur(15px);
  -webkit-backdrop-filter: blur(15px);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  animation: fadeIn 0.5s ease;
}

.fireworks-canvas {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 1;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.modal-content {
  background: linear-gradient(145deg, rgba(30, 30, 45, 0.98) 0%, rgba(20, 22, 35, 0.98) 100%);
  backdrop-filter: blur(25px);
  padding: 50px 70px;
  border-radius: 24px;
  text-align: center;
  max-width: 550px;
  animation: slideUp 0.7s cubic-bezier(0.4, 0, 0.2, 1);
  box-shadow:
    0 30px 100px rgba(0, 0, 0, 0.6),
    inset 0 1px 0 rgba(255, 248, 220, 0.08),
    0 0 0 1px rgba(218, 165, 32, 0.2);
  border: 1px solid rgba(218, 165, 32, 0.15);
  position: relative;
  overflow: hidden;
  z-index: 2;
}

.modal-content::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(218, 165, 32, 0.4), transparent);
}

.modal-decoration {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 15px;
}

.modal-decoration.top {
  margin-bottom: 30px;
}

.modal-decoration.bottom {
  margin-top: 30px;
  margin-bottom: 25px;
}

.deco-line {
  width: 60px;
  height: 1px;
  background: linear-gradient(90deg, transparent, rgba(218, 165, 32, 0.4), transparent);
}

.deco-diamond {
  color: rgba(218, 165, 32, 0.5);
  font-size: 0.7em;
}

@keyframes slideUp {
  from {
    transform: translateY(80px) scale(0.95);
    opacity: 0;
  }
  to {
    transform: translateY(0) scale(1);
    opacity: 1;
  }
}

.result-badge {
  display: inline-block;
  background: linear-gradient(135deg, #daa520 0%, #b8860b 100%);
  color: #1a1a2e;
  font-size: 0.75em;
  font-weight: 700;
  letter-spacing: 4px;
  padding: 8px 25px;
  border-radius: 20px;
  margin-bottom: 20px;
  font-family: 'Inter', sans-serif;
  animation: badgePulse 2s ease-in-out infinite;
}

@keyframes badgePulse {
  0%, 100% {
    box-shadow: 0 0 0 0 rgba(218, 165, 32, 0.4);
  }
  50% {
    box-shadow: 0 0 20px 5px rgba(218, 165, 32, 0.2);
  }
}

.result-title {
  font-size: 1.3em;
  color: rgba(255, 248, 220, 0.6);
  margin-bottom: 15px;
  font-family: 'Playfair Display', serif;
  font-weight: 400;
  letter-spacing: 3px;
  text-transform: uppercase;
}

.result-name {
  font-size: 3em;
  font-weight: 700;
  background: linear-gradient(135deg, #fff8dc 0%, #daa520 50%, #b8860b 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  margin-bottom: 20px;
  font-family: 'Playfair Display', serif;
  letter-spacing: 2px;
  animation: nameGlow 3s ease-in-out infinite;
}

@keyframes nameGlow {
  0%, 100% {
    filter: drop-shadow(0 0 10px rgba(218, 165, 32, 0.3));
  }
  50% {
    filter: drop-shadow(0 0 25px rgba(218, 165, 32, 0.5));
  }
}

.result-message {
  font-size: 1.2em;
  color: rgba(255, 248, 220, 0.5);
  font-style: italic;
  font-weight: 400;
  letter-spacing: 1px;
}

.btn-close {
  padding: 15px 45px;
  font-size: 1.1em;
  background: linear-gradient(135deg, #daa520 0%, #b8860b 100%);
  color: #1a1a2e;
  border: none;
  border-radius: 30px;
  cursor: pointer;
  font-weight: 600;
  letter-spacing: 2px;
  text-transform: uppercase;
  transition: all 0.3s ease;
  box-shadow: 0 8px 25px rgba(218, 165, 32, 0.25);
}

.btn-close:hover {
  transform: translateY(-2px);
  box-shadow: 0 12px 35px rgba(218, 165, 32, 0.35);
}

@media (max-width: 768px) {
  .modal-content {
    padding: 45px 35px;
    margin: 20px;
    max-width: 90%;
  }
  
  .result-badge {
    font-size: 0.7em;
    padding: 7px 20px;
    letter-spacing: 3px;
  }
  
  .result-name {
    font-size: 2.4em;
  }
  
  .result-title {
    font-size: 1.2em;
  }
  
  .result-message {
    font-size: 1.1em;
  }
  
  .btn-close {
    padding: 14px 40px;
    font-size: 1em;
  }
}

@media (max-width: 480px) {
  .modal-content {
    padding: 35px 25px;
    margin: 15px;
    max-width: 95%;
    border-radius: 20px;
  }
  
  .result-badge {
    font-size: 0.65em;
    padding: 6px 18px;
    letter-spacing: 2px;
  }
  
  .result-name {
    font-size: 1.8em;
    letter-spacing: 1px;
  }
  
  .result-title {
    font-size: 1em;
    letter-spacing: 2px;
  }
  
  .result-message {
    font-size: 0.95em;
  }
  
  .btn-close {
    padding: 12px 30px;
    font-size: 0.9em;
    letter-spacing: 1px;
  }
  
  .modal-decoration.top {
    margin-bottom: 20px;
  }
  
  .modal-decoration.bottom {
    margin-top: 20px;
    margin-bottom: 20px;
  }
  
  .deco-line {
    width: 40px;
  }
}
</style>
