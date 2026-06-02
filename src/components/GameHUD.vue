<template>

<div class="hud">

  <h1>Pixel Survivor</h1>

  <div class="hud-grid">
    <div class="hud-card">
      <span class="label">Score</span>
      <strong>{{ score }}</strong>
    </div>
    <div class="hud-card">
      <span class="label">Time</span>
      <strong>{{ timer }}s</strong>
    </div>
    <div class="hud-card">
      <span class="label">Level</span>
      <strong>{{ difficulty }}</strong>
    </div>
    <div class="hud-card">
      <span class="label">Best</span>
      <strong>{{ highScore }}</strong>
    </div>
  </div>

  <div class="health-row">
    <span>Health</span>
    <div class="health-bar">
      <div class="health-fill" :style="{ width: health + '%' }"></div>
    </div>
    <strong>{{ health }}%</strong>
  </div>

</div>

</template>

<script setup>

defineProps([
  'score',
  'health',
  'timer',
  'difficulty',
  'highScore'
])

</script>

<style lang="scss">

$green: #00ff88;
$panel: rgba(255,255,255,0.08);
$text: #e9f1ff;

.hud {
  padding: 18px 20px;
  background: $panel;
  border: 1px solid rgba(255,255,255,0.08);
  border-radius: 18px;
  color: $text;

  h1 {
    margin: 0 0 18px;
    font-size: 1.7rem;
    letter-spacing: 0.05em;
  }

  .hud-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 12px;
    margin-bottom: 18px;
  }

  .hud-card {
    padding: 14px;
    border-radius: 14px;
    background: rgba(255,255,255,0.06);
    border: 1px solid rgba(255,255,255,0.08);

    .label {
      display: block;
      font-size: 0.85rem;
      color: rgba(255,255,255,0.7);
      margin-bottom: 8px;
    }

    strong {
      font-size: 1.2rem;
      display: block;
    }
  }

  .health-row {
    display: grid;
    gap: 10px;
    align-items: center;
  }

  .health-bar {
    width: 100%;
    height: 18px;
    background: rgba(255,255,255,0.08);
    border-radius: 999px;
    overflow: hidden;

    .health-fill {
      height: 100%;
      background: $green;
      transition: width 0.25s ease;
    }
  }
}

</style>