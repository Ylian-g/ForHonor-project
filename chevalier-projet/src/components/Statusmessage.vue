<template>
  <div class="status-message">
    <div class="message-icon">📜</div>
    <p class="message-text">{{ message }}</p>
  </div>
</template>

<script>
export default {
  name: 'StatusMessage',
  props: {
    message: {
      type: String,
      required: true
    }
  }
}
</script>

<style scoped>
.status-message {
  background: linear-gradient(145deg, rgba(61, 50, 38, 0.8), rgba(45, 36, 25, 0.8));
  border: 2px solid rgba(212, 175, 55, 0.6);
  border-radius: 12px;
  padding: 14px 18px;
  box-shadow: 
    0 8px 24px rgba(0, 0, 0, 0.3),
    inset 0 1px 0 rgba(212, 175, 55, 0.2);
  display: flex;
  align-items: flex-start;
  gap: 12px;
  min-height: 65px;
  position: relative;
  overflow: hidden;
  flex: 1;
}

.status-message::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: radial-gradient(circle at 10% 20%, rgba(212, 175, 55, 0.1), transparent 50%);
  pointer-events: none;
}

.message-icon {
  font-size: 2rem;
  filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.5));
  flex-shrink: 0;
  position: relative;
  z-index: 1;
}

.message-text {
  font-size: 1rem;
  line-height: 1.5;
  color: #f5f1e8;
  font-weight: 400;
  white-space: pre-line;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.5);
  position: relative;
  z-index: 1;
}

@media (max-width: 768px) {
  .status-message {
    padding: 16px;
    gap: 10px;
  }

  .message-icon {
    font-size: 1.6rem;
  }

  .message-text {
    font-size: 0.9rem;
  }
}
</style>