<script setup>
defineProps({
  score: {
    type: Number,
    required: true
  },
  health: {
    type: Number,
    required: true
  },
  highScore: {
    type: Number,
    required: true
  }
});
</script>

<template>
  <header class="game-hud">
    <div class="stat-group">
      <span class="label">SCORE:</span>
      <span class="value score-val">{{ score }}</span>
    </div>

    <div class="stat-group health-group">
      <span class="label">HP:</span>
      <div class="health-bar-container">
        <div class="health-fill" :style="{ width: health + '%' }"></div>
      </div>
      <span class="value hp-text">{{ health }}%</span>
    </div>

    <div class="stat-group">
      <span class="label">BEST:</span>
      <span class="value high-val">{{ highScore }}</span>
    </div>
  </header>
</template>

<style lang="scss" scoped>
$primary-green: #39ff14;
$danger-red: #ff3333;
$hud-bg: rgba(0, 0, 0, 0.6);

@mixin neon-glow($color) {
  border: 2px solid $color;
  box-shadow: 0 0 8px $color, inset 0 0 4px $color;
}

.game-hud {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
  max-width: 600px;
  padding: 15px 20px;
  margin-top: 10px;
  background: $hud-bg;
  border-radius: 6px;
  @include neon-glow(#444);

  .stat-group {
    display: flex;
    align-items: center;
    gap: 10px;

    .label {
      color: #888;
      font-weight: bold;
    }

    .value {
      font-size: 1.2rem;
      font-weight: bold;
      
      &.score-val { color: #fff; }
      &.high-val { color: #ff00ff; } // Neon pink for best score
    }
  }

  .health-group {
    flex-grow: 0.5;
    justify-content: center;

    .health-bar-container {
      width: 120px;
      height: 16px;
      background: #222;
      border-radius: 3px;
      overflow: hidden;
      @include neon-glow($danger-red);

      .health-fill {
        height: 100%;
        background-color: $primary-green;
        transition: width 0.1s linear;
      }
    }
    
    .hp-text {
      font-size: 0.9rem;
      min-width: 40px;
    }
  }
}
</style>