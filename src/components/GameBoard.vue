<template>
  <div
    class="board"
    tabindex="0"
    @keydown.prevent="handleKey"
    @click="focusBoard"
    ref="board"
    role="application"
    aria-label="Pixel Survivor game board"
  >
    <svg width="400" height="400">
      <rect
        x="0"
        y="0"
        width="400"
        height="400"
        rx="20"
        fill="#0b121d"
      />

      <circle
        :cx="player.x"
        :cy="player.y"
        r="15"
        fill="#36d6ff"
        stroke="#8ef0ff"
        stroke-width="2"
      />

      <rect
        v-for="hazard in hazards"
        :key="hazard.id"
        :x="hazard.x"
        :y="hazard.y"
        :width="hazard.size"
        :height="hazard.size"
        :fill="hazard.color"
        rx="4"
      />
    </svg>

    <p class="hint">Click board and press arrow keys to dodge the falling blocks.</p>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'

defineProps([
  'player',
  'hazards'
])

const emit = defineEmits([
  'move-player'
])

const board = ref(null)

function focusBoard() {
  board.value?.focus()
}

onMounted(() => {
  board.value?.focus()
})

function handleKey(event) {
  if (event.key === 'ArrowLeft') emit('move-player', 'left')
  if (event.key === 'ArrowRight') emit('move-player', 'right')
  if (event.key === 'ArrowUp') emit('move-player', 'up')
  if (event.key === 'ArrowDown') emit('move-player', 'down')
}
</script>

<style scoped lang="scss">

.board {
  margin-top: 24px;
  border: 2px solid rgba(255, 255, 255, 0.15);
  border-radius: 26px;
  background: linear-gradient(180deg, rgba(0, 0, 0, 0.22), rgba(10, 15, 26, 0.85));
  box-shadow: 0 24px 60px rgba(0, 0, 0, 0.4);
  outline: none;
  padding: 12px;
}

.hint {
  margin: 14px 0 0;
  font-size: 0.95rem;
  color: rgba(255, 255, 255, 0.72);
  text-align: center;
}

svg {
  display: block;
  margin: 0 auto;
  border-radius: 18px;
}
</style>