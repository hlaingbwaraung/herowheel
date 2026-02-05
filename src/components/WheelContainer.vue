<template>
  <div class="card">
    <div class="wheel-container">
      <h2>🎯 ルーレットを回す</h2>

      <div v-if="players.length < 2" class="empty-state">
        <div class="empty-state-icon">🎡</div>
        <p>開始するには最低2人のプレイヤーが必要です！</p>
      </div>

      <div v-else class="wheel-wrapper">
        <!-- SVG Arrow Pointer -->
        <svg class="wheel-pointer" viewBox="0 0 60 80" fill="none" xmlns="http://www.w3.org/2000/svg">
          <defs>
            <linearGradient id="arrowGradient" x1="0%" y1="0%" x2="0%" y2="100%">
              <stop offset="0%" style="stop-color:#fff8dc"/>
              <stop offset="30%" style="stop-color:#ffd700"/>
              <stop offset="70%" style="stop-color:#daa520"/>
              <stop offset="100%" style="stop-color:#b8860b"/>
            </linearGradient>
            <filter id="arrowShadow" x="-50%" y="-50%" width="200%" height="200%">
              <feDropShadow dx="0" dy="4" stdDeviation="6" flood-color="rgba(0,0,0,0.4)"/>
            </filter>
          </defs>
          <g transform="rotate(180 30 40)">
            <path d="M30 0 L55 35 L42 35 L42 80 L18 80 L18 35 L5 35 Z" 
                  fill="url(#arrowGradient)" 
                  stroke="rgba(255,255,255,0.6)" 
                  stroke-width="2"
                  filter="url(#arrowShadow)"/>
            <path d="M30 8 L48 35 L40 35 L40 72 L20 72 L20 35 L12 35 Z" 
                  fill="none" 
                  stroke="rgba(255,255,255,0.3)" 
                  stroke-width="1"/>
          </g>
        </svg>
        <div class="wheel-outer">
          <div
            class="wheel"
            :class="{ spinning: isSpinning }"
            :style="{ transform: `rotate(${finalRotation}deg)` }"
          >
            <!-- SVG Wheel -->
            <svg viewBox="0 0 400 400" class="wheel-svg">
              <defs>
                <filter id="shadow" x="-20%" y="-20%" width="140%" height="140%">
                  <feDropShadow dx="0" dy="2" stdDeviation="2" flood-opacity="0.3"/>
                </filter>
              </defs>
              
              <!-- Segments -->
              <g v-for="(player, index) in players" :key="index">
                <path
                  :d="getSegmentPath(index)"
                  :fill="getSegmentFill(index)"
                  stroke="rgba(255,255,255,0.15)"
                  stroke-width="2"
                />
                <!-- Player Name -->
                <text
                  :transform="getTextTransform(index)"
                  text-anchor="middle"
                  dominant-baseline="middle"
                  class="segment-label"
                  :font-size="getTextSize()"
                >
                  {{ truncateName(player.name) }}
                </text>
              </g>
              
              <!-- Center Circle - Luxurious Gold -->
              <defs>
                <linearGradient id="centerGradient" x1="0%" y1="0%" x2="100%" y2="100%">
                  <stop offset="0%" style="stop-color:#fff8dc"/>
                  <stop offset="25%" style="stop-color:#ffd700"/>
                  <stop offset="50%" style="stop-color:#daa520"/>
                  <stop offset="75%" style="stop-color:#ffd700"/>
                  <stop offset="100%" style="stop-color:#fff8dc"/>
                </linearGradient>
                <radialGradient id="centerGlow" cx="30%" cy="30%" r="70%">
                  <stop offset="0%" style="stop-color:rgba(255,255,255,0.8)"/>
                  <stop offset="100%" style="stop-color:rgba(255,255,255,0)"/>
                </radialGradient>
              </defs>
              <circle cx="200" cy="200" r="52" fill="#1a1a2e" stroke="#daa520" stroke-width="3"/>
              <circle cx="200" cy="200" r="48" fill="url(#centerGradient)" stroke="rgba(255,255,255,0.6)" stroke-width="2"/>
              <circle cx="200" cy="200" r="48" fill="url(#centerGlow)"/>
              <circle cx="200" cy="200" r="38" fill="none" stroke="rgba(184,134,11,0.5)" stroke-width="1"/>
              <text x="200" y="198" text-anchor="middle" dominant-baseline="middle" font-size="18" fill="#1a1a2e" font-weight="900" font-family="Noto Sans JP, sans-serif">回転</text>
              <text x="200" y="212" text-anchor="middle" dominant-baseline="middle" font-size="9" fill="#5a4a2a" font-weight="600" letter-spacing="1">勝利</text>
            </svg>
          </div>
        </div>

        <button
          class="spin-btn"
          @click="$emit('spin')"
          :disabled="isSpinning || players.length < 2"
        >
          {{ isSpinning ? '🌀 回転中...' : '▶️ スピン！' }}
        </button>
      </div>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  players: Array,
  isSpinning: Boolean,
  finalRotation: Number
})

