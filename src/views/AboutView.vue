<script setup></script>

<template>
  <div class="container">
    <div class="title-area">
      <h1>Om sidan</h1>
    </div>

    <div class="layout">
      <aside class="sidebar">
        <span class="label">Vue</span>
        <span class="label-muted">En kort beskrivning av min upplevelse av Vue</span>
      </aside>
      <main class="content">
        <h2>Att arbeta i Vue</h2>
        <p>
          Detta var mitt första projekt med ramverket Vue. Ramverket var enkelt att komma igång med
          och installerades som ett NPM-paket. Överlag skulle jag påstå att Vue är ett av de
          enklaste ramverken jag arbetat med och tröskeln för att komma igång med utvecklingen var
          relativt låg.
        </p>
        <p>
          Jag uppskattade att logik och sidstruktur samlades i samma fil, så att man slapp att hoppa
          fram och tillbaka mellan olika filer under utveckligen. Jag vet inte hur det påverkar
          utvecklingsarbetet när man arbetar i större projekt, men jag antar att det inte är några
          större problem så länge som man delar upp projektet i små komponenter.
        </p>
        <p>
          Det som varit svårast i projektet var att komma igång med props och emits. Egentligen
          upplevde jag inte koncepten var svåra att förstå, men det krävde ändå en hel del
          tankeverksamhet för att få det rätt.
        </p>
        <p>
          Jag tror att jag definitivt kommer att fortsätta att arbeta i Vue, om inte annat så känns
          det som en bra inkörsport till next.js.
        </p>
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
