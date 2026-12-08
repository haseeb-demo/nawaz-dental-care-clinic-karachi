<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO Metadata
const title = computed(() => `${b.value?.title || 'Dental Clinic'} | Dental Clinic in Karachi`)
const description = computed(() => `Visit Nawaz Dental Care Clinic in Karachi for professional dental services. Highly rated by our patients for quality care and a clean environment. Book your visit today.`)

useSeoMeta({
  title: title.value,
  description: description.value,
  ogTitle: title.value,
  ogDescription: description.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: title.value,
  twitterDescription: description.value
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

useSchemaOrg([
  defineLocalBusiness({
    name: b.value?.title || 'Nawaz Dental Care Clinic',
    image: b.value?.thumbnail || undefined,
    telephone: b.value?.phone || undefined,
    address: {
      streetAddress: b.value?.complete_address?.street || undefined,
      addressLocality: b.value?.complete_address?.city || undefined,
      addressCountry: b.value?.complete_address?.country || undefined
    },
    geo: {
      latitude: b.value?.latitude || undefined,
      longitude: b.value?.longitude || undefined
    }
  })
])

// CSS Variables for Brand
const brandColor = '#0891b2' // Cyan-600
const brandDark = '#0e7490'
const brandSoft = '#e0f2fe'
const brandInk = '#155e75'

// Helpers
function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  return result.toLowerCase() === 'n/a' ? '' : result
}

// Navigation
const isMobileMenuOpen = ref(false)
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Contact', href: '#contact' }
]

