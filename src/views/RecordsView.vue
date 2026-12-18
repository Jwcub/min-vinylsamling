<script setup>
import Record from '@/components/Record.vue'
import AddRecord from '@/components/AddRecord.vue'
import { ref, onMounted } from 'vue'

// Reaktiv array för album
const albums = ref([])

// Reaktiv knapp för meddelanden
const message = ref('')
let timer

const showMessage = (text) => {
  message.value = text
  clearTimeout(timer)
  timer = setTimeout(() => (message.value = ''), 4000)
}

// Hämta album vid sidladdning
onMounted(() => {
  getAlbums()
})

const getAlbums = async () => {
  try {
    const res = await fetch('https://hapi-tvrd.onrender.com/records')
    if (res.ok) {
      const data = await res.json()
      albums.value = data
    }
  } catch (error) {
    console.log('There was an error ' + error)
  }
}

// Radera album
const deleteRecord = async (id) => {
  try {
    const res = await fetch('https://hapi-tvrd.onrender.com/records/' + id, {
      method: 'DELETE',
    })

    if (res.ok) {
      getAlbums()
      showMessage('Skivan är raderad')
    }
  } catch (error) {
    console.log('There was an error ' + error)
  }
}
</script>

<template>
  <div class="container">
    <div class="banner">
      <h1>Samlingen</h1>
    </div>
    <div class="layout sidebar-right">
      <main class="content recordGrid">
        <Record
          v-for="album in albums"
          :album="album"
          :key="album._id"
          @delete-record="deleteRecord"
        />
      </main>
      <aside class="sidebar border">
        <AddRecord />
      </aside>
    </div>

    <div class="toast-wrapper" role="status">
      <p v-if="message" class="toast">{{ message }}</p>
    </div>
  </div>
</template>

<style scoped>
.recordGrid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(250px, 100%), 1fr));
  gap: 1rem;
}

.border {
  border: 1px solid var(--color-muted);
}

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