defineEmits(['spin'])

// Luxury relaxing color palette - soft, elegant tones
const segmentColors = [
  '#7c6f9f', '#c9a87c', '#6b9dad', '#d4a574',
  '#9b8aa8', '#c48b8b', '#8fac8b', '#8ba3c4',
  '#c4a088', '#7fb5b5', '#b08fbc', '#8ec4a7'
]

const getSegmentFill = (index) => {
  return segmentColors[index % segmentColors.length]
}

const getSegmentPath = (index) => {
  const total = props.players.length
  const anglePerSegment = 360 / total
  const startAngle = index * anglePerSegment - 90
  const endAngle = startAngle + anglePerSegment
  
  const startRad = (startAngle * Math.PI) / 180
  const endRad = (endAngle * Math.PI) / 180
  
  const cx = 200
  const cy = 200
  const outerR = 195
  const innerR = 55
  
  const x1Outer = cx + outerR * Math.cos(startRad)
  const y1Outer = cy + outerR * Math.sin(startRad)
  const x2Outer = cx + outerR * Math.cos(endRad)
  const y2Outer = cy + outerR * Math.sin(endRad)
  
  const x1Inner = cx + innerR * Math.cos(endRad)
  const y1Inner = cy + innerR * Math.sin(endRad)
  const x2Inner = cx + innerR * Math.cos(startRad)
  const y2Inner = cy + innerR * Math.sin(startRad)
  
  const largeArc = anglePerSegment > 180 ? 1 : 0
  
  return `M ${x1Outer} ${y1Outer} 
          A ${outerR} ${outerR} 0 ${largeArc} 1 ${x2Outer} ${y2Outer} 
          L ${x1Inner} ${y1Inner} 
          A ${innerR} ${innerR} 0 ${largeArc} 0 ${x2Inner} ${y2Inner} 
          Z`
}

const getTextTransform = (index) => {
  const total = props.players.length
  const anglePerSegment = 360 / total
  const midAngle = index * anglePerSegment + anglePerSegment / 2 - 90
  
  const rad = (midAngle * Math.PI) / 180
  const cx = 200
  const cy = 200
  const textRadius = 130
  
  const x = cx + textRadius * Math.cos(rad)
  const y = cy + textRadius * Math.sin(rad)
  
  // Rotate text along the radius direction
  let rotation = midAngle
  
  return `translate(${x}, ${y}) rotate(${rotation + 90})`
}

const getTextSize = () => {
  const count = props.players.length
  if (count <= 2) return '24'
  if (count <= 3) return '22'
  if (count <= 4) return '20'
  if (count <= 5) return '18'
  if (count <= 6) return '16'
  if (count <= 8) return '14'
  return '12'
}

const truncateName = (name) => {
  const count = props.players.length
  let maxLen = 10
  if (count <= 3) maxLen = 12
  else if (count <= 5) maxLen = 10
  else if (count <= 8) maxLen = 8
  else maxLen = 6
  
  if (name.length > maxLen) {
    return name.substring(0, maxLen - 1) + '…'
  }
  return name
}
</script>

<style scoped>
.wheel-container {
  text-align: center;
  padding: 60px 20px;
}

