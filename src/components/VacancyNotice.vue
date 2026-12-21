<script setup lang="ts">
import { site } from '../content/site'
import ArrowIcon from './ArrowIcon.vue'

const { vacancy } = site
</script>

<template>
  <a v-if="vacancy.open" class="notice" href="#meezingen">
    <span>{{ vacancy.notice }}</span>
    <span class="notice__cta">
      {{ vacancy.noticeCta }}
      <ArrowIcon />
    </span>
  </a>
</template>

<style scoped>
.notice {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 0.15rem 1rem;
  padding: 0.55rem var(--gutter);
  background: var(--c-panel);
  color: var(--c-panel-text);
  font-size: var(--fs-small);
  line-height: 1.4;
}

.notice__cta {
  display: inline-flex;
  align-items: center;
  gap: 0.35rem;
  font-weight: 600;
}

.notice .arrow {
  width: 15px;
  height: 15px;
  transition: transform 0.4s var(--ease-out);
}

.notice:hover .arrow {
  transform: translateX(3px);
}
</style>
