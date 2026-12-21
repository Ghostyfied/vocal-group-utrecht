<script setup lang="ts">
import { site } from '../content/site'

const { conductor } = site
</script>

<template>
  <section id="dirigent" class="section">
    <div class="container">
      <div v-reveal class="split">
        <header class="split__head">
          <p class="label">{{ conductor.label }}</p>
          <h2 class="section-title">{{ conductor.name }}</h2>
        </header>

        <div class="conductor__body" :class="{ 'has-photo': conductor.photo }">
          <!-- Appears once a portrait is set in content/site.ts -->
          <img
            v-if="conductor.photo"
            class="conductor__photo"
            :src="conductor.photo"
            :alt="`Portret van ${conductor.name}`"
            loading="lazy"
            decoding="async"
          />
          <div class="prose">
            <p v-for="paragraph in conductor.paragraphs" :key="paragraph">{{ paragraph }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.conductor__body {
  display: grid;
  gap: 1.75rem;
}

.conductor__photo {
  width: 100%;
  max-width: 18rem;
  aspect-ratio: 4 / 5;
  object-fit: cover;
  border-radius: var(--radius);
}

@media (min-width: 40rem) {
  .conductor__body.has-photo {
    grid-template-columns: minmax(0, 14rem) minmax(0, 1fr);
    gap: 2.5rem;
    align-items: start;
  }
}
</style>
