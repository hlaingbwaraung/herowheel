<template>
  <div class="card">
    <h2>統計</h2>
    
    <div v-if="statistics.length > 0" class="stats-grid">
      <div v-for="stat in statistics" :key="stat.name" class="stat-card">
        <div class="stat-name">{{ stat.name }}</div>
        <div class="stat-count">{{ stat.count }}</div>
        <div class="stat-label">回選択</div>
      </div>
    </div>
    
    <div v-else class="empty-state">
      <div class="empty-state-icon">◆</div>
      <p>まだデータがありません。ルーレットを回して統計を見てください！</p>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue'

const props = defineProps({
  history: Array
})

const statistics = computed(() => {
  const stats = {}
  props.history.forEach(item => {
    stats[item.name] = (stats[item.name] || 0) + 1
  })

  return Object.entries(stats)
    .map(([name, count]) => ({ name, count }))
    .sort((a, b) => b.count - a.count)
})
</script>

<style scoped>
.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));
  gap: 12px;
  margin-top: 20px;
}

.stat-card {
  background: rgba(255, 255, 255, 0.02);
  backdrop-filter: blur(10px);
  padding: 18px;
  border-radius: 10px;
  text-align: center;
  border: 1px solid rgba(218, 165, 32, 0.1);
  transition: all 0.3s ease;
}

.stat-card:hover {
  background: rgba(255, 255, 255, 0.05);
  transform: translateY(-2px);
  box-shadow: 0 6px 15px rgba(0, 0, 0, 0.2);
}

.stat-name {
  font-weight: 500;
  color: rgba(255, 248, 220, 0.8);
  margin-bottom: 8px;
  font-size: 0.95em;
}

.stat-count {
  font-size: 2.2em;
  background: linear-gradient(135deg, #daa520 0%, #b8860b 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
  font-weight: 700;
  font-family: 'Playfair Display', serif;
}

.stat-label {
  font-size: 0.75em;
  color: rgba(218, 165, 32, 0.4);
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-top: 4px;
}

.empty-state-icon {
  color: rgba(218, 165, 32, 0.3);
  font-size: 2em;
  margin-bottom: 10px;
}

@media (max-width: 768px) {
  .stats-grid {
    grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
    gap: 10px;
  }
  
  .stat-card {
    padding: 15px;
  }
  
  .stat-name {
    font-size: 0.9em;
  }
  
  .stat-count {
    font-size: 2em;
  }
}

@media (max-width: 480px) {
  .stats-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: 8px;
  }
  
  .stat-card {
    padding: 12px;
  }
  
  .stat-name {
    font-size: 0.85em;
    margin-bottom: 6px;
  }
  
  .stat-count {
    font-size: 1.8em;
  }
  
  .stat-label {
    font-size: 0.7em;
    margin-top: 3px;
  }
}
</style>
