<script setup lang="ts">
import { computed } from 'vue'
import { site, type AgendaItem } from '../content/site'
import ArrowIcon from './ArrowIcon.vue'

const { agenda } = site

function toDate(iso: string): Date {
  const [year, month, day] = iso.split('-').map(Number)
  return new Date(year!, month! - 1, day!)
}

const today = new Date()
today.setHours(0, 0, 0, 0)

// Split on today's date, so a show moves to "Eerder" by itself once it has passed.
const upcoming = computed(() =>
  agenda.items.filter((item) => toDate(item.date) >= today).sort((a, b) => a.date.localeCompare(b.date)),
)
// Example items only illustrate the layout; they never count as shows that happened.
const past = computed(() =>
  agenda.items
    .filter((item) => toDate(item.date) < today && !item.placeholder)
    .sort((a, b) => b.date.localeCompare(a.date)),
)

const dayFormat = new Intl.DateTimeFormat('nl-NL', { day: 'numeric' })
const monthFormat = new Intl.DateTimeFormat('nl-NL', { month: 'short', year: 'numeric' })
const weekdayFormat = new Intl.DateTimeFormat('nl-NL', { weekday: 'long' })
const fullFormat = new Intl.DateTimeFormat('nl-NL', { day: 'numeric', month: 'long', year: 'numeric' })

function meta(item: AgendaItem): string {
  return [
    weekdayFormat.format(toDate(item.date)),
    item.time ? `${item.time} uur` : null,
    place(item) || null,
  ]
    .filter(Boolean)
    .join(' · ')
}

function place(item: AgendaItem): string {
  return [item.venue, item.city].filter(Boolean).join(', ')
}
</script>

<template>
  <section id="agenda" class="section">
    <div class="container">
      <div v-reveal class="split">
        <header class="split__head">
          <p class="label">{{ agenda.label }}</p>
          <h2 class="section-title">{{ agenda.title }}</h2>
        </header>

        <div>
          <ol v-if="upcoming.length" class="events">
            <li v-for="item in upcoming" :key="item.date + item.title">
              <component
                :is="item.url ? 'a' : 'div'"
                class="event"
                :href="item.url"
                :target="item.url ? '_blank' : undefined"
                :rel="item.url ? 'noopener' : undefined"
              >
                <time class="event__date" :datetime="item.date">
                  <span class="event__day">{{ dayFormat.format(toDate(item.date)) }}</span>
                  <span class="event__month">{{ monthFormat.format(toDate(item.date)).replace('.', '') }}</span>
                </time>
                <div>
                  <h3 class="event__title">{{ item.title }}</h3>
                  <p class="event__meta">{{ meta(item) }}</p>
                  <p v-if="item.placeholder" class="event__note">Voorbeeld — vervangen door een echt optreden.</p>
                  <p v-else-if="item.note" class="event__note">{{ item.note }}</p>
                </div>
                <span v-if="item.url" class="text-link event__action">
                  Meer info
                  <ArrowIcon />
                </span>
              </component>
            </li>
          </ol>

          <p v-else class="prose">{{ agenda.emptyText }}</p>

          <div v-if="past.length" class="past">
            <h3 class="label">{{ agenda.pastTitle }}</h3>
            <ul class="past__list">
              <li v-for="item in past" :key="item.date + item.title" class="past__item">
                <time :datetime="item.date">{{ fullFormat.format(toDate(item.date)) }}</time>
                <span class="past__name">{{ item.title }}</span>
                <span>{{ place(item) }}</span>
              </li>
            </ul>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.event {
  display: grid;
  grid-template-columns: 5.5rem minmax(0, 1fr);
  gap: 0.75rem 1.5rem;
  align-items: start;
  padding-bottom: 1.75rem;
  border-bottom: 1px solid var(--c-line);
}

li + li .event {
  padding-top: 1.75rem;
}

.event__date {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
}

.event__day {
  font-family: var(--font-display);
  font-size: 3rem;
  line-height: 0.9;
  color: var(--c-tagline);
  font-variant-numeric: lining-nums;
}

.event__month {
  font-size: var(--fs-small);
  font-weight: 600;
  color: var(--c-label);
}

.event__title {
  font-size: var(--fs-h3);
  line-height: 1.15;
}

.event__meta {
  margin-top: 0.3rem;
  color: var(--c-text-muted);
}

.event__meta::first-letter {
  text-transform: uppercase;
}

.event__note {
  margin-top: 0.3rem;
  font-size: var(--fs-small);
  font-style: italic;
  color: var(--c-text-muted);
}

.event__action {
  grid-column: 2;
  justify-self: start;
}

.past {
  margin-top: 2.5rem;
}

.past__list {
  margin-top: 0.75rem;
}

.past__item {
  display: grid;
  gap: 0.1rem;
  padding-block: 0.8rem;
  border-bottom: 1px solid var(--c-line);
  color: var(--c-text-muted);
}

.past__name {
  color: var(--c-text);
}

@media (min-width: 40rem) {
  .event {
    grid-template-columns: 5.5rem minmax(0, 1fr) auto;
  }

  .event__action {
    grid-column: auto;
    align-self: center;
  }

  .past__item {
    grid-template-columns: 10.5rem minmax(0, 1fr) minmax(0, 1fr);
    gap: 1.5rem;
  }
}
</style>
