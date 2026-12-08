<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const { data: live } = await useFetch('/api/info.json', { default: () => null })
const b = computed(() => live.value || {})

// Normalize data
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  return val.trim().replace(/\s+/g, ' ')
}

const businessName = computed(() => cleanString(b.value?.title) || 'Dental Clinic')
const category = computed(() => cleanString(b.value?.category) || 'Dental Clinic')
const address = computed(() => cleanString(b.value?.address))
const phone = computed(() => cleanString(b.value?.phone))

// SEO & Schema
useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: `${businessName.value} | ${category.value} in ${b.value?.complete_address?.city || 'Karachi'}`,
  meta: [
    { name: 'description', content: `Professional dental care services at ${businessName.value}. Visit us at ${address.value || 'Karachi'}.` }
  ]
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Contact Form State
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function handleSubmit() {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const mailto = `mailto:${b.value?.emails?.[0] || 'info@dardentalart.com'}?subject=${encodeURIComponent('Enquiry via Website')}&body=${encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)}`
  window.location.href = mailto
  status.value = 'success'
}

const isMenuOpen = ref(false)
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900" style="--brand: #0ea5e9; --brand-dark: #0284c7; --brand-soft: #f0f9ff; --brand-ink: #0369a1;">
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-sm border-b border-slate-200">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#skip" class="sr-only">Skip to content</a>
        <span class="font-bold text-xl tracking-tight text-slate-900">{{ businessName }}</span>
        
        <div class="hidden md:flex gap-6 items-center">
          <a href="#about" class="text-sm font-medium text-slate-600 hover:text-(--brand)">About</a>
          <a href="#location" class="text-sm font-medium text-slate-600 hover:text-(--brand)">Location</a>
          <a href="#contact" class="bg-(--brand) text-white px-4 py-2 rounded-md text-sm font-semibold hover:bg-(--brand-dark)">Contact Us</a>
        </div>
      </nav>
    </header>

    <main id="skip">
      <!-- Hero -->
      <section class="py-20 px-4 text-center">
        <h1 class="text-4xl sm:text-5xl font-extrabold text-slate-900 mb-6">{{ businessName }}</h1>
        <p class="text-lg text-slate-600 max-w-2xl mx-auto mb-8">Professional dental care in the heart of Karachi. Providing quality treatments with a focus on patient comfort.</p>
        <div class="flex gap-4 justify-center">
          <a href="tel:923022720620" class="bg-(--brand) text-white px-6 py-3 rounded-lg font-bold hover:bg-(--brand-dark)">Call Now</a>
          <a href="#contact" class="bg-slate-100 text-slate-900 px-6 py-3 rounded-lg font-bold hover:bg-slate-200">Send Enquiry</a>
        </div>
      </section>

      <!-- About & Location -->
      <section id="about" class="py-16 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-4">Quality Dental Art</h2>
            <p class="text-slate-600 leading-relaxed">We provide comprehensive dental services tailored to your individual needs. Our clinic is committed to maintaining the highest standards of oral hygiene and care for all patients.</p>
          </div>
          <div id="location">
            <h2 class="text-3xl font-bold mb-4">Location</h2>
            <p class="text-slate-600 mb-2">{{ address }}</p>
            <a v-if="b?.link" :href="b.link" target="_blank" class="text-(--brand) font-semibold underline">View on Maps</a>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-16 px-4 max-w-4xl mx-auto">
        <h2 class="text-3xl font-bold mb-8 text-center">Contact Us</h2>
        <div class="grid md:grid-cols-2 gap-12 bg-white p-8 rounded-xl shadow-sm border border-slate-100">
          <div class="space-y-4">
            <p class="font-semibold text-slate-900">Get in touch with our team.</p>
            <p class="text-slate-600 text-sm">Need an appointment or have a question? Fill out the form and your email app will open ready to send.</p>
            <div class="text-sm">Phone: <a :href="`tel:${phone}`" class="text-(--brand)">{{ phone }}</a></div>
          </div>
          
          <form @submit.prevent="handleSubmit" class="space-y-4">
            <input type="hidden" name="website" tabindex="-1" v-model="form.website" aria-hidden="true" />
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="form.name" required class="w-full border rounded p-2" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="form.email" type="email" required class="w-full border rounded p-2" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="form.message" required class="w-full border rounded p-2 h-24"></textarea>
            </div>
            <button type="submit" :disabled="status === 'sending'" class="w-full bg-(--brand) text-white py-3 rounded-lg font-bold">
              {{ status === 'sending' ? 'Sending...' : 'Open Email App' }}
            </button>
            <p v-if="status === 'success'" class="text-sm text-green-600 text-center">Your email app should have opened.</p>
          </form>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-12 text-center">
      <p class="text-sm">&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
    </footer>

    <!-- Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)]">
      <a :href="`tel:${phone}`" class="flex-1 text-center bg-(--brand) text-white py-3 rounded font-bold">Call Now</a>
      <a href="#contact" class="flex-1 text-center bg-slate-100 py-3 rounded font-bold">Enquire</a>
    </div>
  </div>
</template>

<style>
  html { scroll-behavior: smooth; }
</style>
