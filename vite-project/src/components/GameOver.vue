<script setup>
defineProps({
  finalScore: {
    type: Number,
    required: true
  }
});

defineEmits(['restart']);
</script>

<template>
  <div class="game-over-overlay">
    <div class="modal-card">
      <h1 class="title">GAME OVER</h1>
      <p class="subtitle">You managed to survive for</p>
      <div class="score-display">{{ finalScore }} seconds</div>
      
      <button class="restart-btn" @click="$emit('restart')">
        PLAY AGAIN
      </button>
    </div>
  </div>
</template>

<style lang="scss" scoped>
$neon-magenta: #ff00ff;
$dark-overlay: rgba(0, 0, 0, 0.85);

@mixin pulse-animation {
  @keyframes pulsing {
    0% { transform: scale(1); box-shadow: 0 0 10px $neon-magenta; }
    50% { transform: scale(1.03); box-shadow: 0 0 25px $neon-magenta; }
    100% { transform: scale(1); box-shadow: 0 0 10px $neon-magenta; }
  }
  animation: pulsing 2s infinite ease-in-out;
}

.game-over-overlay {
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background: $dark-overlay;
  display: flex;
  justify-content: center;
  align-items: center;
  z-index: 10;
  backdrop-filter: blur(4px);

  .modal-card {
    background: #111;
    border: 3px solid $neon-magenta;
    border-radius: 12px;
    padding: 40px;
    text-align: center;
    max-width: 340px;
    width: 90%;
    box-shadow: 0 0 20px rgba(255, 0, 255, 0.3);

    .title {
      color: #ff3333;
      font-size: 2.2rem;
      margin: 0 0 10px 0;
      letter-spacing: 2px;
    }

    .subtitle {
      color: #aaa;
      margin: 0;
      font-size: 1rem;
    }

    .score-display {
      font-size: 1.6rem;
      color: #fff;
      font-weight: bold;
      margin: 15px 0 30px 0;
    }

    .restart-btn {
      background: transparent;
      color: $neon-magenta;
      border: 2px solid $neon-magenta;
      padding: 12px 28px;
      font-size: 1.1rem;
      font-family: inherit;
      font-weight: bold;
      cursor: pointer;
      border-radius: 6px;
      transition: all 0.2s ease;
      @include pulse-animation;

      &:hover {
        background: $neon-magenta;
        color: #000;
        animation: none; // Lock sizing state on pointer hover
        box-shadow: 0 0 20px $neon-magenta;
      }
    }
  }
}
</style>