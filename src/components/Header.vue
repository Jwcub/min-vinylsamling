<script setup></script>

<template>
  <header>
    <div class="container inner-header">
      <a class="site-title" href="/" aria-label="Vinylsamlingen">Min vinylsamling </a>

      <nav>
        <ul>
          <li><RouterLink to="/">Startsida</RouterLink></li>
          <li><RouterLink to="/records">Samling</RouterLink></li>
          <li><RouterLink to="/about">Om sidan</RouterLink></li>
        </ul>
      </nav>
    </div>
    <div class="banner"></div>
  </header>
</template>

<style scoped>
header {
  background-color: var(--color-paper);
}

.inner-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1.25em 2em;
}

ul {
  display: flex;
  gap: 1.5em;
  list-style-type: none;
  font-family: 'DM Sans';
}

ul a {
  text-decoration: none;
  color: var(--color-muted);
}

ul a:hover {
  color: var(--color-ink);
}

.router-link-active {
  color: var(--color-ink);
  text-decoration: underline;
  text-decoration-color: orange;
  text-underline-offset: 8px;
  text-decoration-thickness: 2px;
}

.site-title {
  font-family: 'Instrument Serif';
  font-size: 1.75rem;
  color: var(--color-ink);
  text-decoration: none;
}

h1 {
  font-family: 'Instrument Serif';
  font-size: 2.5rem;
  color: var(--color-ink);
}

.banner {
  width: 100%;
  height: 35vh;
  max-height: 17.5rem;
  background-image: url('banner.jpg');
  background-size: cover;
  background-position: center center;
}
</style>
