<template>
  <div class="toast-wrapper" role="status">
    <p v-if="message" class="toast">{{ message }}</p>
  </div>
</template>

<script setup>
const Props = defineProps({
  message: { type: String, default: '' },
})
</script>

<style scoped>
.toast-wrapper {
  position: fixed;
  bottom: 1.5rem;
  left: 50%;
  transform: translateX(-50%);
  z-index: 100;
}

.toast {
  margin: 0;
  padding: 1rem 1.5rem;
  background-color: var(--color-accent);
  color: #fff;
  font-family: 'DM Sans', sans-serif;
}
</style>
