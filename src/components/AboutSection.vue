<script setup lang="ts">
import { site } from '../content/site'

const { about } = site
</script>

<template>
  <section id="over-ons" class="section">
    <div class="container">
      <div v-reveal class="split">
        <header class="split__head">
          <p class="label">{{ about.label }}</p>
          <h2 class="section-title">{{ about.title }}</h2>
        </header>

        <div class="prose">
          <p class="lead about__lead">{{ about.lead }}</p>
          <p v-for="paragraph in about.paragraphs" :key="paragraph">{{ paragraph }}</p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.about__lead {
  color: var(--c-text);
}
</style>
