<template>
  <div class="overlay">
    <div class="box">
      <h1>GAME OVER</h1>
      <p>You survived for {{ score }} seconds.</p>
      <p class="small">Best score: {{ highScore }}</p>
      <button @click="$emit('restart')">Restart game</button>
    </div>
  </div>
</template>

<script setup>

defineProps(['score', 'highScore'])
</script>

<style lang="scss">

@mixin glow {
  box-shadow: 0 0 22px rgba(0, 255, 136, 0.35);
}

.overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.82);
  display: flex;
  justify-content: center;
  align-items: center;

  .box {
    background: #0f1724;
    color: #f8fafc;
    padding: 28px 30px;
    border-radius: 24px;
    border: 1px solid rgba(255, 255, 255, 0.08);
    min-width: 320px;
    text-align: center;
    @include glow;

    h1 {
      margin: 0 0 12px;
      letter-spacing: 0.08em;
    }

    p {
      margin: 10px 0;
      font-size: 1rem;
    }

    .small {
      color: rgba(255, 255, 255, 0.7);
      margin-bottom: 20px;
    }

    button {
      background: #00ff88;
      color: #0b1115;
      border: none;
      border-radius: 999px;
      padding: 12px 24px;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.18s ease;
    }

    button:hover {
      transform: translateY(-1px);
    }
  }
}

</style>