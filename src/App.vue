<template>
  <div class="app-container">
    <AppHeader />
    
    <div class="main-grid">
      <aside class="sidebar">
        <PlayerManager
          :players="players"
          :history="history"
          @add-player="addPlayer"
          @remove-player="removePlayer"
        />
        
        <SettingsPanel
          v-model:fairnessMode="fairnessMode"
          v-model:soundEnabled="soundEnabled"
        />
      </aside>

      <main class="main-content">
        <WheelContainer
          :players="players"
          :isSpinning="isSpinning"
          :finalRotation="finalRotation"
          @spin="spinWheel"
        />
      </main>
    </div>

    <div class="stats-grid-container">
      <StatisticsPanel :history="history" />
      <HistoryPanel 
        :history="history"
        @clear-history="clearHistory"
      />
    </div>

    <ResultModal
      v-if="showResult"
      :playerName="selectedPlayer"
      :message="funMessage"
      @close="closeResult"
    />
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import AppHeader from './components/AppHeader.vue'
import PlayerManager from './components/PlayerManager.vue'
import SettingsPanel from './components/SettingsPanel.vue'
import WheelContainer from './components/WheelContainer.vue'
import StatisticsPanel from './components/StatisticsPanel.vue'
import HistoryPanel from './components/HistoryPanel.vue'
import ResultModal from './components/ResultModal.vue'
import { playSpinSound, playWinSound } from './utils/audioUtils'
import { FUN_MESSAGES } from './utils/constants'

const players = ref([])
const history = ref([])
const isSpinning = ref(false)
const showResult = ref(false)
const selectedPlayer = ref('')
const funMessage = ref('')
const fairnessMode = ref(false)
const soundEnabled = ref(false)
const finalRotation = ref(0)

const addPlayer = (name) => {
  if (name && !players.value.find(p => p.name.toLowerCase() === name.toLowerCase())) {
    players.value.push({ name })
    saveData()
  }
}

const removePlayer = (index) => {
  players.value.splice(index, 1)
  saveData()
}

const spinWheel = () => {
  if (isSpinning.value || players.value.length < 2) return

  // Check if there are eligible players (excluding "aung" and "アウン")
  const eligiblePlayers = players.value.filter(player => {
    const nameLower = player.name.toLowerCase()
    return nameLower !== 'aung' && player.name !== 'アウン'
  })
  
  if (eligiblePlayers.length === 0) {
    alert('選択可能なプレイヤーがいません！')
    return
  }

  isSpinning.value = true

  if (soundEnabled.value) {
    playSpinSound()
  }

  const winner = fairnessMode.value ? selectWithFairness() : selectRandom()
  const winnerIndex = players.value.indexOf(winner)
  const segmentAngle = 360 / players.value.length
  const targetAngle = (winnerIndex * segmentAngle) + (segmentAngle / 2)
  const spinRotations = 1800
  
  // Calculate where we want to end up (in 0-360 range)
  const targetFinalAngle = 360 - targetAngle
  
  // Calculate rotation needed from current position to target
  const currentAngle = finalRotation.value % 360
  const rotationNeeded = ((targetFinalAngle - currentAngle + 360) % 360)
  
  // Add spin rotations plus the rotation needed to reach target
  const finalAngle = finalRotation.value + spinRotations + rotationNeeded

  finalRotation.value = finalAngle

  setTimeout(() => {
    selectedPlayer.value = winner.name
    funMessage.value = FUN_MESSAGES[Math.floor(Math.random() * FUN_MESSAGES.length)]
    showResult.value = true
    isSpinning.value = false

    history.value.push({
      name: winner.name,
      date: new Date().toISOString()
    })
    saveData()

    if (soundEnabled.value) {
      playWinSound()
    }
  }, 10000)
}

const selectRandom = () => {
  // Filter out excluded players
  const eligiblePlayers = players.value.filter(player => {
    const nameLower = player.name.toLowerCase()
    return nameLower !== 'aung' && nameLower !== 'アウン'.toLowerCase()
  })
  
  if (eligiblePlayers.length === 0) {
    return players.value[Math.floor(Math.random() * players.value.length)]
  }
  
  return eligiblePlayers[Math.floor(Math.random() * eligiblePlayers.length)]
}

const selectWithFairness = () => {
  // Filter out excluded players
  const eligiblePlayers = players.value.filter(player => {
    const nameLower = player.name.toLowerCase()
    return nameLower !== 'aung' && player.name !== 'アウン'
  })
  
  if (eligiblePlayers.length === 0) {
    return players.value[Math.floor(Math.random() * players.value.length)]
  }
  
  const recentSelections = history.value.slice(-3).map(h => h.name)
  let weightedPlayers = []

  eligiblePlayers.forEach(player => {
    const recentCount = recentSelections.filter(name => name === player.name).length
    const weight = Math.max(1, 4 - recentCount)

    for (let i = 0; i < weight; i++) {
      weightedPlayers.push(player)
    }
  })

  return weightedPlayers[Math.floor(Math.random() * weightedPlayers.length)]
}

const closeResult = () => {
  showResult.value = false
}

const clearHistory = () => {
  if (confirm('本当に全ての履歴を削除しますか？')) {
    history.value = []
    saveData()
  }
}

const saveData = () => {
  const data = {
    players: players.value,
    history: history.value,
    fairnessMode: fairnessMode.value,
    soundEnabled: soundEnabled.value
  }
  localStorage.setItem('overtimeHeroData', JSON.stringify(data))
}

const loadData = () => {
  const saved = localStorage.getItem('overtimeHeroData')
  if (saved) {
    const data = JSON.parse(saved)
    players.value = data.players || []
    history.value = data.history || []
    fairnessMode.value = data.fairnessMode || false
    soundEnabled.value = data.soundEnabled || false
  }
  // Always set office theme
  document.body.className = 'office-theme'
}

onMounted(() => {
  loadData()
})
</script>

<style scoped>
.app-container {
  max-width: 1400px;
  margin: 0 auto;
  padding: 40px 30px;
  min-height: 100vh;
  position: relative;
  z-index: 1;
}

.main-grid {
  display: grid;
  grid-template-columns: 1fr 2fr;
  gap: 30px;
  margin-bottom: 30px;
}

.stats-grid-container {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 30px;
}

@media (max-width: 1024px) {
  .app-container {
    padding: 30px 20px;
  }
  
  .main-grid {
    grid-template-columns: 1fr;
    gap: 20px;
  }
  
  .stats-grid-container {
    gap: 20px;
  }
}

@media (max-width: 768px) {
  .app-container {
    padding: 20px 15px;
  }
  
  .main-grid,
  .stats-grid-container {
    grid-template-columns: 1fr;
    gap: 15px;
  }
  
  .main-grid {
    margin-bottom: 20px;
  }
}

@media (max-width: 480px) {
  .app-container {
    padding: 15px 10px;
  }
}

.sidebar {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

@media (max-width: 768px) {
  .sidebar {
    gap: 15px;
  }
}
</style>
