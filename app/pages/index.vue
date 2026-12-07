<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {})

// Cleaners & Helpers
const cleanString = (val: unknown): string => {
  if (typeof val !== 'string') return ''
  const res = val.trim().replace(/\s+/g, ' ')
  if (!res || res.toLowerCase() === 'n/a') return ''
  return res
}

const safeArray = <T = unknown>(val: unknown): T[] => {
  return Array.isArray(val) ? (val as T[] ) : []
}

const businessTitle = computed(() => cleanString(b.value?.title) || 'Dental Clinic')
const businessCategory = computed(() => cleanString(b.value?.category) || 'Healthcare')
const businessPhone = computed(() => cleanString(b.value?.phone))
const businessAddress = computed(() => {
  const addr = b.value?.complete_address
  if (addr && typeof addr === 'object') {
    const parts = [
      cleanString(addr.street),
      cleanString(addr.borough),
      cleanString(addr.city),
      cleanString(addr.postal_code)
    ].filter(Boolean)
    if (parts.length > 0) return parts.join(', ')
  }
  return cleanString(b.value?.address)
})

const city = computed(() => {
  const addr = b.value?.complete_address
  return cleanString(addr?.city) || 'Karachi'
})

// SEO & Metadata
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${businessTitle.value} | ${businessCategory.value} in ${city.value}`,
  description: `Professional dental and healthcare services at ${businessTitle.value} located in ${city.value}. Expert care and patient-focused solutions.`,
  ogTitle: `${businessTitle.value} | ${businessCategory.value}`,
  ogDescription: `Professional dental care at ${businessTitle.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${businessTitle.value}`,
  twitterDescription: `Professional dental care at ${businessTitle.value}.`
})

defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630,
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800,
  }
)

// Schema.org
useSchemaOrg([
  defineWebPage({
    name: businessTitle.value
  }),
  defineWebSite({
    name: businessTitle.value
  }),
  defineLocalBusiness({
    name: businessTitle.value,
    image: cleanString(b.value?.thumbnail),
    telephone: businessPhone.value,
    address: businessAddress.value,
    priceRange: cleanString(b.value?.price_range) || '$$'
  })
])

// Mobile Menu State
const mobileMenuOpen = ref(false)
const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}
const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}

// Contact Form State
const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formMessage = ref('')

const handleContactSubmit = () => {
  if (contactForm.value.website) {
    // Honeypot triggered silently
    formStatus.value = 'success'
    formMessage.value = 'Your message has been noted.'
    return
  }

  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const message = cleanString(contactForm.value.message)

  if (!name || !email || !message) {
    formStatus.value = 'error'
    formMessage.value = 'Please fill out all required fields.'
    return
  }

  formStatus.value = 'sending'

  // Determine recipient email
  const emails = safeArray<string>(b.value?.emails)
  const recipient = emails[0] || 'info@example.com'

  const subject = `Enquiry from ${name} via the website`
  const body = `Name: ${name}\nEmail: ${email}\nPhone: ${cleanString(contactForm.value.phone)}\n\nMessage:\n${message}`

  const mailtoUrl = `mailto:${encodeURIComponent(recipient)}?subject=${encodeURIComponent(subject)}&body=${encodeURIComponent(body)}`

  window.location.href = mailtoUrl

  formStatus.value = 'success'
  formMessage.value = `Your email app should have opened. If it did not, contact us directly at ${recipient}.`
}

// Map coordinates
const lat = computed(() => Number(b.value?.latitude) || 24.8200223)
const lng = computed(() => Number(b.value?.longtitude ?? b.value?.longitude) || 67.166858)
const mapEmbedUrl = computed(() => {
  return `https://maps.google.com/maps?q=${lat.value},${lng.value}&z=15&output=embed`
})
const mapDirectionsUrl = computed(() => {
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(businessAddress.value || businessTitle.value)}`
})

// Reviews compilation
const allReviews = computed(() => {
  const uReviews = safeArray<any>(b.value?.user_reviews)
  const uExt = safeArray<any>(b.value?.user_reviews_extended)
  const combined = [...uReviews, ...uExt]
  
  // Deduplicate by review_id
  const map = new Map()
  for (const r of combined) {
    const id = r.review_id || r.Name + r.published_at
    if (id && !map.has(id)) {
      map.set(id, r)
    }
  }
  return Array.from(map.values()).filter(r => cleanString(r.Description || r.text_original || r.text_translated))
})

// Open Hours handling
const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
const openHoursObj = computed(() => {
  const oh = b.value?.open_hours
  if (oh && typeof oh === 'object') return oh
  return {}
})

const currentDayName = ref('')
onMounted(() => {
  const todayIndex = new Date().getDay()
  // getDay(): 0 is Sunday, 1 is Monday...
  const mapIndexToDay = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  currentDayName.value = mapIndexToDay[todayIndex] || ''
})

// Gallery images
const galleryImages = computed(() => {
  const imgs = safeArray<any>(b.value?.images)
  const list: string[] = []
  for (const imgObj of imgs) {
    const url = cleanString(imgObj?.image)
    if (url) list.push(url)
  }
  const thumb = cleanString(b.value?.thumbnail)
  if (thumb && !list.includes(thumb)) {
    list.unshift(thumb)
  }
  return list.slice(0, 9)
})
</script>

<template>
  <div 
    class="min-h-screen bg-white text-neutral-900 antialiased selection:bg-teal-500 selection:text-white"
    style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #115e59;"
  >
    <!-- Skip Link -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900 shadow-md"
    >
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-neutral-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-lg shadow-xs group-hover:scale-105 transition-transform">
            {{ businessTitle.charAt(0) }}
          </div>
          <div>
            <span class="font-bold text-lg sm:text-xl tracking-tight text-neutral-900 block leading-tight">
              {{ businessTitle }}
            </span>
            <span class="text-xs text-neutral-500 font-medium">
              {{ businessCategory }}
            </span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 font-medium text-sm text-neutral-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#reviews" class="hover:text-(--brand) transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-(--brand) transition-colors">Hours</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <!-- Desktop Action -->
        <div class="hidden md:flex items-center gap-4">
          <a 
            v-if="businessPhone" 
            :href="`tel:${businessPhone}`"
            class="inline-flex items-center gap-2 text-sm font-semibold text-neutral-800 hover:text-(--brand) transition-colors"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ businessPhone }}</span>
          </a>
          <a 
            href="#contact" 
            class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark) shadow-xs transition-all hover:shadow-md"
          >
            Book Appointment
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <button 
          type="button"
          class="md:hidden p-2 rounded-lg text-neutral-600 hover:text-neutral-900 hover:bg-neutral-100 transition-colors"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Dropdown -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu" 
        class="md:hidden absolute top-full left-0 w-full bg-white border-b border-neutral-200 shadow-lg px-4 py-6 space-y-4"
      >
        <nav class="flex flex-col space-y-3 font-medium text-neutral-700">
          <a href="#about" @click="closeMobileMenu" class="p-2 rounded-lg hover:bg-neutral-50">About</a>
          <a href="#services" @click="closeMobileMenu" class="p-2 rounded-lg hover:bg-neutral-50">Services</a>
          <a href="#reviews" @click="closeMobileMenu" class="p-2 rounded-lg hover:bg-neutral-50">Reviews</a>
          <a href="#hours" @click="closeMobileMenu" class="p-2 rounded-lg hover:bg-neutral-50">Hours</a>
          <a href="#contact" @click="closeMobileMenu" class="p-2 rounded-lg hover:bg-neutral-50">Contact</a>
        </nav>
        <div class="pt-4 border-t border-neutral-100 flex flex-col gap-3">
          <a 
            v-if="businessPhone" 
            :href="`tel:${businessPhone}`"
            class="flex items-center gap-2 text-sm font-semibold text-neutral-800 p-2"
          >
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ businessPhone }}</span>
          </a>
          <a 
            href="#contact" 
            @click="closeMobileMenu"
            class="w-full text-center py-3 rounded-xl bg-(--brand) text-white font-medium text-sm hover:bg-(--brand-dark)"
          >
            Book Appointment
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32 bg-gradient-to-b from-(--brand-soft)/50 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-shield-check" class="size-3.5" />
                <span>Professional {{ businessCategory }}</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-neutral-900 tracking-tight text-balance">
                {{ businessTitle }}
              </h1>
              <p class="text-lg sm:text-xl text-neutral-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Providing expert dental care and treatments in {{ city }}. Dedicated to professional excellence, patient comfort, and exceptional clinical solutions.
              </p>
              
              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-2">
                <a 
                  href="#contact" 
                  class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-(--brand) text-white font-semibold text-base hover:bg-(--brand-dark) shadow-sm transition-all hover:shadow-md"
                >
                  Schedule an Appointment
                </a>
                <a 
                  href="#services" 
                  class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-white text-neutral-700 font-semibold text-base border border-neutral-300 hover:bg-neutral-50 transition-colors"
                >
                  Explore Services
                </a>
              </div>

              <!-- Rating Badge -->
              <div v-if="b?.review_rating" class="pt-6 flex items-center justify-center lg:justify-start gap-3">
                <div class="flex items-center text-amber-500">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                </div>
                <span class="text-sm font-semibold text-neutral-800">
                  {{ b.review_rating }} Rating <span v-if="b?.review_count" class="text-neutral-500 font-normal">({{ b.review_count }} verified reviews)</span>
                </span>
              </div>
            </div>

            <!-- Hero Image -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-4 bg-(--brand-soft) rounded-3xl transform -rotate-2 -z-10"></div>
                <img 
                  v-if="b?.thumbnail" 
                  :src="b.thumbnail" 
                  :alt="businessTitle"
                  fetchpriority="high"
                  loading="eager"
                  class="w-full h-80 sm:h-96 lg:h-[420px] object-cover rounded-2xl shadow-xl"
                />
                <div 
                  v-else 
                  class="w-full h-80 sm:h-96 lg:h-[420px] bg-neutral-100 rounded-2xl flex flex-col items-center justify-center text-neutral-400 p-8 text-center shadow-inner"
                >
                  <UIcon name="i-lucide-image" class="size-16 mb-2 opacity-50" />
                  <span class="text-sm font-medium">Clinic & Professional Care</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Quick Stats Bar -->
      <section class="border-y border-neutral-200 bg-neutral-50 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left">
            <div class="flex items-center gap-4 justify-center md:justify-start">
              <div class="size-12 rounded-xl bg-white shadow-xs flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-map-pin" class="size-6" />
              </div>
              <div>
                <p class="text-xs text-neutral-500 uppercase font-semibold">Location</p>
                <p class="text-sm font-medium text-neutral-800 line-clamp-1">{{ city }}</p>
              </div>
            </div>

            <div class="flex items-center gap-4 justify-center md:justify-start">
              <div class="size-12 rounded-xl bg-white shadow-xs flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-award" class="size-6" />
              </div>
              <div>
                <p class="text-xs text-neutral-500 uppercase font-semibold">Quality Care</p>
                <p class="text-sm font-medium text-neutral-800">Skilled Specialist</p>
              </div>
            </div>

            <div class="flex items-center gap-4 justify-center md:justify-start">
              <div class="size-12 rounded-xl bg-white shadow-xs flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-clock" class="size-6" />
              </div>
              <div>
                <p class="text-xs text-neutral-500 uppercase font-semibold">Consultation</p>
                <p class="text-sm font-medium text-neutral-800">Flexible Hours</p>
              </div>
            </div>

            <div class="flex items-center gap-4 justify-center md:justify-start">
              <div class="size-12 rounded-xl bg-white shadow-xs flex items-center justify-center text-(--brand)">
                <UIcon name="i-lucide-phone-call" class="size-6" />
              </div>
              <div>
                <p class="text-xs text-neutral-500 uppercase font-semibold">Get in Touch</p>
                <p class="text-sm font-medium text-neutral-800">{{ businessPhone || 'Available' }}</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                About The Practice
              </div>
              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
                Committed to your dental health and confident smile
              </h2>
              <p class="text-neutral-600 leading-relaxed text-lg">
                {{ cleanString(b?.description) || `${businessTitle} is a trusted healthcare provider in ${city}, offering professional dental services with an emphasis on patient comfort, transparency, and economical clinical solutions.` }}
              </p>
              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mt-1 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Highly Qualified Practitioners</h3>
                    <p class="text-sm text-neutral-600">Expert medical and dental expertise tailored to your needs.</p>
                  </div>
                </div>
                <div class="flex items-start gap-3">
                  <div class="size-6 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mt-1 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-neutral-900">Economical Solutions</h3>
                    <p class="text-sm text-neutral-600">Patient-first treatments focusing on honesty and cost-effective care.</p>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="bg-(--brand-soft) p-8 rounded-3xl text-center flex flex-col items-center justify-center h-64 shadow-xs">
                    <UIcon name="i-lucide-stethoscope" class="size-12 text-(--brand) mb-4" />
                    <span class="font-bold text-xl text-neutral-900">Expert Care</span>
                    <span class="text-sm text-neutral-600 mt-1">Professional dental surgery</span>
                  </div>
                  <div v-if="galleryImages[1]" class="overflow-hidden rounded-3xl h-48 shadow-xs">
                    <img :src="galleryImages[1]" alt="Clinic Image" class="w-full h-full object-cover" loading="lazy" />
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div v-if="galleryImages[0]" class="overflow-hidden rounded-3xl h-48 shadow-xs">
                    <img :src="galleryImages[0]" alt="Clinic Image" class="w-full h-full object-cover" loading="lazy" />
                  </div>
                  <div class="bg-neutral-900 text-white p-8 rounded-3xl text-center flex flex-col items-center justify-center h-64 shadow-xs">
                    <UIcon name="i-lucide-heart-handshake" class="size-12 text-teal-400 mb-4" />
                    <span class="font-bold text-xl text-white">Patient Focused</span>
                    <span class="text-sm text-neutral-400 mt-1">Dedicated to your wellbeing</span>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services / Offerings -->
      <section id="services" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Our Capabilities
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
              Professional Services & Healthcare
            </h2>
            <p class="text-neutral-600 text-lg">
              Dedicated clinical care tailored to ensure your optimal dental health and wellbeing.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-3xl border border-neutral-200 shadow-xs hover:shadow-md transition-shadow">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-activity" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900 mb-3">Dental Surgery</h3>
              <p class="text-neutral-600 leading-relaxed text-sm">
                Advanced surgical procedures performed with high precision, professional care, and patient comfort in mind.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-200 shadow-xs hover:shadow-md transition-shadow">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900 mb-3">Cosmetic & General Care</h3>
              <p class="text-neutral-600 leading-relaxed text-sm">
                Routine consultations, preventive care, and aesthetic treatments to maintain a healthy and confident smile.
              </p>
            </div>

            <div class="bg-white p-8 rounded-3xl border border-neutral-200 shadow-xs hover:shadow-md transition-shadow">
              <div class="size-12 rounded-2xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6">
                <UIcon name="i-lucide-badge-percent" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-neutral-900 mb-3">Economical Solutions</h3>
              <p class="text-neutral-600 leading-relaxed text-sm">
                Honest and transparent recommendations offering cost-effective treatment pathways for every patient.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length >= 2" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Gallery
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
              Clinic Views & Facility
            </h2>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx" 
              class="overflow-hidden rounded-2xl shadow-xs aspect-video bg-neutral-100 group"
            >
              <img 
                :src="img" 
                :alt="`${businessTitle} gallery image ${idx + 1}`"
                loading="lazy"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-neutral-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-teal-900/50 text-teal-300 text-xs font-semibold tracking-wide uppercase border border-teal-700/50">
                Why Choose Us
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold text-white tracking-tight">
                Trusted care built on honesty and professional expertise
              </h2>
              <p class="text-neutral-300 leading-relaxed">
                Patients consistently highlight our commitment to high qualification, transparent guidance, and affordable solutions.
              </p>
              <div class="pt-4">
                <a 
                  href="#contact" 
                  class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-teal-500 text-white font-semibold text-base hover:bg-teal-600 transition-colors shadow-sm"
                >
                  Book Your Visit Today
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-neutral-800 p-8 rounded-3xl border border-neutral-700">
                <div class="size-10 rounded-xl bg-teal-950 text-teal-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-user-check" class="size-5" />
                </div>
                <h3 class="font-bold text-lg mb-2 text-white">Highly Qualified Surgeon</h3>
                <p class="text-sm text-neutral-400">Led by qualified specialists combining medical degrees with advanced administrative and professional excellence.</p>
              </div>

              <div class="bg-neutral-800 p-8 rounded-3xl border border-neutral-700">
                <div class="size-10 rounded-xl bg-teal-950 text-teal-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-wallet" class="size-5" />
                </div>
                <h3 class="font-bold text-lg mb-2 text-white">Economical Solutions</h3>
                <p class="text-sm text-neutral-400">Committed to providing cost-effective treatments without compromising on the quality of healthcare.</p>
              </div>

              <div class="bg-neutral-800 p-8 rounded-3xl border border-neutral-700">
                <div class="size-10 rounded-xl bg-teal-950 text-teal-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-heart" class="size-5" />
                </div>
                <h3 class="font-bold text-lg mb-2 text-white">Patient Honesty</h3>
                <p class="text-sm text-neutral-400">Transparent diagnostics and honest recommendations tailored strictly to patient benefit.</p>
              </div>

              <div class="bg-neutral-800 p-8 rounded-3xl border border-neutral-700">
                <div class="size-10 rounded-xl bg-teal-950 text-teal-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <h3 class="font-bold text-lg mb-2 text-white">Convenient Location</h3>
                <p class="text-sm text-neutral-400">Easily accessible clinic location in {{ city }} with clear operating hours.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Patient Feedback
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
              Selected Reviews
            </h2>
            <div v-if="b?.review_rating" class="flex items-center justify-center gap-2 pt-2">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="font-bold text-neutral-900">{{ b.review_rating }} / 5.0</span>
              <span class="text-neutral-500">({{ b.review_count || allReviews.length }} reviews)</span>
            </div>
          </div>

          <div v-if="allReviews.length > 0" class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div 
              v-for="(rev, idx) in allReviews" 
              :key="rev.review_id || idx"
              class="bg-neutral-50 p-8 rounded-3xl border border-neutral-200 flex flex-col justify-between shadow-xs"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex text-amber-500">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-neutral-400">{{ rev.When || 'Verified patient' }}</span>
                </div>
                <p class="text-neutral-700 text-sm leading-relaxed italic">
                  "{{ cleanString(rev.Description || rev.text_original || rev.text_translated) || 'Excellent professional service.' }}"
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-neutral-200 flex items-center gap-3">
                <img 
                  v-if="rev.ProfilePicture" 
                  :src="rev.ProfilePicture" 
                  :alt="rev.Name || 'Patient'"
                  class="size-10 rounded-full object-cover"
                  loading="lazy"
                />
                <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) font-bold flex items-center justify-center text-sm">
                  {{ (rev.Name || 'P').charAt(0) }}
                </div>
                <div>
                  <p class="font-semibold text-sm text-neutral-900">{{ rev.Name || 'Anonymous Patient' }}</p>
                  <p class="text-xs text-neutral-500">Google Reviewer</p>
                </div>
              </div>
            </div>
          </div>

          <div v-else class="text-center text-neutral-500 py-12">
            <p>No reviews available to display at this moment.</p>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Schedule
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
              Opening Hours
            </h2>
            <p class="text-neutral-600">
              Visit our clinic during consultation hours. Appointments recommended.
            </p>
          </div>

          <div class="bg-white rounded-3xl border border-neutral-200 overflow-hidden shadow-xs">
            <div class="divide-y divide-neutral-100">
              <div 
                v-for="day in daysOfWeek" 
                :key="day"
                class="flex items-center justify-between px-6 py-4 sm:px-8"
                :class="{ 'bg-(--brand-soft)/40 font-semibold': currentDayName === day }"
              >
                <div class="flex items-center gap-3">
                  <span class="text-neutral-900">{{ day }}</span>
                  <span v-if="currentDayName === day" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-medium">Today</span>
                </div>
                <div class="text-neutral-600 text-sm">
                  <template v-if="openHoursObj[day]">
                    <span v-for="(slot, sIdx) in safeArray<string>(openHoursObj[day])" :key="sIdx" class="block sm:inline sm:mr-3">
                      {{ slot }}
                    </span>
                  </template>
                  <span v-else class="text-neutral-400">Closed</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section v-if="businessAddress" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                Find Us
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
                Our Location & Contact
              </h2>
              <p class="text-neutral-600 leading-relaxed">
                {{ businessAddress }}
              </p>

              <div class="space-y-4 pt-2">
                <div v-if="businessPhone" class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-neutral-500 uppercase font-semibold">Phone</p>
                    <a :href="`tel:${businessPhone}`" class="text-sm font-semibold text-neutral-900 hover:text-(--brand)">{{ businessPhone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map" class="size-5" />
                  </div>
                  <div>
                    <p class="text-xs text-neutral-500 uppercase font-semibold">Directions</p>
                    <a :href="mapDirectionsUrl" target="_blank" rel="noopener noreferrer" class="text-sm font-semibold text-(--brand) hover:underline">Open in Google Maps</a>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="w-full h-96 rounded-3xl overflow-hidden border border-neutral-200 shadow-xs">
                <iframe 
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact & Form Section -->
      <section id="contact" class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                Get in Touch
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
                Send an Enquiry or Book an Appointment
              </h2>
              <p class="text-neutral-600 leading-relaxed">
                Have questions about our treatments or want to schedule a visit? Fill out the form and we will be happy to assist you.
              </p>

              <div class="space-y-4 pt-4 border-t border-neutral-200">
                <div v-if="businessPhone" class="flex items-center gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-(--brand)" />
                  <span class="text-sm font-medium text-neutral-800">{{ businessPhone }}</span>
                </div>
                <div v-if="businessAddress" class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) mt-0.5" />
                  <span class="text-sm font-medium text-neutral-800">{{ businessAddress }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-3xl border border-neutral-200 shadow-xs">
                <form @submit.prevent="handleContactSubmit" class="space-y-6">
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-field">Website</label>
                    <input type="text" id="website-field" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div class="space-y-2">
                      <label for="contact-name" class="block text-sm font-semibold text-neutral-800">Your Name <span class="text-red-500">*</span></label>
                      <input 
                        type="text" 
                        id="contact-name"
                        v-model="contactForm.name"
                        required
                        maxlength="100"
                        autocomplete="name"
                        placeholder="John Doe"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:border-(--brand) focus:ring-1 focus:ring-(--brand) outline-hidden text-sm bg-neutral-50/50"
                      />
                    </div>

                    <div class="space-y-2">
                      <label for="contact-email" class="block text-sm font-semibold text-neutral-800">Email Address <span class="text-red-500">*</span></label>
                      <input 
                        type="email" 
                        id="contact-email"
                        v-model="contactForm.email"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="john@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:border-(--brand) focus:ring-1 focus:ring-(--brand) outline-hidden text-sm bg-neutral-50/50"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="contact-phone" class="block text-sm font-semibold text-neutral-800">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="contact-phone"
                      v-model="contactForm.phone"
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="+92 300 0000000"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:border-(--brand) focus:ring-1 focus:ring-(--brand) outline-hidden text-sm bg-neutral-50/50"
                    />
                  </div>

                  <div class="space-y-2">
                    <label for="contact-message" class="block text-sm font-semibold text-neutral-800">Message <span class="text-red-500">*</span></label>
                    <textarea 
                      id="contact-message"
                      v-model="contactForm.message"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="How can we help you?"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:border-(--brand) focus:ring-1 focus:ring-(--brand) outline-hidden text-sm bg-neutral-50/50"
                    ></textarea>
                  </div>

                  <div>
                    <button 
                      type="submit"
                      class="w-full py-4 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) shadow-sm transition-all hover:shadow-md cursor-pointer"
                    >
                      Send Message via Email App
                    </button>
                    <p class="text-xs text-neutral-500 text-center mt-3">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                  <div v-if="formMessage" aria-live="polite" class="p-4 rounded-xl bg-(--brand-soft) text-(--brand-ink) text-sm font-medium">
                    {{ formMessage }}
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-neutral-900 text-white border-t border-neutral-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-16">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-12">
          <div class="space-y-4 md:col-span-2">
            <span class="font-bold text-xl text-white block">
              {{ businessTitle }}
            </span>
            <p class="text-neutral-400 text-sm max-w-sm">
              Professional {{ businessCategory.toLowerCase() }} services in {{ city }}. Dedicated to clinical expertise and patient wellbeing.
            </p>
            <p class="text-xs text-neutral-500">
              &copy; {{ new Date().getFullYear() }} {{ businessTitle }}. All rights reserved.
            </p>
          </div>

          <div class="space-y-4">
            <h3 class="font-semibold text-sm text-neutral-200 uppercase tracking-wider">Quick Links</h3>
            <ul class="space-y-2 text-sm text-neutral-400">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h3 class="font-semibold text-sm text-neutral-200 uppercase tracking-wider">Contact Info</h3>
            <ul class="space-y-2 text-sm text-neutral-400">
              <li v-if="businessPhone">Phone: <a :href="`tel:${businessPhone}`" class="text-white hover:underline">{{ businessPhone }}</a></li>
              <li v-if="businessAddress">Address: {{ businessAddress }}</li>
            </ul>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full bg-white/95 backdrop-blur-md border-t border-neutral-200 p-3 z-30 flex items-center gap-3 pb-[env(safe-area-inset-bottom)]">
      <a 
        v-if="businessPhone" 
        :href="`tel:${businessPhone}`"
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl bg-neutral-100 text-neutral-900 font-semibold text-sm hover:bg-neutral-200 transition-colors"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 inline-flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-semibold text-sm hover:bg-(--brand-dark) transition-colors shadow-xs"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>
  </div>
</template>