// Contact Form State
const form = ref({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success'>('idle')

const submitForm = () => {
  if (form.value.website) return // Honeypot
  status.value = 'sending'
  const mailto = `mailto:${encodeURIComponent(b.value?.emails?.[0] || 'info@nawazdental.com')}?subject=${encodeURIComponent('Enquiry from ' + form.value.name)}&body=${encodeURIComponent(`Name: ${form.value.name}\nEmail: ${form.value.email}\nPhone: ${form.value.phone}\n\nMessage:\n${form.value.message}`)}`
  window.location.href = mailto
  status.value = 'success'
}

const currentYear = new Date().getFullYear()
</script>

<template>
  <div
    class="min-h-screen bg-white text-gray-900"
    :style="{ '--brand': brandColor, '--brand-dark': brandDark, '--brand-soft': brandSoft, '--brand-ink': brandInk }"
  >
    <a href="#main" class="sr-only focus:not-sr-only focus:fixed focus:z-50 focus:p-4 bg-white">Skip to content</a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white border-b border-gray-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <span class="font-bold text-xl text-(--brand-ink)">{{ b?.title || 'Dental Clinic' }}</span>
        <div class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.name" :href="link.href" class="text-sm font-medium hover:text-(--brand)">{{ link.name }}</a>
          <UButton :to="`tel:${b?.phone}`" color="cyan" variant="solid">Call Now</UButton>
        </div>
        <button class="md:hidden p-2" @click="isMobileMenuOpen = !isMobileMenuOpen" aria-label="Menu" :aria-expanded="isMobileMenuOpen">
          <UIcon name="i-lucide-menu" class="size-6" />
        </button>
      </nav>
    </header>

    <!-- Mobile Menu -->
    <div v-if="isMobileMenuOpen" class="md:hidden fixed inset-0 z-50 bg-white p-4">
      <div class="flex justify-end p-2"><button @click="isMobileMenuOpen = false"><UIcon name="i-lucide-x" class="size-6"/></button></div>
      <div class="flex flex-col gap-4 mt-8">
        <a v-for="link in navLinks" :key="link.name" :href="link.href" @click="isMobileMenuOpen = false" class="text-lg p-2 text-center border-b">{{ link.name }}</a>
      </div>
    </div>

    <main id="main">
      <!-- Hero -->
      <section class="max-w-7xl mx-auto px-4 py-20 md:py-32 grid md:grid-cols-2 gap-12 items-center">
        <div>
          <h1 class="text-5xl md:text-6xl font-extrabold text-gray-900 leading-tight mb-6">Professional Dental Care in Karachi</h1>
          <p class="text-xl text-gray-600 mb-8">Trusted by our patients for quality service, precision, and a comfortable experience.</p>
          <div class="flex gap-4">
            <UButton :to="`tel:${b?.phone}`" size="xl" variant="solid" color="cyan">Call {{ b?.phone }}</UButton>
          </div>
        </div>
        <img :src="b?.thumbnail" alt="Dental Clinic" class="rounded-2xl shadow-lg w-full aspect-video object-cover" decoding="async" fetchpriority="high" referrerpolicy="no-referrer">
      </section>

      <!-- Services -->
      <section id="services" class="bg-(--brand-soft) py-20">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12">Our Services</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div class="p-6 bg-white rounded-xl shadow-sm">
              <UIcon name="i-lucide-check-circle" class="size-8 text-(--brand) mb-4" />
              <h3 class="font-bold text-xl mb-2">Root Canal Treatments</h3>
              <p class="text-gray-600">Expert care for your dental health with professional sterilization standards.</p>
            </div>
            <div class="p-6 bg-white rounded-xl shadow-sm">
              <UIcon name="i-lucide-check-circle" class="size-8 text-(--brand) mb-4" />
              <h3 class="font-bold text-xl mb-2">General Dentistry</h3>
              <p class="text-gray-600">Comprehensive dental services provided by experienced professionals.</p>
            </div>
            <div class="p-6 bg-white rounded-xl shadow-sm">
              <UIcon name="i-lucide-check-circle" class="size-8 text-(--brand) mb-4" />
              <h3 class="font-bold text-xl mb-2">Hygienic Environment</h3>
              <p class="text-gray-600">We prioritize patient safety through rigorous sterilization and clinic hygiene.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="max-w-7xl mx-auto px-4 py-20">
        <h2 class="text-3xl font-bold mb-12">Selected reviews ({{ b?.review_count || 0 }})</h2>
        <div class="grid md:grid-cols-2 gap-8">
          <div v-for="review in (b?.user_reviews || []).slice(0, 4)" :key="review.review_id" class="p-6 border rounded-xl">
            <div class="flex items-center gap-4 mb-4">
              <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
              <div>
                <p class="font-bold">{{ review.Name }}</p>
                <p class="text-sm text-gray-500">{{ review.When }}</p>
              </div>
            </div>
            <p class="text-gray-700 italic line-clamp-4">{{ review.text_original || review.Description }}</p>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="bg-gray-50 py-20">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-12">
          <div>
            <h2 class="text-3xl font-bold mb-6">Contact Us</h2>
            <div class="space-y-4">
              <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.address }}</p>
              <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone }}</p>
            </div>
          </div>
          <form @submit.prevent="submitForm" class="bg-white p-8 rounded-xl shadow-sm space-y-4">
            <div class="flex flex-col gap-2">
              <label for="name">Name</label>
              <input id="name" v-model="form.name" required class="p-2 border rounded" placeholder="Your Name">
            </div>
            <div class="flex flex-col gap-2">
              <label for="email">Email</label>
              <input id="email" v-model="form.email" type="email" required class="p-2 border rounded" placeholder="you@email.com">
            </div>
            <div class="flex flex-col gap-2">
              <label for="message">Message</label>
              <textarea id="message" v-model="form.message" required class="p-2 border rounded h-32" placeholder="How can we help?"></textarea>
            </div>
            <input v-model="form.website" type="text" tabindex="-1" aria-hidden="true" class="hidden">
            <UButton type="submit" variant="solid" color="cyan" :disabled="status === 'sending'">
              {{ status === 'sending' ? 'Sending...' : 'Open Email App to Send' }}
            </UButton>
            <p class="text-sm text-gray-500">This form opens your email app with your message ready to send.</p>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-12 text-center text-sm text-gray-500 border-t">
      <p>&copy; {{ currentYear }} {{ b?.title || 'Dental Clinic' }}. All rights reserved.</p>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white border-t p-4 flex gap-4 pb-[env(safe-area-inset-bottom)] z-50">
      <UButton :to="`tel:${b?.phone}`" class="grow justify-center" variant="solid" color="cyan">Call</UButton>
      <UButton :to="b?.link" target="_blank" class="grow justify-center" variant="outline" color="cyan">Directions</UButton>
    </div>
  </div>
</template>

<style>
.scroll-smooth { scroll-behavior: smooth; }
</style>
