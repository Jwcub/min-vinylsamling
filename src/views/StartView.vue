<script setup lang="ts">
import router from '@/router'
</script>

<template>
  <div class="container">
    <div class="banner">
      <h1>Musik som går att ta på</h1>
      <p>Välj en platta med omsorg och låt den spela.</p>
    </div>

    <div class="content-wrapper">
      <div class="left-sidebar">
        <span class="label">Ett fritidsintresse</span>
        <span class="label-muted">Om samlingen</span>
      </div>
      <div class="content">
        <h2>Vinyler – charmen med det analoga</h2>
        <p>
          Även om jag har ett stort intresse för det digitala och hur livet kan göras enklare med
          digitala lösningar så finns det en charm i det analoga. Det finns något tilltalande med
          att fysiskt kunna bläddra bland sina favoritartister och hitta skivan som passar den
          sinnesstämning man befinner sig i för stunden. Det är nästan ceremoniellt att välja den
          perfekta skivan, placera den i skivspelaren och höra knastret när skivan börjar rulla i
          gång.
        </p>
        <router-link to="records" class="link">Min samling →</router-link>
      </div>
    </div>
  </div>
</template>

<style scoped>
.content p {
  margin-bottom: 1rem;
}

.label {
  font-family: 'IBM Plex Mono';
  font-size: 0.8rem;
  color: var(--color-accent);
  text-transform: uppercase;
}

.label-muted {
  font-family: 'IBM Plex Mono';
  font-size: 0.8rem;
  color: var(--color-ink);
  display: block;
}

.link {
  color: var(--color-accent);
  text-decoration: none;
}

.link:hover {
  text-decoration: underline;
}
</style>
