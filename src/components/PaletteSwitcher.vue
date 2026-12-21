<script setup lang="ts">
/**
 * TRY-OUT ONLY — floating switcher to compare colour palettes live.
 * To remove: delete this file and styles/palettes.css, and drop the two
 * lines that reference them in App.vue.
 */
import { ref, watch } from 'vue'
import '../styles/palettes.css'

const palettes = [
  { id: 'zand', name: 'Zand', colors: ['#f7f2e0', '#bf897f', '#3a3d3a'] },
  { id: 'oceaan-licht', name: 'Oceaan licht', colors: ['#88bac8', '#edf5f7', '#333a57'] },
  { id: 'oceaan-donker', name: 'Oceaan donker', colors: ['#333a57', '#336063', '#88bac8'] },
  { id: 'roze-licht', name: 'Roze licht', colors: ['#eedbd8', '#d9b0aa', '#392d37'] },
  { id: 'roze-donker', name: 'Roze donker', colors: ['#392d37', '#864a56', '#d9b0aa'] },
]

const STORAGE_KEY = 'vgu-palet'
const known = (id: string | null) => palettes.some((palette) => palette.id === id)

function initial(): string {
  // ?palet=roze-licht in the link opens the site in that palette — handy for sharing.
  const fromUrl = new URLSearchParams(location.search).get('palet')
  if (known(fromUrl)) return fromUrl!
  try {
    const stored = localStorage.getItem(STORAGE_KEY)
    if (known(stored)) return stored!
  } catch {
    // storage unavailable — fall through to the default
  }
  return 'zand'
}

const current = ref(initial())

function apply(id: string) {
  if (id === 'zand') delete document.documentElement.dataset.palette
  else document.documentElement.dataset.palette = id
}

apply(current.value)
watch(current, (id) => {
  apply(id)
  try {
    localStorage.setItem(STORAGE_KEY, id)
  } catch {
    // ignore
  }
})
</script>

<template>
  <div class="palettes" role="group" aria-label="Kleurenpalet (test)">
    <span class="palettes__name">{{ palettes.find((palette) => palette.id === current)?.name }}</span>
    <button
      v-for="palette in palettes"
      :key="palette.id"
      type="button"
      class="palettes__swatch"
      :style="{
        background: `linear-gradient(135deg, ${palette.colors[0]} 0 40%, ${palette.colors[1]} 40% 70%, ${palette.colors[2]} 70%)`,
      }"
      :aria-pressed="current === palette.id"
      :title="palette.name"
      @click="current = palette.id"
    >
      <span class="visually-hidden">{{ palette.name }}</span>
    </button>
  </div>
</template>

<style scoped>
/* Deliberately neutral, so it reads as a tool and not as part of the design. */
.palettes {
  position: fixed;
  right: 1rem;
  bottom: 1rem;
  z-index: 90;
  display: flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.4rem 0.5rem 0.4rem 0.9rem;
  border-radius: 999px;
  background: #fff;
  color: #222;
  font-size: 0.8125rem;
  font-weight: 600;
  box-shadow:
    0 0 0 1px rgb(0 0 0 / 0.08),
    0 6px 24px rgb(0 0 0 / 0.18);
}

.palettes__name {
  min-width: 6.5rem;
}

.palettes__swatch {
  width: 1.75rem;
  height: 1.75rem;
  border-radius: 50%;
  box-shadow: inset 0 0 0 1px rgb(0 0 0 / 0.18);
}

.palettes__swatch[aria-pressed='true'] {
  outline: 2px solid #222;
  outline-offset: 2px;
}

@media (max-width: 26rem) {
  .palettes__name {
    display: none;
  }

  .palettes {
    padding-left: 0.5rem;
  }
}
</style>