.wheel-wrapper {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.wheel-outer {
  position: relative;
  width: 500px;
  height: 500px;
  margin-bottom: 50px;
  margin-top: 50px;
}

.wheel {
  width: 100%;
  height: 100%;
  border-radius: 50%;
  box-shadow:
    0 0 0 8px rgba(218, 165, 32, 0.3),
    0 0 0 12px rgba(255, 248, 220, 0.2),
    0 0 0 16px rgba(218, 165, 32, 0.15),
    0 0 80px rgba(218, 165, 32, 0.25),
    0 25px 80px rgba(0, 0, 0, 0.4),
    inset 0 0 40px rgba(0, 0, 0, 0.1);
  transition: none;
  background: linear-gradient(145deg, #2a2a4a 0%, #1a1a2e 100%);
}

.wheel.spinning {
  transition: transform 10s cubic-bezier(0.17, 0.67, 0.12, 0.99) !important;
}

.wheel-svg {
  width: 100%;
  height: 100%;
  display: block;
}

.segment-label {
  fill: white;
  font-family: 'Inter', sans-serif;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1px;
  paint-order: stroke;
  stroke: rgba(0, 0, 0, 0.5);
  stroke-width: 3px;
  stroke-linecap: round;
  stroke-linejoin: round;
}

.wheel-pointer {
  position: absolute;
  top: 10px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 30;
  width: 50px;
  height: 70px;
}

.spin-btn {
  padding: 24px 60px;
  font-size: 1.4em;
  background: linear-gradient(145deg, #fff8dc 0%, #ffd700 30%, #daa520 70%, #b8860b 100%);
  background-size: 200% 100%;
  color: #2a1810;
  border: none;
  border-radius: 60px;
  cursor: pointer;
  transition: all 0.5s cubic-bezier(0.4, 0, 0.2, 1);
  font-weight: 700;
  box-shadow:
    0 6px 30px rgba(218, 165, 32, 0.35),
    0 2px 10px rgba(0, 0, 0, 0.2),
    inset 0 2px 0 rgba(255, 255, 255, 0.4),
    inset 0 -2px 0 rgba(0, 0, 0, 0.1);
  font-family: 'Playfair Display', serif;
  letter-spacing: 3px;
  text-transform: uppercase;
  position: relative;
  overflow: hidden;
  border: 2px solid rgba(255, 248, 220, 0.5);
}

.spin-btn::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.4), transparent);
  transition: left 0.5s;
}

.spin-btn:hover::before {
  left: 100%;
}

.spin-btn:hover:not(:disabled) {
  transform: translateY(-4px) scale(1.03);
  box-shadow:
    0 12px 45px rgba(218, 165, 32, 0.5),
    0 4px 15px rgba(0, 0, 0, 0.25),
    inset 0 2px 0 rgba(255, 255, 255, 0.5),
    inset 0 -2px 0 rgba(0, 0, 0, 0.1);
  background-position: 100% 0;
  border-color: rgba(255, 255, 255, 0.7);
}

.spin-btn:active:not(:disabled) {
  transform: translateY(-1px) scale(0.98);
}

.spin-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  transform: none;
}

@media (max-width: 1024px) {
  .wheel-container {
    padding: 40px 15px;
  }
  
  .wheel-outer {
    width: 420px;
    height: 420px;
  }
}

@media (max-width: 768px) {
  .wheel-container {
    padding: 30px 10px;
  }
  
  .wheel-outer {
    width: 340px;
    height: 340px;
    margin-top: 30px;
    margin-bottom: 35px;
  }

  .spin-btn {
    padding: 18px 40px;
    font-size: 1.1em;
    letter-spacing: 2px;
  }

  .wheel-pointer {
    width: 40px;
    height: 55px;
    top: 8px;
  }
}

@media (max-width: 480px) {
  .wheel-container {
    padding: 20px 5px;
  }
  
  .wheel-container h2 {
    font-size: 1.3em;
  }
  
  .wheel-outer {
    width: 280px;
    height: 280px;
    margin-top: 25px;
    margin-bottom: 30px;
  }
  
  .spin-btn {
    padding: 15px 30px;
    font-size: 1em;
    letter-spacing: 1px;
  }
  
  .wheel-pointer {
    width: 35px;
    height: 50px;
    top: 6px;
  }
}

/* Empty State */
.empty-state {
  text-align: center;
  padding: 60px 20px;
  color: rgba(255, 255, 255, 0.4);
}

.empty-state-icon {
  font-size: 5em;
  margin-bottom: 20px;
  opacity: 0.3;
}

.empty-state p {
  font-size: 1.1em;
  letter-spacing: 0.5px;
}
</style>
