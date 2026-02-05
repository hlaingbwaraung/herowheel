<template>
  <div class="card">
    <h2>履歴</h2>
    
    <button
      v-if="history.length > 0"
      class="btn btn-secondary"
      @click="$emit('clear-history')"
      style="margin-bottom: 15px;"
    >
      履歴をクリア
    </button>

    <div v-if="history.length > 0" class="history-list">
      <div
        v-for="(item, index) in reversedHistory"
        :key="index"
        class="history-item"
      >
        <div>
          <strong>{{ item.name }}</strong>
          <div class="history-date">{{ formatDate(item.date) }}</div>
        </div>
        <div class="history-badge">◆</div>
      </div>
    </div>

    <div v-else class="empty-state">
      <div class="empty-state-icon">◆</div>
      <p>まだ履歴がありません。回転を始めましょう！</p>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  history: Array
})

defineEmits(['clear-history'])

const reversedHistory = computed(() => {
  return [...props.history].reverse()
})

const formatDate = (dateString) => {
  const date = new Date(dateString)
  return date.toLocaleString('ja-JP', { 
    year: 'numeric', 
    month: '2-digit', 
    day: '2-digit', 
    hour: '2-digit', 
    minute: '2-digit',
    second: '2-digit'
  })
}
</script>

<style scoped>
.history-list {
  max-height: 280px;
  overflow-y: auto;
  padding-right: 5px;
}

.history-list::-webkit-scrollbar {
  width: 5px;
}

.history-list::-webkit-scrollbar-track {
  background: rgba(255, 255, 255, 0.03);
  border-radius: 10px;
}

.history-list::-webkit-scrollbar-thumb {
  background: rgba(218, 165, 32, 0.2);
  border-radius: 10px;
}

.history-list::-webkit-scrollbar-thumb:hover {
  background: rgba(218, 165, 32, 0.35);
}

.history-item {
  padding: 14px 18px;
  background: rgba(255, 255, 255, 0.02);
  margin-bottom: 8px;
  border-radius: 10px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  border: 1px solid rgba(218, 165, 32, 0.08);
  transition: all 0.3s ease;
}

.history-item:hover {
  background: rgba(255, 255, 255, 0.05);
  transform: translateX(3px);
}

.history-item strong {
  color: rgba(218, 165, 32, 0.8);
  font-size: 1em;
  font-weight: 500;
}

.history-date {
  font-size: 0.8em;
  color: rgba(255, 248, 220, 0.35);
  margin-top: 4px;
}

.history-badge {
  color: rgba(218, 165, 32, 0.4);
  font-size: 0.9em;
}

.btn-secondary {
  background: rgba(218, 165, 32, 0.1);
  border: 1px solid rgba(218, 165, 32, 0.2);
  color: rgba(218, 165, 32, 0.7);
  padding: 10px 20px;
  border-radius: 8px;
  cursor: pointer;
  transition: all 0.3s ease;
  font-size: 0.9em;
}

.btn-secondary:hover {
  background: rgba(218, 165, 32, 0.2);
}

.empty-state-icon {
  color: rgba(218, 165, 32, 0.3);
  font-size: 2em;
  margin-bottom: 10px;
}

@media (max-width: 768px) {
  .history-list {
    max-height: 250px;
  }
  
  .history-item {
    padding: 12px 16px;
  }
  
  .history-item strong {
    font-size: 0.95em;
  }
  
  .history-date {
    font-size: 0.75em;
  }
  
  .btn-secondary {
    font-size: 0.85em;
    padding: 9px 18px;
  }
}

@media (max-width: 480px) {
  .history-list {
    max-height: 220px;
  }
  
  .history-item {
    padding: 10px 14px;
    margin-bottom: 6px;
  }
  
  .history-item strong {
    font-size: 0.9em;
  }
  
  .history-date {
    font-size: 0.7em;
    margin-top: 3px;
  }
  
  .history-badge {
    font-size: 0.8em;
  }
  
  .btn-secondary {
    font-size: 0.8em;
    padding: 8px 16px;
  }
}
</style>
