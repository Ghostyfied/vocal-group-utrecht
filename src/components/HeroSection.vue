<script setup lang="ts">
import { site } from '../content/site'
import hero900 from '../assets/images/stage-solo-900.webp'
import hero1600 from '../assets/images/stage-solo-1600.webp'
import hero2400 from '../assets/images/stage-solo-2400.webp'

const { hero } = site
</script>

<template>
  <section id="top" class="hero">
    <div class="container">
      <p class="label">{{ site.tagline }}</p>

      <h1 class="hero__title">
        {{ hero.title[0] }} <em>{{ hero.title[1] }}</em>
      </h1>

      <div class="hero__row">
        <p class="hero__lede">{{ hero.lede }}</p>
        <div class="hero__actions">
          <a
            v-for="(cta, index) in hero.ctas"
            :key="cta.target"
            class="btn"
            :class="{ 'btn--outline': index > 0 }"
            :href="`#${cta.target}`"
          >
            {{ cta.label }}
          </a>
        </div>
      </div>

      <figure class="hero__photo">
        <img
          :src="hero1600"
          :srcset="`${hero900} 900w, ${hero1600} 1600w, ${hero2400} 2400w`"
          sizes="(min-width: 80rem) 76rem, 100vw"
          width="2400"
          height="1350"
          :alt="hero.photoAlt"
          fetchpriority="high"
          decoding="async"
        />
      </figure>
    </div>
  </section>
</template>

<style scoped>
.hero {
  padding-top: clamp(2.5rem, 7vw, 6rem);
  padding-bottom: var(--section-space);
}

.hero__title {
  margin-top: clamp(1rem, 2vw, 1.5rem);
  font-size: var(--fs-display);
  line-height: 0.95;
  letter-spacing: -0.02em;
}

.hero__row {
  display: grid;
  gap: 1.5rem;
  margin-top: clamp(1.5rem, 3vw, 2.5rem);
}

.hero__lede {
  font-family: var(--font-display);
  font-style: italic;
  font-size: clamp(1.5rem, 2.6vw, 2.125rem);
  line-height: 1.2;
  color: var(--c-tagline);
}

/* Three buttons: stacked on a phone, side by side from there on. */
.hero__actions {
  display: grid;
  gap: 0.625rem;
}

@media (min-width: 32rem) {
  .hero__actions {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
  }
}

.hero__photo {
  margin-top: clamp(2.5rem, 6vw, 4.5rem);
}

.hero__photo img {
  width: 100%;
  aspect-ratio: 4 / 3;
  object-fit: cover;
  object-position: 60% 35%;
  border-radius: var(--radius);
}

@media (min-width: 40rem) {
  .hero__photo img {
    aspect-ratio: 2 / 1;
  }
}

@media (min-width: 56rem) {
  .hero__row {
    grid-template-columns: 1fr auto;
    align-items: end;
  }

  .hero__photo img {
    aspect-ratio: 21 / 9;
  }
}
</style>
