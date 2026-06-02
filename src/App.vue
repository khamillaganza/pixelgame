<template>
  <div class="app">

    <GameHUD
      :score="score"
      :health="health"
      :timer="timer"
      :difficulty="difficulty"
      :highScore="highScore"
    />

    <GameBoard
      :player="player"
      :hazards="hazards"
      @move-player="movePlayer"
    />

    <GameOver
      v-if="isGameOver"
      :score="score"
      :highScore="highScore"
      @restart="restartGame"
    />

  </div>
</template>

<script setup>
import { ref, watch, onMounted, onUnmounted } from 'vue'

import GameHUD from './components/GameHUD.vue'
import GameBoard from './components/GameBoard.vue'
import GameOver from './components/GameOver.vue'

const score = ref(0)
const health = ref(100)
const timer = ref(0)
const difficulty = ref(1)
const highScore = ref(0)
const isGameOver = ref(false)

const player = ref({
  x: 200,
  y: 350
})

const hazards = ref([])
let gameLoop = null
let scoreTimer = null
let nextSpawnAt = 0

function getSpawnDelay() {
  return Math.max(460, 1100 - difficulty.value * 100 + Math.random() * 240)
}

function createHazard() {
  const size = 18 + Math.random() * 14
  return {
    id: Date.now() + Math.random(),
    x: Math.random() * (400 - size),
    y: -size,
    speed: 1.2 + difficulty.value * 0.35 + Math.random() * 0.8,
    size,
    color: Math.random() < 0.6 ? '#ff4d4d' : '#ff9f43'
  }
}

function spawnHazard() {
  if (hazards.value.length >= 10) return
  hazards.value.push(createHazard())
}

function updateHazards() {
  hazards.value.forEach(hazard => {
    hazard.y += hazard.speed

    const hitX = Math.abs(hazard.x + hazard.size / 2 - player.value.x) < 15 + hazard.size / 2
    const hitY = Math.abs(hazard.y + hazard.size / 2 - player.value.y) < 15 + hazard.size / 2

    if (hitX && hitY) {
      health.value = Math.max(0, health.value - 10)
      hazard.y = 420
    }
  })

  hazards.value = hazards.value.filter(hazard => hazard.y < 420)
}

function movePlayer(direction) {
  if (direction === 'left') player.value.x = Math.max(15, player.value.x - 24)
  if (direction === 'right') player.value.x = Math.min(385, player.value.x + 24)
  if (direction === 'up') player.value.y = Math.max(15, player.value.y - 24)
  if (direction === 'down') player.value.y = Math.min(385, player.value.y + 24)
}

function startGame() {
  clearInterval(gameLoop)
  clearInterval(scoreTimer)

  nextSpawnAt = performance.now() + getSpawnDelay()

  gameLoop = setInterval(() => {
    const now = performance.now()
    if (now >= nextSpawnAt) {
      spawnHazard()
      nextSpawnAt = now + getSpawnDelay()
    }

    updateHazards()

    if (health.value <= 0) {
      gameOver()
    }
  }, 33)

  scoreTimer = setInterval(() => {
    score.value++
    timer.value++
  }, 1000)
}

function gameOver() {
  clearInterval(gameLoop)
  clearInterval(scoreTimer)
  isGameOver.value = true

  if (score.value > highScore.value) {
    highScore.value = score.value
  }
}

function restartGame() {
  score.value = 0
  health.value = 100
  timer.value = 0
  difficulty.value = 1
  hazards.value = []
  player.value = { x: 200, y: 350 }
  isGameOver.value = false

  startGame()
}

watch(score, (newScore, oldScore) => {
  if (newScore > 0 && newScore % 10 === 0 && newScore !== oldScore) {
    difficulty.value++
  }
})

onMounted(() => {
  startGame()
})

onUnmounted(() => {
  clearInterval(gameLoop)
  clearInterval(scoreTimer)
})
</script>

<style lang="scss">
$background: #0d1117;
$panel: #161b22;
$accent: #00ff88;
$text: #e6edf3;

body {
  margin: 0;
  font-family: Inter, system-ui, sans-serif;
  background: radial-gradient(circle at top, #16202c 0%, #0d1117 55%, #04060a 100%);
}

@mixin glow-border {
  box-shadow: 0 0 18px rgba(#00ff88, 0.45);
}

.app {
  min-height: 100vh;
  color: $text;
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 24px 16px;

  > * {
    width: 100%;
    max-width: 440px;
  }
}
</style>