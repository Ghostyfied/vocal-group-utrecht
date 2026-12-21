<script setup lang="ts">
import VacancyNotice from './components/VacancyNotice.vue'
import SiteHeader from './components/SiteHeader.vue'
import HeroSection from './components/HeroSection.vue'
import AboutSection from './components/AboutSection.vue'
import ConductorSection from './components/ConductorSection.vue'
import VideoSection from './components/VideoSection.vue'
import AgendaSection from './components/AgendaSection.vue'
import BookingSection from './components/BookingSection.vue'
import JoinSection from './components/JoinSection.vue'
import ContactSection from './components/ContactSection.vue'
import PaletteSwitcher from './components/PaletteSwitcher.vue' // try-out only
</script>

<template>
  <a class="skip-link" href="#inhoud">Naar de inhoud</a>
  <VacancyNotice />
  <SiteHeader />
  <main id="inhoud">
    <HeroSection />
    <AboutSection />
    <ConductorSection />
    <VideoSection />
    <AgendaSection />
    <BookingSection />
    <JoinSection />
  </main>
  <ContactSection />
  <PaletteSwitcher />
</template>
