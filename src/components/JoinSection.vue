<script setup lang="ts">
import { computed } from 'vue'
import { mailto, site } from '../content/site'
import ArrowIcon from './ArrowIcon.vue'

const { join, vacancy } = site
const variant = computed(() => (vacancy.open ? join.open : join.closed))
</script>

<template>
  <section id="meezingen" class="section">
    <div class="container">
      <div v-reveal class="panel">
        <header class="split__head">
          <p class="label">{{ join.label }}</p>
          <h2 class="section-title">{{ variant.title }}</h2>
        </header>

        <div>
          <p class="lead join__text">{{ variant.text }}</p>
          <a class="btn join__cta" :href="mailto(join.mailSubject)">
            {{ variant.cta }}
            <ArrowIcon />
          </a>
          <p class="join__note">{{ variant.note }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
/* The one tinted block on the page. Same two columns as the other sections. */
.panel {
  display: grid;
  gap: 1.75rem;
  padding: clamp(1.75rem, 5vw, 4rem);
  border-radius: var(--radius);
  background: var(--c-panel);
  color: var(--c-panel-text);
  --c-text-muted: var(--c-panel-text);
  --c-label: var(--c-panel-text);
  --c-btn-bg: var(--c-panel-text);
  --c-btn-text: var(--c-panel);
  --c-btn-hover: color-mix(in srgb, var(--c-panel-text) 82%, var(--c-panel));
}

.join__text {
  max-width: 38rem;
}

.join__cta {
  margin-top: 1.75rem;
}

.join__note {
  max-width: 38rem;
  margin-top: 1.75rem;
  font-size: var(--fs-small);
}

@media (min-width: 56rem) {
  .panel {
    grid-template-columns: minmax(0, 4fr) minmax(0, 7fr);
    gap: clamp(2.5rem, 6vw, 6rem);
  }
}
</style>
