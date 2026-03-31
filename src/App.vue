<template>
  <main class="app">
    <div class="app__panel">
     <p>Hello Steeper</p>
    </div>
  </main>
</template>

<script setup lang="ts">
</script>

<style lang="scss" scoped>
.app {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 100vh;
  width: 100%;

  &__panel {
    background: #242424;
    border-radius: 12px;
    padding: 32px 24px;
    width: 340px;
  }
}
</style>
