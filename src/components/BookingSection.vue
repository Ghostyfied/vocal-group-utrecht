<script setup lang="ts">
import { mailto, site } from '../content/site'
import ArrowIcon from './ArrowIcon.vue'
import group720 from '../assets/images/stage-group-720.webp'
import group1200 from '../assets/images/stage-group-1200.webp'
import group1920 from '../assets/images/stage-group-1920.webp'

const { booking } = site
</script>

<template>
  <section id="boeken" class="section">
    <div class="container">
      <div v-reveal class="split">
        <header class="split__head">
          <p class="label">{{ booking.label }}</p>
          <h2 class="section-title">{{ booking.title }}</h2>
        </header>

        <div>
          <p class="prose">{{ booking.text }}</p>
          <a class="btn booking__cta" :href="mailto(booking.mailSubject)">
            {{ booking.cta }}
            <ArrowIcon />
          </a>
          <img
            class="booking__photo"
            :src="group1200"
            :srcset="`${group720} 720w, ${group1200} 1200w, ${group1920} 1920w`"
            sizes="(min-width: 56rem) 46rem, 100vw"
            width="1920"
            height="1080"
            loading="lazy"
            decoding="async"
            :alt="booking.photoAlt"
          />
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.booking__cta {
  margin-top: 1.75rem;
}

.booking__photo {
  width: 100%;
  margin-top: clamp(2rem, 4vw, 3rem);
  aspect-ratio: 16 / 9;
  object-fit: cover;
  border-radius: var(--radius);
}
</style>
