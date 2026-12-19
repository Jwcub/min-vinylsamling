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
  gap: 1.25em;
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
  text-decoration-color: var(--color-accent);
  text-underline-offset: 8px;
  text-decoration-thickness: 2px;
}

.site-title {
  font-family: 'Instrument Serif';
  font-size: 1.75rem;
  color: var(--color-ink);
  text-decoration: none;
}
</style>
