<template>
  <h2>Lägg till skiva</h2>
  <p class="muted">
    Fyll i uppgifterna och skicka. Skivan sparas via webbtjänsten och dyker upp i listan.
  </p>
  <form>
    <label
      >Artist *
      <input type="text" name="artist" placeholder="The Beatles" />
    </label>

    <label
      >Titel *
      <input type="text" name="title" placeholder="Abbey road" />
    </label>

    <label
      >Skivbolag
      <input type="text" name="label" />
    </label>

    <div class="groups">
      <fieldset>
        <legend>Hastighet <span aria-hidden="true">*</span></legend>
        <div class="options">
          <label>
            <input type="radio" name="speed" value="33" required checked />
            <span>33⅓</span>
          </label>
          <label>
            <input type="radio" name="speed" value="45" />
            <span>45</span>
          </label>
          <label>
            <input type="radio" name="speed" value="78" />
            <span>78</span>
          </label>
        </div>
      </fieldset>

      <fieldset>
        <legend>Storlek</legend>
        <div class="options">
          <label>
            <input type="radio" name="size" value="7" checked />
            <span>7″</span>
          </label>
          <label>
            <input type="radio" name="size" value="10" />
            <span>10″</span>
          </label>
          <label>
            <input type="radio" name="size" value="12" />
            <span>12″</span>
          </label>
        </div>
      </fieldset>
    </div>

    <label
      >Utgivningsår
      <input type="text" name="year" />
    </label>

    <div class="multidisc-box">
      <input type="checkbox" name="multi-disc" />
      <label for="multi-disc">Utgåvan består av flera skivor</label>
    </div>

    <p class="required-note">* Obligatoriskt fält</p>

    <button type="submit" class="submit-button">
      <span>Lägg till i samlingen</span>
      <svg
        aria-hidden="true"
        width="20"
        height="20"
        viewBox="0 0 20 20"
        fill="none"
        stroke="currentColor"
        stroke-width="1.5"
      >
        <path d="M2 10h15M11 4l6 6-6 6" />
      </svg>
    </button>
  </form>
</template>

<style scoped>
h2 {
  font-size: 2rem;
}

form {
  margin-top: 0.5rem;
}

.groups {
  display: flex;
  flex-wrap: wrap;
  gap: 2rem 4rem;
  margin-bottom: 5px;
  margin-top: 5px;
}

label {
  display: flex;
  flex-direction: column;
  font-family: 'IBM PLEX MONO';
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 8;
  color: var(--color-muted);
  margin-top: 10px;
}

input {
  font-size: 1rem;
  font-family: 'DM Sans';
  background-color: transparent;
  border: none;
  border-bottom: 1px solid var(--color-rule);
  margin: 4px 0;
}

input::placeholder {
  color: var(--color-muted);
}

fieldset {
  border: 0;
  margin: 0;
  padding: 0;
}

fieldset label {
  position: relative;
  cursor: pointer;
  margin-top: 0;
}

legend {
  padding: 0;
  font-family: 'IBM PLEX MONO';
  font-size: 0.75rem;
  letter-spacing: 8;
  text-transform: uppercase;
  color: var(--color-muted);
}

.options {
  display: flex;
  gap: 0.75rem;
}

fieldset label {
  position: relative;
  cursor: pointer;
}

fieldset input {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  margin: 0;
  opacity: 0;
  cursor: pointer;
}

label span {
  display: block;
  padding-bottom: 0.1rem;
  border-bottom: 3px solid transparent;
  font-size: 1rem;
  color: var(--color-muted);
}

input:checked + span {
  color: #111;
  border-bottom-color: #c8402a;
}

input:focus-visible + span {
  outline: 2px solid #111;
  outline-offset: 4px;
}

.multidisc-box {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-top: 10px;
  margin-bottom: 10px;
}

.multidisc-box label {
  margin-top: 0;
}

.required-note {
  margin: 1rem 0;
  font-family: 'IBM Plex Mono', monospace;
  font-size: 0.75rem;
  color: var(--color-muted);
}

.submit-button {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
  padding: 0.8rem 1.2rem;
  border: none;
  background-color: #1a1916;
  color: #fff;
  font-family: 'DM Sans', sans-serif;
  font-size: 1rem;
  cursor: pointer;
}

.submit-button svg {
  transition: transform 0.15s;
}

.submit-button:hover {
  background-color: #33312c;
}

.submit-button:hover svg {
  transform: translateX(4px);
}

.submit-button:focus-visible {
  outline: 2px solid #1a1916;
  outline-offset: 3px;
}
</style>
