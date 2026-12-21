<script setup lang="ts">
import { mailto, site } from '../content/site'
import SocialIcon from './SocialIcon.vue'

const { contact } = site
const year = new Date().getFullYear()
</script>

<template>
  <footer id="contact" class="contact on-dark">
    <div class="container">
      <div v-reveal class="contact__grid">
        <header class="split__head">
          <p class="label">{{ contact.label }}</p>
          <h2 class="contact__title">{{ contact.title }}</h2>
        </header>

        <div>
          <p class="prose">{{ contact.text }}</p>
          <a class="contact__mail" :href="mailto()">{{ site.email }}</a>
          <ul class="contact__socials">
            <li v-for="social in site.socials" :key="social.name">
              <a :href="social.url" target="_blank" rel="noopener">
                <SocialIcon :name="social.name" />
                {{ social.name }}
              </a>
            </li>
          </ul>
        </div>
      </div>

      <p class="contact__legal">
        <span>© {{ year }} {{ site.name }}</span>
        <a href="#top">Terug naar boven ↑</a>
      </p>
    </div>
  </footer>
</template>

<style scoped>
.contact {
  padding-top: var(--section-space);
  padding-bottom: clamp(1.5rem, 3vw, 2.25rem);
}

.contact__grid {
  display: grid;
  gap: 1.75rem;
}

.contact__title {
  font-size: clamp(2.75rem, 6vw, 4.75rem);
  line-height: 1;
  color: var(--c-close-title);
}

.contact__mail {
  display: inline-block;
  margin-top: 1.75rem;
  padding-bottom: 0.15rem;
  font-family: var(--font-display);
  font-size: clamp(1.5rem, 3vw, 2.25rem);
  line-height: 1.2;
  overflow-wrap: anywhere;
  background: linear-gradient(var(--c-accent), var(--c-accent)) 0 100% / 100% 2px no-repeat;
  transition: background-size 0.3s var(--ease-out);
}

.contact__mail:hover {
  background-size: 100% 0.4em;
}

.contact__socials {
  display: flex;
  flex-wrap: wrap;
  gap: 0.25rem 1.75rem;
  margin-top: 1.5rem;
}

.contact__socials a {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  min-height: 2.75rem;
  color: var(--c-text-muted);
  transition: color 0.25s ease;
}

.contact__socials a:hover {
  color: var(--c-text);
}

.contact__legal {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  gap: 0.5rem 1.5rem;
  margin-top: var(--section-space);
  padding-top: 1.5rem;
  border-top: 1px solid var(--c-line);
  font-size: var(--fs-small);
  color: var(--c-text-muted);
}

.contact__legal a:hover {
  color: var(--c-text);
}

@media (min-width: 56rem) {
  .contact__grid {
    grid-template-columns: minmax(0, 4fr) minmax(0, 7fr);
    gap: clamp(2.5rem, 6vw, 6rem);
  }
}
</style>
