<script setup lang="ts">
import { computed, ref } from 'vue'
import { site } from '../content/site'
import ArrowIcon from './ArrowIcon.vue'

const { video } = site

// The YouTube player only loads after the visitor presses play.
const playing = ref(false)

const poster = computed(() => video.poster ?? `https://i.ytimg.com/vi/${video.youtubeId}/hqdefault.jpg`)
const embedUrl = computed(
  () => `https://www.youtube-nocookie.com/embed/${video.youtubeId}?autoplay=1&rel=0&modestbranding=1`,
)
</script>

<template>
  <section id="luister" class="section">
    <div class="container">
      <div v-reveal class="split">
        <header class="split__head">
          <p class="label">{{ video.label }}</p>
          <h2 class="section-title">{{ video.title }}</h2>
          <p class="video__text">{{ video.text }}</p>
          <a class="text-link video__channel" :href="video.channelUrl" target="_blank" rel="noopener">
            {{ video.channelLabel }}
            <ArrowIcon />
          </a>
        </header>

        <div class="player">
          <iframe
            v-if="playing"
            class="player__frame"
            :src="embedUrl"
            :title="`${site.name} — ${video.videoTitle}`"
            allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
            referrerpolicy="strict-origin-when-cross-origin"
            allowfullscreen
          />
          <button v-else class="player__poster" type="button" @click="playing = true">
            <img :src="poster" width="1280" height="720" loading="lazy" decoding="async" alt="" />
            <span class="player__play" aria-hidden="true">
              <svg width="22" height="22" viewBox="0 0 24 24"><path d="M8 5.5v13l11-6.5z" fill="currentColor" /></svg>
            </span>
            <span class="player__label">
              <span class="visually-hidden">Speel video af: </span>
              {{ video.videoTitle }}
            </span>
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.video__text {
  color: var(--c-text-muted);
}

.split__head > .video__channel {
  margin-top: 1.5rem;
}

.player {
  position: relative;
  aspect-ratio: 16 / 9;
  border-radius: var(--radius);
  overflow: hidden;
  background: var(--c-pewter);
}

.player__frame,
.player__poster {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  border: 0;
}

.player__poster img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.player__poster::after {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(to top, rgb(58 61 58 / 0.65) 0%, rgb(58 61 58 / 0) 40%);
}

.player__play {
  position: absolute;
  top: 50%;
  left: 50%;
  z-index: 1;
  display: grid;
  place-items: center;
  width: clamp(3.5rem, 7vw, 4.5rem);
  aspect-ratio: 1;
  border-radius: 50%;
  background: var(--c-pearl);
  color: var(--c-pewter);
  translate: -50% -50%;
  transition: background-color 0.25s ease;
}

.player__play svg {
  margin-left: 0.15rem;
}

.player__poster:hover .player__play {
  background: var(--c-salmon);
}

.player__label {
  position: absolute;
  left: clamp(1rem, 2.5vw, 1.5rem);
  bottom: clamp(0.8rem, 2vw, 1.25rem);
  z-index: 1;
  font-family: var(--font-display);
  font-size: clamp(1.25rem, 2.2vw, 1.75rem);
  color: var(--c-pearl);
}
</style>
