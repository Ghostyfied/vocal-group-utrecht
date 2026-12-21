<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { site } from '../content/site'
import { useActiveSection } from '../composables/useActiveSection'
import SocialIcon from './SocialIcon.vue'

const header = ref<HTMLElement>()
const stuck = ref(false)
const menuOpen = ref(false)
const active = useActiveSection(site.nav.map((item) => item.id))

// "Stuck" once the header has reached the top of the viewport and content scrolls beneath it.
function onScroll() {
  stuck.value = window.scrollY > (header.value?.offsetTop ?? 0)
}

function onKeydown(event: KeyboardEvent) {
  if (event.key === 'Escape') menuOpen.value = false
}

const desktop = window.matchMedia('(min-width: 56rem)')
function onBreakpoint() {
  if (desktop.matches) menuOpen.value = false
}

watch(menuOpen, (open) => document.body.classList.toggle('is-locked', open))

onMounted(() => {
  onScroll()
  window.addEventListener('scroll', onScroll, { passive: true })
  window.addEventListener('keydown', onKeydown)
  desktop.addEventListener('change', onBreakpoint)
})

onBeforeUnmount(() => {
  window.removeEventListener('scroll', onScroll)
  window.removeEventListener('keydown', onKeydown)
  desktop.removeEventListener('change', onBreakpoint)
  document.body.classList.remove('is-locked')
})
</script>

<template>
  <header ref="header" class="header" :class="{ 'is-stuck': stuck, 'is-open': menuOpen }">
    <div class="container header__bar">
      <a class="brand" href="#top" :aria-label="`${site.name} — naar boven`" @click="menuOpen = false">
        {{ site.name }}
      </a>

      <nav class="nav" aria-label="Hoofdnavigatie">
        <ul class="nav__list">
          <li v-for="item in site.nav" :key="item.id">
            <a
              class="nav__link"
              :class="{ 'is-active': active === item.id }"
              :href="`#${item.id}`"
              :aria-current="active === item.id ? 'true' : undefined"
            >
              {{ item.label }}
            </a>
          </li>
        </ul>
      </nav>

      <button
        class="menu-toggle"
        type="button"
        :aria-expanded="menuOpen"
        aria-controls="mobiel-menu"
        @click="menuOpen = !menuOpen"
      >
        <span class="visually-hidden">{{ menuOpen ? 'Menu sluiten' : 'Menu openen' }}</span>
        <span class="menu-toggle__bars" aria-hidden="true"><span /><span /></span>
      </button>
    </div>

    <Transition name="menu">
      <div v-if="menuOpen" id="mobiel-menu" class="mobile-menu">
        <nav class="container mobile-menu__inner" aria-label="Mobiele navigatie">
          <ul class="mobile-menu__list">
            <li v-for="item in site.nav" :key="item.id">
              <a :href="`#${item.id}`" @click="menuOpen = false">{{ item.label }}</a>
            </li>
          </ul>
          <ul class="mobile-menu__socials">
            <li v-for="social in site.socials" :key="social.name">
              <a :href="social.url" target="_blank" rel="noopener">
                <SocialIcon :name="social.name" />
                {{ social.name }}
              </a>
            </li>
          </ul>
        </nav>
      </div>
    </Transition>
  </header>
</template>

<style scoped>
.header {
  position: sticky;
  top: 0;
  z-index: 100;
  background: var(--c-bg);
  border-bottom: 1px solid transparent;
  transition: border-color 0.3s ease;
}

.header.is-stuck:not(.is-open) {
  background: color-mix(in srgb, var(--c-bg) 86%, transparent);
  -webkit-backdrop-filter: blur(14px);
  backdrop-filter: blur(14px);
  border-bottom-color: var(--c-line);
}

/* While the menu is open the header covers the screen, so it must not be
   offset by the notice bar above it. */
.header.is-open {
  position: fixed;
  inset: 0 0 auto;
}

.header__bar {
  position: relative;
  z-index: 2;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 2rem;
  height: var(--header-height);
}

.brand {
  font-family: var(--font-display);
  font-size: 1.625rem;
  line-height: 1;
  letter-spacing: -0.01em;
}

.nav {
  display: none;
}

.nav__list {
  display: flex;
  align-items: center;
  gap: clamp(1.25rem, 2.6vw, 2.25rem);
}

.nav__link {
  padding-block: 0.4rem;
  font-size: 0.95rem;
  font-weight: 500;
  color: var(--c-text-muted);
  background: linear-gradient(var(--c-accent), var(--c-accent)) 0 100% / 0 2px no-repeat;
  transition:
    color 0.25s ease,
    background-size 0.4s var(--ease-out);
}

.nav__link:hover,
.nav__link.is-active {
  color: var(--c-text);
}

.nav__link.is-active {
  background-size: 100% 2px;
}

/* Mobile toggle */
.menu-toggle {
  display: grid;
  place-items: center;
  width: 2.75rem;
  height: 2.75rem;
  margin-right: -0.6rem;
}

.menu-toggle__bars {
  position: relative;
  width: 1.5rem;
  height: 0.5rem;
}

.menu-toggle__bars span {
  position: absolute;
  left: 0;
  width: 100%;
  height: 1.5px;
  background: currentColor;
  transition:
    transform 0.4s var(--ease-out),
    top 0.4s var(--ease-out);
}

.menu-toggle__bars span:first-child {
  top: 0;
}

.menu-toggle__bars span:last-child {
  top: calc(100% - 1.5px);
}

.is-open .menu-toggle__bars span {
  top: calc(50% - 0.75px);
}

.is-open .menu-toggle__bars span:first-child {
  transform: rotate(45deg);
}

.is-open .menu-toggle__bars span:last-child {
  transform: rotate(-45deg);
}

/* Mobile menu */
.mobile-menu {
  position: fixed;
  inset: 0;
  z-index: 1;
  overflow-y: auto;
  background: var(--c-bg);
}

.mobile-menu__inner {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 3rem;
  min-height: 100%;
  padding-top: calc(var(--header-height) + 1.5rem);
  padding-bottom: 2.5rem;
}

.mobile-menu__list a {
  display: block;
  padding-block: 0.35rem;
  font-family: var(--font-display);
  font-size: clamp(2.5rem, 11vw, 3.5rem);
  line-height: 1.1;
}

.mobile-menu__socials {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem 1.5rem;
  padding-top: 1.5rem;
  border-top: 1px solid var(--c-line);
  color: var(--c-text-muted);
}

.mobile-menu__socials a {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  min-height: 2.75rem;
}

.menu-enter-active,
.menu-leave-active {
  transition: opacity 0.25s ease;
}

.menu-enter-from,
.menu-leave-to {
  opacity: 0;
}

@media (min-width: 56rem) {
  .nav {
    display: block;
  }

  .menu-toggle,
  .mobile-menu {
    display: none;
  }
}
</style>
