<script setup>
const props = defineProps({
  album: Object,
})

const emits = defineEmits(['deleteRecord'])
</script>

<template>
  <article>
    <div class="tasks">
      <button type="button" aria-label="Ta bort" @click="$emit('deleteRecord', album._id)">
        <svg
          aria-hidden="true"
          width="20"
          height="20"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="1.5"
          stroke-linecap="round"
          stroke-linejoin="round"
        >
          <path d="M4 7h16M9 7V4h6v3M6 7l1 13h10l1-13M10 11v5M14 11v5" />
        </svg>
      </button>
    </div>
    <h3>{{ album.title }}</h3>
    <span class="muted">{{ album.artist }}</span>

    <table>
      <tbody>
        <tr>
          <th>År</th>
          <td>{{ album.releaseYear }}</td>
        </tr>
        <tr>
          <th>Skivbolag</th>
          <td>{{ album.label }}</td>
        </tr>
        <tr>
          <th>Format</th>
          <td>{{ album.speed }}</td>
        </tr>
        <tr>
          <th>Flera skivor</th>
          <td>{{ album.multiDisc ? 'Ja' : 'Nej' }}</td>
        </tr>
      </tbody>
    </table>
  </article>
</template>

<style scoped>
article {
  position: relative;
  display: flex;
  flex-direction: column;
  padding: 1rem;
  border: 1px solid var(--color-muted);
}

.tasks {
  position: absolute;
  top: 4px;
  right: 4px;
}

h3 {
  font-size: 2rem;
}

table {
  width: 100%;
  border-collapse: collapse;
}

tr {
  border-bottom: 1px solid var(--color-rule);
}

tr:last-child {
  border: 0;
}

th,
td {
  padding: 0.5rem 0;
}

th {
  text-align: left;
  font-family: 'IBM PLEX MONO';
  font-weight: 500;
  font-size: 0.8rem;
  color: var(--color-muted);
}

td {
  text-align: right;
}
</style>
