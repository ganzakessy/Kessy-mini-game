<script setup>
import { onMounted, ref, watch, onUnmounted } from 'vue';

const props = defineProps({
  hazards: {
    type: Array,
    required: true
  },
  isGameOver: {
    type: Boolean,
    required: true
  }
});

const emit = defineEmits(['hit']);

const canvasRef = ref(null);
const playerX = ref(200); // Center point of a 400px wide board
const playerY = 350;       // Lock player near bottom of board
const playerRadius = 12;

let animationId = null;

// Track the mouse position inside the canvas area
const handleMouseMove = (event) => {
  if (props.isGameOver || !canvasRef.value) return;
  const rect = canvasRef.value.getBoundingClientRect();
  const relativeX = event.clientX - rect.left;
  
  // Keep the player bound strictly within horizontal arena borders
  playerX.value = Math.max(playerRadius, Math.min(400 - playerRadius, relativeX));
};

// Canvas Engine loop
const updateCanvas = () => {
  if (!canvasRef.value) return;
  const canvas = canvasRef.value;
  const ctx = canvas.getContext('2d');

  // 1. Clear previous canvas frames
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  // 2. Render Player (A bright cyan neon orb)
  ctx.beginPath();
  ctx.arc(playerX.value, playerY, playerRadius, 0, Math.PI * 2);
  ctx.fillStyle = '#00ffff';
  ctx.shadowBlur = 15;
  ctx.shadowColor = '#00ffff';
  ctx.fill();
  ctx.closePath();

  // Reset shadows so they don't leak onto obstacles
  ctx.shadowBlur = 0; 

  // 3. Render Hazards & Calculate Collisions
  for (let i = props.hazards.length - 1; i >= 0; i--) {
    const h = props.hazards[i];
    
    // Update individual y positions downward based on its unique speed
    if (!props.isGameOver) {
      h.y += h.speed;
    }

    // Render Hazard (Fallen red block meteorites)
    ctx.fillStyle = '#ff3333';
    ctx.fillRect(h.x, h.y, h.size, h.size);

    // Collision Check: Simplified Circle-to-Square bounding distance
    const closestX = Math.max(h.x, Math.min(playerX.value, h.x + h.size));
    const closestY = Math.max(h.y, Math.min(playerY, h.y + h.size));
    
    const distanceX = playerX.value - closestX;
    const distanceY = playerY - closestY;
    const distanceSquared = (distanceX * distanceX) + (distanceY * distanceY);

    if (distanceSquared < (playerRadius * playerRadius)) {
      emit('hit', 15);               // Alert App.vue to deduct 15 hitpoints
      props.hazards.splice(i, 1);    // Remove hazard from state array immediately on contact
      continue;
    }

    // Performance Cleanup: Prune obstacles that drift out of frame bounds
    if (h.y > canvas.height) {
      props.hazards.splice(i, 1);
    }
  }

  // Request next continuous redraw sequence
  animationId = requestAnimationFrame(updateCanvas);
};

onMounted(() => {
  updateCanvas();
});

onUnmounted(() => {
  cancelAnimationFrame(animationId);
});
</script>

<template>
  <div class="board-wrapper">
    <canvas 
      ref="canvasRef" 
      width="400" 
      height="400" 
      @mousemove="handleMouseMove"
      class="game-canvas"
    ></canvas>
  </div>
</template>

<style lang="scss" scoped>
.board-wrapper {
  margin: 20px 0;
  cursor: crosshair;
}

.game-canvas {
  background: #1e1e24;
  border: 3px solid #333;
  border-radius: 8px;
  display: block;
}
</style>