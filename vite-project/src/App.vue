<script setup>
import { ref, reactive, onUnmounted, watch } from 'vue';
import GameHUD from './components/GameHUD.vue';
import GameBoard from './components/GameBoard.vue';
import GameOver from './components/GameOver.vue';

// 1. Reactive State
const score = ref(0);
const health = ref(100);
const isGameOver = ref(false);
const highScore = ref(localStorage.getItem('pixel_highscore') || 0); // Bonus Mark feature!
const hazards = reactive([]);
const spawnRate = ref(1500); // Start by spawning a hazard every 1.5 seconds

let gameTicker = null;
let hazardSpawner = null;

// 2. Start / Restart Game Logic
const startGame = () => {
  score.value = 0;
  health.value = 100;
  isGameOver.value = false;
  hazards.length = 0; // Clear previous hazards
  spawnRate.value = 1500;

  // Primary Game Ticker (Increments score every second)
  gameTicker = setInterval(() => {
    score.value++;
  }, 1000);

  // Hazard Spawner Loop
  startSpawner();
};

const startSpawner = () => {
  if (hazardSpawner) clearInterval(hazardSpawner);
  
  hazardSpawner = setInterval(() => {
    // Generate a random hazard configuration
    hazards.push({
      id: Date.now() + Math.random(),
      x: Math.random() * 400, // Assuming a 400px wide board
      y: -20,                 // Start just off-screen
      speed: 2 + Math.random() * 3, // Random speed variety
      size: 15 + Math.random() * 15
    });
  }, spawnRate.value);
};

// 3. Difficulty Scaling (Watch score to scale up speed/spawn rates)
watch(score, (newScore) => {
  if (newScore > 0 && newScore % 10 === 0) {
    // Make it harder: decrease spawn interval by 150ms (minimum 400ms)
    spawnRate.value = Math.max(400, spawnRate.value - 150);
    startSpawner(); 
  }
});

// 4. Collision & Health Check (Called from GameBoard loop or a local animation frame)
const handlePlayerHit = (damage) => {
  health.value = Math.max(0, health.value - damage);
  if (health.value <= 0) {
    endGame();
  }
};

const endGame = () => {
  isGameOver.value = true;
  clearInterval(gameTicker);
  clearInterval(hazardSpawner);
  
  if (score.value > highScore.value) {
    highScore.value = score.value;
    localStorage.setItem('pixel_highscore', score.value);
  }
};

// Clean up loops on unmount to prevent memory leaks
onUnmounted(() => {
  clearInterval(gameTicker);
  clearInterval(hazardSpawner);
});

// Auto-start game on mount
startGame();
</script>

<template>
  <div class="game-container">
    <GameHUD :score="score" :health="health" :highScore="highScore" />
    
    <GameBoard 
      :hazards="hazards" 
      @hit="handlePlayerHit" 
      :isGameOver="isGameOver"
    />
    
    <GameOver 
      v-if="isGameOver" 
      :finalScore="score" 
      @restart="startGame" 
    />
  </div>
</template>

<style lang="scss">
// Write your global setups or wrappers here
.game-container {
  position: relative;
  width: 100vw;
  height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  background-color: #1a1a1a;
  color: #fff;
  font-family: 'Courier New', Courier, monospace;
}
</style>