<template>
  <div class="card">
    <h2>設定</h2>

    <div class="settings">
      <div class="setting-item">
        <label class="checkbox-label">
          <input type="checkbox" :checked="fairnessMode" @change="updateFairnessMode" />
          公平性保護モード
        </label>
        <small class="setting-description">
          最近選ばれた場合は確率を下げる
        </small>
      </div>

      <div class="setting-item">
        <label class="checkbox-label">
          <input type="checkbox" :checked="soundEnabled" @change="updateSoundEnabled" />
          サウンドエフェクト
        </label>
      </div>
    </div>
  </div>
</template>

<script setup>
const props = defineProps({
  fairnessMode: Boolean,
  soundEnabled: Boolean
})

const emit = defineEmits(['update:fairnessMode', 'update:soundEnabled'])
const updateFairnessMode = (e) => {
  emit('update:fairnessMode', e.target.checked)
}

const updateSoundEnabled = (e) => {
  emit('update:soundEnabled', e.target.checked)
}
</script>

<style scoped>
.settings {
  margin-top: 20px;
}

.setting-item {
  margin-bottom: 18px;
}

.setting-item label {
  display: block;
  margin-bottom: 8px;
  font-weight: 500;
  color: rgba(255, 248, 220, 0.7);
  font-size: 0.9em;
  letter-spacing: 0.5px;
}

.checkbox-label {
  display: flex;
  align-items: center;
  cursor: pointer;
  user-select: none;
  color: rgba(255, 248, 220, 0.7);
  transition: color 0.3s ease;
  font-weight: 400;
}

.checkbox-label:hover {
  color: rgba(218, 165, 32, 0.8);
}

.checkbox-label input {
  margin-right: 12px;
  width: 18px;
  height: 18px;
  cursor: pointer;
  accent-color: #b8860b;
}

.setting-description {
  color: rgba(218, 165, 32, 0.4);
  display: block;
  margin-top: 6px;
  margin-left: 30px;
  font-size: 0.85em;
}

@media (max-width: 768px) {
  .settings {
    margin-top: 16px;
  }
  
  .setting-item {
    margin-bottom: 16px;
  }
  
  .setting-item label {
    font-size: 0.85em;
  }
  
  .checkbox-label {
    font-size: 0.9em;
  }
  
  .checkbox-label input {
    width: 16px;
    height: 16px;
  }
  
  .setting-description {
    font-size: 0.8em;
    margin-left: 28px;
  }
}

@media (max-width: 480px) {
  .settings {
    margin-top: 14px;
  }
  
  .setting-item {
    margin-bottom: 14px;
  }
  
  .setting-item label {
    font-size: 0.8em;
    margin-bottom: 6px;
  }
  
  .checkbox-label {
    font-size: 0.85em;
  }
  
  .checkbox-label input {
    width: 15px;
    height: 15px;
    margin-right: 10px;
  }
  
  .setting-description {
    font-size: 0.75em;
    margin-left: 25px;
    margin-top: 4px;
  }
}
</style>
