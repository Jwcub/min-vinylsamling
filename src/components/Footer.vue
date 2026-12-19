<template>
  <footer>
    <p>Skapad {{ year }} av Kevin</p>
  </footer>
</template>

<script setup>
const date = new Date()
const year = date.getFullYear()
</script>

<style scoped>
footer {
  display: flex;
  justify-content: center;
  padding: 2rem;
  margin-top: 2rem;
  background-color: var(--color-ink);
  color: var(--color-paper);
}
</style>
