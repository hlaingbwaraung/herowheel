<template>
  <div class="card">
    <h2>プレイヤー</h2>
    
    <div class="player-input">
      <input
        v-model="newPlayerName"
        @keyup.enter="handleAddPlayer"
        placeholder="プレイヤー名を入力..."
        type="text"
      />
      <button class="btn btn-primary" @click="handleAddPlayer">追加</button>
    </div>

    <ul v-if="players.length > 0" class="player-list">
      <li v-for="(player, index) in players" :key="index" class="player-item">
        <div>
          <span class="player-name">{{ player.name }}</span>
          <span class="player-stats">
            {{ getPlayerOvertimeCount(player.name) }} 回選択
          </span>
        </div>
        <button
          class="btn btn-danger btn-small"
          @click="$emit('remove-player', index)"
        >
          ✕
        </button>
      </li>
    </ul>

    <div v-else class="empty-state">
      <div class="empty-state-icon">◆</div>
      <p>まだプレイヤーがいません。名前を追加してください！</p>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'

const props = defineProps({
  players: Array,
  history: Array
})

const emit = defineEmits(['add-player', 'remove-player'])

const newPlayerName = ref('')

const handleAddPlayer = () => {
  const name = newPlayerName.value.trim()
  if (name) {
    emit('add-player', name)
    newPlayerName.value = ''
  }
}

const getPlayerOvertimeCount = (playerName) => {
  return props.history.filter(h => h.name === playerName).length
}
</script>

<style scoped>
.player-input {
  display: flex;
  gap: 12px;
  margin-bottom: 20px;
}

.player-input input {
  flex: 1;
  padding: 14px 18px;
  border: 1px solid rgba(218, 165, 32, 0.15);
  background: rgba(255, 255, 255, 0.03);
  backdrop-filter: blur(10px);
  border-radius: 10px;
  font-size: 0.95em;
  color: rgba(255, 248, 220, 0.9);
  transition: all 0.3s ease;
  font-family: 'Inter', sans-serif;
  /* Touch-friendly */
  -webkit-tap-highlight-color: transparent;
  min-height: 44px;
}

.player-input input::placeholder {
  color: rgba(255, 248, 220, 0.3);
}

.player-input input:focus {
  outline: none;
  border-color: rgba(218, 165, 32, 0.4);
  background: rgba(255, 255, 255, 0.05);
  box-shadow: 0 0 15px rgba(218, 165, 32, 0.1);
}

.player-list {
  list-style: none;
  margin-top: 20px;
}

.player-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 14px 18px;
  background: rgba(255, 255, 255, 0.02);
  margin-bottom: 8px;
  border-radius: 10px;
  border-left: 2px solid rgba(218, 165, 32, 0.4);
  transition: all 0.3s ease;
  border: 1px solid rgba(218, 165, 32, 0.08);
  border-left: 2px solid rgba(218, 165, 32, 0.4);
}

.player-item:hover {
  background: rgba(255, 255, 255, 0.05);
  transform: translateX(3px);
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
}

.player-name {
  font-weight: 500;
  color: rgba(255, 248, 220, 0.9);
  font-size: 1em;
  letter-spacing: 0.5px;
}

.player-stats {
  font-size: 0.8em;
  color: rgba(218, 165, 32, 0.5);
  margin-left: 10px;
  font-weight: 400;
}

.btn-small {
  padding: 6px 14px;
  background: rgba(180, 100, 100, 0.3);
  border: 1px solid rgba(180, 100, 100, 0.4);
  color: rgba(255, 200, 200, 0.8);
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 0.85em;
}

.btn-small:hover {
  background: rgba(180, 100, 100, 0.5);
}

.empty-state-icon {
  color: rgba(218, 165, 32, 0.3);
  font-size: 2em;
  margin-bottom: 10px;
}

@media (max-width: 768px) {
  .player-input input {
    padding: 12px 16px;
    font-size: 0.9em;
  }
  
  .player-item {
    padding: 12px 16px;
  }
  
  .player-name {
    font-size: 0.95em;
  }
  
  .player-stats {
    font-size: 0.75em;
  }
}

@media (max-width: 480px) {
  .player-input {
    gap: 8px;
  }
  
  .player-input input {
    padding: 10px 14px;
    font-size: 0.85em;
  }
  
  .player-item {
    padding: 10px 14px;
    margin-bottom: 6px;
  }
  
  .player-name {
    font-size: 0.9em;
  }
  
  .player-stats {
    font-size: 0.7em;
    margin-left: 6px;
  }
  
  .btn-small {
    padding: 5px 12px;
    font-size: 0.8em;
  }
}
</style>
