<template>
  <div class="player-panel">
    <div class="panel-header">
      <h2 class="character-name">{{ name }}</h2>
      <span class="character-role">{{ role }}</span>
    </div>
    
    <div class="hp-section">
      <div class="hp-text">{{ hp }} / {{ maxHp }} PV</div>
      <div class="hp-bar-container">
        <div 
          class="hp-bar" 
          :style="{ width: hpPercentage + '%', backgroundColor: hpColor }"
        ></div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'PlayerPanel',
  props: {
    name: {
      type: String,
      required: true
    },
    role: {
      type: String,
      required: true
    },
    hp: {
      type: Number,
      required: true
    },
    maxHp: {
      type: Number,
      required: true
    }
  },
  computed: {
    hpPercentage() {
      return (this.hp / this.maxHp) * 100
    },
    hpColor() {
      const percentage = this.hpPercentage
      if (percentage > 60) return '#2d8659'
      if (percentage > 30) return '#d4af37'
      return '#c41e3a'
    }
  }
}
</script>

<style scoped>
.player-panel {
  background: linear-gradient(145deg, rgba(61, 50, 38, 0.7), rgba(45, 36, 25, 0.7));
  border: 2px solid rgba(212, 175, 55, 0.5);
  border-radius: 12px;
  padding: 18px 20px;
  box-shadow: 
    0 8px 24px rgba(0, 0, 0, 0.3),
    inset 0 1px 0 rgba(255, 255, 255, 0.1);
  position: relative;
  overflow: hidden;
  flex: 1;
}

.player-panel::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: radial-gradient(circle at 50% 0%, rgba(212, 175, 55, 0.1), transparent 70%);
  pointer-events: none;
}

.panel-header {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 4px;
  margin-bottom: 14px;
  position: relative;
  z-index: 1;
}

.character-name {
  font-family: 'Cinzel', serif;
  font-size: 1.6rem;
  font-weight: 800;
  color: #d4af37;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.5);
  letter-spacing: 1px;
  text-align: center;
}

.character-role {
  font-size: 0.85rem;
  color: #b8a88a;
  font-style: italic;
  font-weight: 600;
  text-align: center;
}

.hp-section {
  position: relative;
  z-index: 1;
}

.hp-text {
  font-size: 1.2rem;
  font-weight: 600;
  color: #f5f1e8;
  margin-bottom: 8px;
  text-align: center;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.5);
}

.hp-bar-container {
  width: 100%;
  height: 20px;
  background: rgba(26, 20, 16, 0.7);
  border: 2px solid rgba(212, 175, 55, 0.4);
  border-radius: 10px;
  overflow: hidden;
  box-shadow: inset 0 2px 8px rgba(0, 0, 0, 0.5);
  position: relative;
}

.hp-bar {
  height: 100%;
  transition: width 0.5s ease, background-color 0.3s ease;
  border-radius: 8px;
  box-shadow: 
    0 0 12px rgba(255, 255, 255, 0.3),
    inset 0 1px 0 rgba(255, 255, 255, 0.3);
  position: relative;
}

.hp-bar::after {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 50%;
  background: linear-gradient(to bottom, rgba(255, 255, 255, 0.3), transparent);
  border-radius: 8px 8px 0 0;
}
</style>