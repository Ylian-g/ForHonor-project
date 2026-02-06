<template>
  <div class="actions-container">
    <h3 class="actions-title">Actions du tour</h3>
    <p class="actions-hint">Choisi une attaque </p>  
    <div class="buttons-grid">
      <button 
        class="action-button light-attack"
        :disabled="isDisabled"
        @click="$emit('attack-light')"
      >
        <span class="button-icon">⚔️</span>
        <span class="button-label">Attaque légère</span>
      </button>
      <button 
        class="action-button heavy-attack"
        :disabled="isDisabled"
        @click="$emit('attack-heavy')"
      >
        <span class="button-icon">💥</span>
        <span class="button-label">Attaque lourde</span>
      </button>

      <button 
        class="action-button heal"
        :disabled="isDisabled"
        @click="$emit('heal')"
      >
        <span class="button-icon">❤️</span>
        <span class="button-label">Soin</span>
      </button>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ActionButtons',
  props: {
    isDisabled: {
      type: Boolean,
      default: false
    }
  },
  emits: ['attack-light', 'attack-heavy', 'heal']
}
</script>

<style scoped>
.actions-container {
  background: linear-gradient(145deg, rgba(61, 50, 38, 0.6), rgba(45, 36, 25, 0.6));
  border: 2px solid rgba(212, 175, 55, 0.4);
  border-radius: 12px;
  padding: 16px 20px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.3);
  flex: 1;
}

.actions-title {
  font-family: 'Cinzel', serif;
  font-size: 1.3rem;
  font-weight: 800;
  color: #d4af37;
  text-align: center;
  margin-bottom: 5px;
  letter-spacing: 1px;
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.5);
}

.actions-hint {
  text-align: center;
  color: #b8a88a;
  font-size: 0.85rem;
  margin-bottom: 14px;
  font-style: italic;
}

.buttons-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
}

.action-button {
  background: linear-gradient(145deg, rgba(45, 36, 25, 0.9), rgba(29, 20, 16, 0.9));
  border: 2px solid rgba(212, 175, 55, 0.5);
  color: #f5f1e8;
  padding: 14px 12px;
  border-radius: 10px;
  font-family: 'Crimson Text', serif;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 6px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
  position: relative;
  overflow: hidden;
}

.action-button::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: linear-gradient(145deg, transparent, rgba(255, 255, 255, 0.05));
  opacity: 0;
  transition: opacity 0.3s ease;
}

.action-button:hover:not(:disabled)::before {
  opacity: 1;
}

.action-button:hover:not(:disabled) {
  transform: translateY(-3px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.4);
}

.action-button:active:not(:disabled) {
  transform: translateY(-1px);
}

.action-button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  filter: grayscale(0.5);
}

.light-attack:hover:not(:disabled) {
  border-color: #2d8659;
  box-shadow: 0 8px 20px rgba(45, 134, 89, 0.3);
}

.heavy-attack:hover:not(:disabled) {
  border-color: #c41e3a;
  box-shadow: 0 8px 20px rgba(196, 30, 58, 0.3);
}

.heal:hover:not(:disabled) {
  border-color: #4a7ba7;
  box-shadow: 0 8px 20px rgba(74, 123, 167, 0.3);
}

.button-icon {
  font-size: 1.8rem;
  display: block;
  filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.5));
}

.button-label {
  display: block;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.5);
  font-size: 0.95rem;
  text-align: center;
}

@media (max-width: 768px) {
  .buttons-grid {
    grid-template-columns: 1fr;
    gap: 10px;
  }

  .action-button {
    padding: 12px 10px;
  }
}
</style>