<script setup></script>

<template>
  <div class="container">
    <div class="banner">
      <h1>Musik som går att ta på</h1>
      <p>Välj en platta med omsorg och låt den spela.</p>
    </div>

    <div class="layout">
      <aside class="sidebar">
        <span class="label">Ett fritidsintresse</span>
        <span class="label-muted">Om samlingen</span>
      </aside>
      <main class="content">
        <h2>Vinyl i en digital vardag</h2>
        <p>
          Jag är intresserad av det digitala och av hur bra lösningar kan göra vardagen enklare. Men
          när det gäller musik tycker jag om att det får vara lite omständligt.
        </p>

        <p>
          Med en skivsamling behöver jag välja. Jag bläddrar bland favoritartisterna, drar ut några
          omslag och ställer tillbaka dem igen, tills jag hittar något som passar humöret. Sedan
          lägger jag på skivan, sänker nålen och hör knastret innan första låten börjar.
        </p>
        <p>
          Efter halva albumet är det dags att resa sig och vända på skivan. Det gör att jag lyssnar
          på ett annat sätt än när musiken bara rullar på i bakgrunden. Jag hör hela album, i den
          ordning låtarna var tänkta, och upptäcker ibland spår som jag annars hade hoppat över.
        </p>
        <router-link to="records" class="link">Min samling →</router-link>
      </main>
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
