<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawInfo } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawInfo.value || {})

function cleanString(value: unknown): string {
  if (typeof value !== 'string') return ''
  const result = value.trim().replace(/\s+/g, ' ')
  if (!result || result.toLowerCase() === 'n/a') return ''
  return result
}

function safeArray<T = unknown>(value: unknown): T[] {
  return Array.isArray(value) ? (value as T[]): []
}

function safeNumber(value: unknown): number | null {
  if (value === null || value === undefined || value === '') return null
  const num = Number(value)
  return Number.isFinite(num) ? num : null
}

const bizTitle = computed(() => cleanString(b.value?.title) || 'Photography By Sufian')
const bizCategory = computed(() => cleanString(b.value?.category) || 'Wedding Photographer')
const bizPhone = computed(() => cleanString(b.value?.phone) || '+92 344 5271525')
const bizWebsite = computed(() => cleanString(b.value?.web_site))
const bizThumbnail = computed(() => cleanString(b.value?.thumbnail) || 'https://lh3.googleusercontent.com/grass-cs/AABkmLfVd3u2Fpa573p7Isb4lLq4dYjZHWwu3IgJbz6UuwnnNw3IHrPLO7k52MQZAynY2hWy-P3BS03H4e2zHO9qqyQd2I-Q0PkoH_IyZFSbOVuxmCpKwIz9Q2cdYdrC3UxJ059SoBQ=w408-h408-k-no')

const addr = computed(() => b.value?.complete_address || {})
const city = computed(() => cleanString(addr.value?.city) || 'Islamabad')
const street = computed(() => cleanString(addr.value?.street) || 'The Centaurus Mall, Jinnah Avenue')
const fullAddress = computed(() => cleanString(b.value?.address) || `${street.value}, ${city.value}`)

const reviewCount = computed(() => safeNumber(b.value?.review_count) || 82)
const reviewRating = computed(() => safeNumber(b.value?.review_rating) || 5.0)

const categories = computed(() => safeArray<string>(b.value?.categories))
const aboutSections = computed(() => safeArray<any>(b.value?.about))

const rawReviews = computed(() => safeArray<any>(b.value?.user_reviews))
const reviews = computed(() => {
  return rawReviews.value
    .filter(r => cleanString(r?.Description || r?.text_original))
    .slice(0, 6)
})

const galleryImages = computed(() => {
  const imgs: string[] = []
  if (bizThumbnail.value) imgs.push(bizThumbnail.value)
  for (const r of rawReviews.value) {
    if (Array.isArray(r?.Images)) {
      for (const img of r.Images) {
        if (typeof img === 'string' && img.trim()) imgs.push(img.trim())
      }
    }
  }
  return Array.from(new Set(imgs)).slice(0, 9)
})

const latitude = computed(() => safeNumber(b.value?.latitude) || 33.7079451)
const longitude = computed(() => safeNumber(b.value?.longitude) || safeNumber(b.value?.longtitude) || 73.0500348)

const mapEmbedUrl = computed(() => {
  const lat = latitude.value
  const lng = longitude.value
  if (lat && lng) {
    return `https://maps.google.com/maps?q=${lat},${lng}&t=&z=15&ie=UTF8&iwloc=&output=embed`
  }
  return `https://maps.google.com/maps?q=${encodeURIComponent(fullAddress.value)}&t=&z=15&ie=UTF8&iwloc=&output=embed`
})

const directionsUrl = computed(() => {
  const lat = latitude.value
  const lng = longitude.value
  if (lat && lng) {
    return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(fullAddress.value)}`
})

const seoTitle = computed(() => `${bizTitle.value} | ${bizCategory.value} in ${city.value}`)
const seoDescription = computed(() => `Professional wedding and commercial photography services in ${city.value}. Led by Sufian, capturing timeless memories with 5-star rated expertise.`)

useSeoMeta({
  title: seoTitle.value,
  description: seoDescription.value,
  ogTitle: seoTitle.value,
  ogDescription: seoDescription.value,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle.value,
  twitterDescription: seoDescription.value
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

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSchemaOrg([
  defineLocalBusiness({
    name: bizTitle.value,
    image: bizThumbnail.value,
    telephone: bizPhone,
    address: {
      streetAddress: street.value,
      addressLocality: city.value,
      postalCode: cleanString(addr.value?.postal_code) || '44220',
      addressCountry: cleanString(addr.value?.country) || 'PK'
    },
    geo: {
      latitude: latitude.value,
      longitude: longitude.value
    },
    priceRange: '$$',
    aggregateRating: {
      ratingValue: reviewRating.value,
      reviewCount: reviewCount.value
    }
  })
])

const mobileMenuOpen = ref(false)
function closeMobileMenu() {
  mobileMenuOpen.value = false
}

const contactForm = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrorMsg = ref('')

function handleContactSubmit(e: Event) {
  e.preventDefault()
  formErrorMsg.value = ''

  const name = cleanString(contactForm.value.name)
  const email = cleanString(contactForm.value.email)
  const phone = cleanString(contactForm.value.phone)
  const message = cleanString(contactForm.value.message)
  const honeypot = contactForm.value.website

  if (honeypot) {
    formStatus.value = 'success'
    return
  }

  if (!name) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please provide your name.'
    return
  }

  if (!email || !email.includes('@') || !email.includes('.')) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please provide a valid email address.'
    return
  }

  if (!message) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Please enter a message for your enquiry.'
    return
  }

  if (name.length > 100 || email.length > 254 || phone.length > 30 || message.length > 2000) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Input exceeds allowed character limits.'
    return
  }

  formStatus.value = 'sending'

  const recipientEmail = 'sufian@example.com' 
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(`Name: ${name}\nEmail: ${email}\nPhone: ${phone || 'Not provided'}\n\nMessage:\n${message}`)
  
  const mailtoLink = `mailto:${recipientEmail}?subject=${subject}&body=${body}`

  try {
    window.location.href = mailtoLink
    formStatus.value = 'success'
  } catch (err) {
    formStatus.value = 'error'
    formErrorMsg.value = 'Could not open email application automatically. Please reach us directly.'
  }
}

const todayName = ref('')
onMounted(() => {
  try {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    const tz = cleanString(b.value?.timezone) || 'Asia/Karachi'
    const formatter = new Intl.DateTimeFormat('en-US', { timeZone: tz, weekday: 'long' })
    todayName.value = formatter.format(new Date())
  } catch {
    const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
    todayName.value = days[new Date().getDay()]
  }
})

const hoursList = computed(() => {
  const oh = b.value?.open_hours
  const days = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']
  if (!oh || typeof oh !== 'object') {
    return days.map(d => ({ day: d, times: ['Open 24 hours'] }))
  }
  return days.map(d => {
    const val = oh[d]
    let times = ['Open 24 hours']
    if (Array.isArray(val) && val.length > 0) {
      times = val.map(v => cleanString(v)).filter(Boolean)
    } else if (typeof val === 'string' && val.trim()) {
      times = [val.trim()]
    }
    return { day: d, times }
  })
})
</script>

<template>
  <div class="min-h-dvh bg-white text-neutral-900 font-sans antialiased selection:bg-amber-100 selection:text-amber-900" style="--brand: #b45309; --brand-dark: #92400e; --brand-soft: #fef3c7; --brand-ink: #78350f;">
    
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-neutral-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-neutral-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-full bg-neutral-900 text-white flex items-center justify-center font-serif font-bold text-lg shadow-xs group-hover:bg-(--brand) transition-colors">
            {{ bizTitle.charAt(0) }}
          </div>
          <div class="flex flex-col">
            <span class="font-serif font-semibold text-lg sm:text-xl tracking-tight text-neutral-900 leading-snug">
              {{ bizTitle }}
            </span>
            <span class="text-xs text-neutral-500 font-medium tracking-wide uppercase">
              {{ bizCategory }}
            </span>
          </div>
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-neutral-600">
          <a href="#about" class="hover:text-neutral-900 transition-colors">About</a>
          <a href="#services" class="hover:text-neutral-900 transition-colors">Services</a>
          <a href="#gallery" class="hover:text-neutral-900 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-neutral-900 transition-colors">Reviews</a>
          <a href="#contact" class="hover:text-neutral-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="`tel:${bizPhone}`" class="inline-flex items-center gap-2 text-sm font-semibold text-neutral-800 hover:text-(--brand) transition-colors px-3 py-2">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>{{ bizPhone }}</span>
          </a>
          <UButton 
            to="#contact" 
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-5 py-2.5 rounded-full shadow-xs transition-all active:scale-95"
          >
            Enquire Now
          </UButton>
        </div>

        <button 
          type="button"
          class="md:hidden p-2 rounded-lg text-neutral-700 hover:bg-neutral-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          @click="mobileMenuOpen = !mobileMenuOpen"
          aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" id="mobile-menu" class="md:hidden border-b border-neutral-100 bg-white px-4 pt-2 pb-6 space-y-3">
        <a 
          href="#about" 
          @click="closeMobileMenu"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
        >
          About
        </a>
        <a 
          href="#services" 
          @click="closeMobileMenu"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
        >
          Services
        </a>
        <a 
          href="#gallery" 
          @click="closeMobileMenu"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
        >
          Gallery
        </a>
        <a 
          href="#reviews" 
          @click="closeMobileMenu"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
        >
          Reviews
        </a>
        <a 
          href="#contact" 
          @click="closeMobileMenu"
          class="block py-2 text-base font-medium text-neutral-700 hover:text-(--brand)"
        >
          Contact
        </a>
        <div class="pt-4 border-t border-neutral-100 flex flex-col gap-3">
          <a :href="`tel:${bizPhone}`" class="flex items-center justify-center gap-2 w-full py-3 rounded-xl bg-neutral-50 text-neutral-900 font-semibold text-sm">
            <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
            <span>Call {{ bizPhone }}</span>
          </a>
          <UButton 
            to="#contact" 
            @click="closeMobileMenu"
            class="w-full justify-center bg-(--brand) hover:bg-(--brand-dark) text-white font-medium py-3 rounded-xl shadow-xs"
          >
            Enquire Now
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 lg:pt-20 lg:pb-32 bg-neutral-900 text-white">
        <div class="absolute inset-0 z-0 opacity-40 mix-blend-overlay">
          <img 
            :src="bizThumbnail" 
            alt="Hero background" 
            class="w-full h-full object-cover"
            loading="eager"
            fetchpriority="high"
            referrerpolicy="no-referrer"
          />
        </div>
        <div class="absolute inset-0 bg-gradient-to-t from-neutral-950 via-neutral-900/80 to-neutral-900/40 z-0"></div>

        <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/10 backdrop-blur-md text-amber-300 text-xs font-semibold tracking-wide uppercase border border-white/10">
                <UIcon name="i-lucide-award" class="size-4" />
                <span>{{ reviewRating.toFixed(1) }} Star Rated • {{ reviewCount }} Verified Reviews</span>
              </div>

              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight leading-[1.1] text-balance">
                {{ bizTitle }}
              </h1>

              <p class="text-lg sm:text-xl text-neutral-300 font-light max-w-2xl mx-auto lg:mx-0 text-pretty leading-relaxed">
                Capturing the most important moments of your life with professional elegance, natural artistry, and uncompromised cinematic quality in {{ city }}.
              </p>

              <div class="flex flex-wrap items-center justify-center lg:justify-start gap-4 pt-2">
                <UButton 
                  to="#contact" 
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-8 py-4 rounded-full shadow-lg transition-all text-base"
                >
                  Book Consultation
                </UButton>
                <UButton 
                  to="#gallery" 
                  variant="outline" 
                  class="border-white/30 text-white hover:bg-white/10 font-medium px-8 py-4 rounded-full transition-all text-base"
                >
                  View Gallery
                </UButton>
              </div>

              <div class="pt-6 flex items-center justify-center lg:justify-start gap-6 text-xs text-neutral-400 font-medium">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span>{{ city }} & Surrounding Areas</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-400" />
                  <span>Professional & Cooperative</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-1 rounded-3xl bg-gradient-to-r from-amber-500 to-amber-700 opacity-30 blur-xl"></div>
                <div class="relative rounded-2xl overflow-hidden shadow-2xl border border-white/10 bg-neutral-800 aspect-[4/5]">
                  <img 
                    :src="bizThumbnail" 
                    :alt="bizTitle"
                    class="w-full h-full object-cover"
                    loading="eager"
                    referrerpolicy="no-referrer"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-neutral-950/80 via-transparent to-transparent flex flex-col justify-end p-6">
                    <div class="inline-block px-3 py-1 bg-white/20 backdrop-blur-md rounded-lg text-xs font-semibold w-fit mb-2 text-white">
                      Featured Work
                    </div>
                    <p class="text-sm text-neutral-200 font-medium">
                      Timeless frames crafted with dedication and authentic emotion.
                    </p>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Highlights Bar -->
      <section class="border-b border-neutral-200 bg-neutral-50 py-8">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            
            <div class="p-4 bg-white rounded-xl shadow-2xs border border-neutral-100 flex flex-col items-center justify-center">
              <div class="flex items-center gap-1 text-amber-500 mb-1">
                <UIcon name="i-lucide-star" class="size-5 fill-current" />
                <span class="font-bold text-lg text-neutral-900">{{ reviewRating.toFixed(1) }}</span>
              </div>
              <span class="text-xs text-neutral-500 font-medium">Google Rating ({{ reviewCount }} reviews)</span>
            </div>

            <div class="p-4 bg-white rounded-xl shadow-2xs border border-neutral-100 flex flex-col items-center justify-center">
              <div class="flex items-center gap-1 text-(--brand) mb-1">
                <UIcon name="i-lucide-camera" class="size-5" />
                <span class="font-bold text-lg text-neutral-900">Expert</span>
              </div>
              <span class="text-xs text-neutral-500 font-medium">Wedding & Commercial</span>
            </div>

            <div class="p-4 bg-white rounded-xl shadow-2xs border border-neutral-100 flex flex-col items-center justify-center">
              <div class="flex items-center gap-1 text-emerald-600 mb-1">
                <UIcon name="i-lucide-map-pin" class="size-5" />
                <span class="font-bold text-lg text-neutral-900">{{ city }}</span>
              </div>
              <span class="text-xs text-neutral-500 font-medium">Based in Centaurus Mall</span>
            </div>

            <div class="p-4 bg-white rounded-xl shadow-2xs border border-neutral-100 flex flex-col items-center justify-center">
              <div class="flex items-center gap-1 text-indigo-600 mb-1">
                <UIcon name="i-lucide-clock" class="size-5" />
                <span class="font-bold text-lg text-neutral-900">Always</span>
              </div>
              <span class="text-xs text-neutral-500 font-medium">Responsive & Dedicated</span>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                About The Studio
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
                Preserving genuine moments into lifelong treasures
              </h2>
              <p class="text-neutral-600 leading-relaxed text-base sm:text-lg">
                Led by Sufian, Photography By Sufian is a premier creative service based in {{ city }}, specializing in high-end wedding photography, commercial shoots, event planning, and cinematic videography. We focus on capturing natural expressions, authentic emotions, and stunning details without awkward staging.
              </p>
              <p class="text-neutral-600 leading-relaxed text-base">
                Whether you are celebrating your Nikah, Barat, or a significant graduation milestone, our approach ensures you feel comfortable and relaxed while we craft breathtaking visual memories.
              </p>

              <div v-if="aboutSections.length > 0" class="pt-4 space-y-4">
                <h3 class="text-sm font-semibold uppercase tracking-wider text-neutral-900">
                  Studio Amenities & Accessibility
                </h3>
                <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                  <template v-for="sec in aboutSections" :key="sec.id">
                    <template v-for="opt in (sec.options || [])" :key="opt.name">
                      <div v-if="opt.enabled" class="flex items-center gap-2.5 text-sm text-neutral-700 bg-neutral-50 p-3 rounded-xl border border-neutral-100">
                        <UIcon name="i-lucide-check" class="size-4 text-(--brand) shrink-0" />
                        <span>{{ opt.name }}</span>
                      </div>
                    </template>
                  </template>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="rounded-2xl overflow-hidden shadow-md aspect-[4/5] bg-neutral-100">
                    <img 
                      :src="bizThumbnail" 
                      alt="Photography work sample" 
                      class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                    />
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="rounded-2xl overflow-hidden shadow-md aspect-[4/5] bg-neutral-100">
                    <img 
                      v-if="galleryImages[1]" 
                      :src="galleryImages[1]" 
                      alt="Photography work sample" 
                      class="w-full h-full object-cover hover:scale-105 transition-transform duration-500"
                      loading="lazy"
                      referrerpolicy="no-referrer"
                    />
                    <div v-else class="w-full h-full bg-neutral-200 flex items-center justify-center text-neutral-400">
                      <UIcon name="i-lucide-image" class="size-8" />
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services / Offerings -->
      <section id="services" class="py-20 lg:py-28 bg-neutral-50 border-y border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Professional Expertise
            </span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Specialized Photography & Media Services
            </h2>
            <p class="text-neutral-600 text-base sm:text-lg">
              Tailored creative solutions designed to capture your milestones and elevate your brand presence in {{ city }}.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-neutral-100 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-heart" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-neutral-900 mb-3">Wedding Photography</h3>
                <p class="text-neutral-600 text-sm leading-relaxed mb-6">
                  Capturing your Nikah, Barat, and Walima with exquisite detail, emotion, and professional artistry that lasts a lifetime.
                </p>
              </div>
              <div class="pt-4 border-t border-neutral-100 flex items-center justify-between">
                <span class="text-xs font-semibold uppercase tracking-wider text-(--brand)">Specialized Service</span>
                <UIcon name="i-lucide-arrow-right" class="size-4 text-neutral-400" />
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-neutral-100 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-video" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-neutral-900 mb-3">Cinematic Videography</h3>
                <p class="text-neutral-600 text-sm leading-relaxed mb-6">
                  High-end video production, professional editing, and cinematic storytelling that brings your celebrations back to life.
                </p>
              </div>
              <div class="pt-4 border-t border-neutral-100 flex items-center justify-between">
                <span class="text-xs font-semibold uppercase tracking-wider text-(--brand)">Video Production</span>
                <UIcon name="i-lucide-arrow-right" class="size-4 text-neutral-400" />
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-neutral-100 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-building-2" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-neutral-900 mb-3">Commercial & Interior Shoots</h3>
                <p class="text-neutral-600 text-sm leading-relaxed mb-6">
                  Professional commercial photography for hospitality businesses, apartments, and corporate brands looking to showcase their spaces.
                </p>
              </div>
              <div class="pt-4 border-t border-neutral-100 flex items-center justify-between">
                <span class="text-xs font-semibold uppercase tracking-wider text-(--brand)">Commercial</span>
                <UIcon name="i-lucide-arrow-right" class="size-4 text-neutral-400" />
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-neutral-100 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-graduation-cap" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-neutral-900 mb-3">Graduation & Portrait Shoots</h3>
                <p class="text-neutral-600 text-sm leading-relaxed mb-6">
                  Relaxed, natural portraiture that highlights your true expressions without awkwardness or stiffness.
                </p>
              </div>
              <div class="pt-4 border-t border-neutral-100 flex items-center justify-between">
                <span class="text-xs font-semibold uppercase tracking-wider text-(--brand)">Portraits</span>
                <UIcon name="i-lucide-arrow-right" class="size-4 text-neutral-400" />
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-neutral-100 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-calendar" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-neutral-900 mb-3">Event Planning & Coverage</h3>
                <p class="text-neutral-600 text-sm leading-relaxed mb-6">
                  Comprehensive event coordination and documentation ensuring every key moment proceeds smoothly and is captured flawlessly.
                </p>
              </div>
              <div class="pt-4 border-t border-neutral-100 flex items-center justify-between">
                <span class="text-xs font-semibold uppercase tracking-wider text-(--brand)">Events</span>
                <UIcon name="i-lucide-arrow-right" class="size-4 text-neutral-400" />
              </div>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-neutral-100 hover:shadow-md transition-shadow flex flex-col justify-between">
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center mb-6">
                  <UIcon name="i-lucide-clapperboard" class="size-6" />
                </div>
                <h3 class="font-serif text-xl font-bold text-neutral-900 mb-3">Film Production Services</h3>
                <p class="text-neutral-600 text-sm leading-relaxed mb-6">
                  End-to-end video production, editing, and creative storytelling tailored for high-end personal and commercial requirements.
                </p>
              </div>
              <div class="pt-4 border-t border-neutral-100 flex items-center justify-between">
                <span class="text-xs font-semibold uppercase tracking-wider text-(--brand)">Production</span>
                <UIcon name="i-lucide-arrow-right" class="size-4 text-neutral-400" />
              </div>
            </div>

          </div>

          <div v-if="categories.length > 0" class="mt-12 flex flex-wrap items-center justify-center gap-2">
            <span class="text-xs font-semibold uppercase tracking-wider text-neutral-500 mr-2">All Categories:</span>
            <span v-for="cat in categories" :key="cat" class="px-3 py-1 bg-white border border-neutral-200 rounded-full text-xs font-medium text-neutral-700">
              {{ cat }}
            </span>
          </div>

        </div>
      </section>

      <!-- Gallery Section -->
      <section v-if="galleryImages.length >= 3" id="gallery" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Portfolio & Gallery
            </span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              A Glimpse Into Our Captured Moments
            </h2>
            <p class="text-neutral-600 text-base sm:text-lg">
              Authentic moments, glowing expressions, and unforgettable celebrations captured across {{ city }}.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx"
              class="group relative overflow-hidden rounded-2xl bg-neutral-100 aspect-[4/3] shadow-xs"
            >
              <img 
                :src="img" 
                :alt="`${bizTitle} portfolio photo ${idx + 1}`"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                loading="lazy"
                referrerpolicy="no-referrer"
              />
              <div class="absolute inset-0 bg-gradient-to-t from-neutral-950/60 via-transparent to-transparent opacity-0 group-hover:opacity-100 transition-opacity flex items-end p-6">
                <span class="text-white text-sm font-medium">Captured by Sufian</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-neutral-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-white/10 text-amber-300 text-xs font-semibold tracking-wide uppercase border border-white/10">
                Why Clients Choose Us
              </span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight">
                Super professional, cooperative, and talented
              </h2>
              <p class="text-neutral-300 leading-relaxed">
                Reviewers consistently highlight our patience, ability to bring out natural expressions, and top-tier camera work, lighting, and editing.
              </p>
              <div class="pt-2">
                <UButton 
                  to="#contact" 
                  class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-8 py-3.5 rounded-full shadow-lg"
                >
                  Book Your Session
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              
              <div class="p-6 rounded-2xl bg-white/5 border border-white/10 space-y-3">
                <div class="size-10 rounded-lg bg-(--brand)/20 text-amber-400 flex items-center justify-center font-bold">
                  01
                </div>
                <h3 class="font-serif text-lg font-bold">Natural Expressions</h3>
                <p class="text-sm text-neutral-300 leading-relaxed">
                  We know exactly how to make you feel at ease during the shoot, eliminating awkwardness and capturing genuine smiles.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-white/5 border border-white/10 space-y-3">
                <div class="size-10 rounded-lg bg-(--brand)/20 text-amber-400 flex items-center justify-center font-bold">
                  02
                </div>
                <h3 class="font-serif text-lg font-bold">Top-Level Editing</h3>
                <p class="text-sm text-neutral-300 leading-relaxed">
                  Advanced camera work, professional lighting, and meticulous post-processing ensure breathtaking results.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-white/5 border border-white/10 space-y-3">
                <div class="size-10 rounded-lg bg-(--brand)/20 text-amber-400 flex items-center justify-center font-bold">
                  03
                </div>
                <h3 class="font-serif text-lg font-bold">Punctual & Organized</h3>
                <p class="text-sm text-neutral-300 leading-relaxed">
                  Always prepared, courteous, and well-coordinated for all ceremonies from Nikah and Barat to commercial property shoots.
                </p>
              </div>

              <div class="p-6 rounded-2xl bg-white/5 border border-white/10 space-y-3">
                <div class="size-10 rounded-lg bg-(--brand)/20 text-amber-400 flex items-center justify-center font-bold">
                  04
                </div>
                <h3 class="font-serif text-lg font-bold">Memories for a Lifetime</h3>
                <p class="text-sm text-neutral-300 leading-relaxed">
                  We don't just give you photos; we give you memories that allow you to relive your most important days all over again.
                </p>
              </div>

            </div>

          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-(--brand-soft) border-y border-amber-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="font-serif text-3xl sm:text-4xl font-bold text-neutral-900 tracking-tight">
            Ready to capture your upcoming celebration?
          </h2>
          <p class="text-neutral-700 max-w-2xl mx-auto text-base">
            Secure your dates with {{ bizTitle }} in {{ city }}. Let's create cinematic memories you will cherish forever.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4">
            <UButton 
              to="#contact" 
              class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-8 py-3.5 rounded-full shadow-md"
            >
              Enquire Now
            </UButton>
            <a 
              :href="`tel:${bizPhone}`" 
              class="inline-flex items-center gap-2 px-8 py-3.5 rounded-full bg-white text-neutral-900 font-semibold shadow-xs hover:bg-neutral-50 border border-neutral-200 transition-colors"
            >
              <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
              <span>Call {{ bizPhone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-4">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Customer Feedback
            </span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Selected Reviews
            </h2>
            <div class="flex items-center justify-center gap-2 text-amber-500">
              <div class="flex items-center">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="font-bold text-neutral-900 text-lg">{{ reviewRating.toFixed(1) }}</span>
              <span class="text-neutral-500 text-sm">({{ reviewCount }} Google Reviews)</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="(rev, idx) in reviews" 
              :key="rev.review_id || idx"
              class="bg-neutral-50 p-8 rounded-2xl border border-neutral-100 shadow-2xs flex flex-col justify-between"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in (rev.Rating || 5)" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <span class="text-xs text-neutral-400 font-medium">{{ rev.When || 'Recently' }}</span>
                </div>

                <p class="text-neutral-700 text-sm leading-relaxed italic">
                  "{{ rev.Description || rev.text_original }}"
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-neutral-200/60 flex items-center gap-3">
                <UAvatar 
                  :src="rev.ProfilePicture" 
                  :alt="rev.Name || 'Reviewer'" 
                  size="sm"
                />
                <div>
                  <h3 class="text-sm font-semibold text-neutral-900">{{ rev.Name || 'Verified Client' }}</h3>
                  <span class="text-xs text-neutral-500">Google Review</span>
                </div>
              </div>
            </div>
          </div>

        </div>
      </section>

      <!-- Opening Hours & Location Section -->
      <section class="py-20 lg:py-28 bg-neutral-50 border-t border-neutral-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16">
            
            <!-- Opening Hours -->
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                Availability
              </span>
              <h2 class="font-serif text-3xl font-bold tracking-tight text-neutral-900">
                Opening Hours
              </h2>
              <p class="text-neutral-600 text-sm">
                We are available to accommodate your events and bookings throughout the week.
              </p>

              <div class="bg-white rounded-2xl border border-neutral-200 divide-y divide-neutral-100 overflow-hidden shadow-2xs">
                <div 
                  v-for="item in hoursList" 
                  :key="item.day"
                  class="px-6 py-4 flex items-center justify-between text-sm"
                  :class="{ 'bg-amber-50/60 font-semibold text-(--brand-ink)': item.day === todayName }"
                >
                  <span class="text-neutral-700 flex items-center gap-2">
                    {{ item.day }}
                    <span v-if="item.day === todayName" class="text-[10px] uppercase px-2 py-0.5 rounded-full bg-(--brand) text-white font-bold">Today</span>
                  </span>
                  <span class="text-neutral-900 font-medium">
                    {{ item.times.join(', ') }}
                  </span>
                </div>
              </div>
            </div>

            <!-- Location & Map -->
            <div class="lg:col-span-7 space-y-6">
              <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                Studio Location
              </span>
              <h2 class="font-serif text-3xl font-bold tracking-tight text-neutral-900">
                Visit Us in {{ city }}
              </h2>
              <p class="text-neutral-600 text-sm flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-5 text-(--brand) shrink-0 mt-0.5" />
                <span>{{ fullAddress }}</span>
              </p>

              <div class="rounded-2xl overflow-hidden border border-neutral-200 shadow-xs h-[320px] bg-neutral-200 relative">
                <iframe 
                  :src="mapEmbedUrl" 
                  class="w-full h-full border-0" 
                  allowfullscreen="" 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Business Location Map"
                ></iframe>
              </div>

              <div class="flex items-center gap-4">
                <a 
                  :href="directionsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-neutral-900 text-white font-medium text-sm hover:bg-neutral-800 transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-navigation" class="size-4 text-(--brand)" />
                  <span>Get Directions</span>
                </a>
                <a 
                  :href="`tel:${bizPhone}`" 
                  class="inline-flex items-center gap-2 px-6 py-3 rounded-xl bg-white text-neutral-900 font-medium text-sm hover:bg-neutral-50 border border-neutral-200 transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
                  <span>Call Us Now</span>
                </a>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16 space-y-4">
            <span class="px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
              Common Questions
            </span>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight text-neutral-900">
              Frequently Asked Questions
            </h2>
            <p class="text-neutral-600 text-base">
              Everything you need to know about booking our photography and media services.
            </p>
          </div>

          <div class="space-y-4">
            
            <details class="group bg-neutral-50 rounded-2xl border border-neutral-200 p-6 transition-all open:bg-white open:shadow-md">
              <summary class="flex items-center justify-between cursor-pointer font-serif font-bold text-lg text-neutral-900 select-none">
                <span>How can I book a wedding or event photography session?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                You can easily book or enquire by calling us directly at {{ bizPhone }}, visiting our studio at {{ fullAddress }}, or by filling out the contact form below with your event details.
              </p>
            </details>

            <details class="group bg-neutral-50 rounded-2xl border border-neutral-200 p-6 transition-all open:bg-white open:shadow-md">
              <summary class="flex items-center justify-between cursor-pointer font-serif font-bold text-lg text-neutral-900 select-none">
                <span>What are your opening hours?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                We are open 24 hours a day, Monday through Sunday, ensuring flexibility for all your events, shoots, and consultations.
              </p>
            </details>

            <details class="group bg-neutral-50 rounded-2xl border border-neutral-200 p-6 transition-all open:bg-white open:shadow-md">
              <summary class="flex items-center justify-between cursor-pointer font-serif font-bold text-lg text-neutral-900 select-none">
                <span>Do you offer commercial photography and interior shoots?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                Yes! We regularly partner with hospitality businesses, apartment management companies, and corporate brands in {{ city }} for professional interior and commercial photography.
              </p>
            </details>

            <details class="group bg-neutral-50 rounded-2xl border border-neutral-200 p-6 transition-all open:bg-white open:shadow-md">
              <summary class="flex items-center justify-between cursor-pointer font-serif font-bold text-lg text-neutral-900 select-none">
                <span>Is the studio wheelchair accessible?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-neutral-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-neutral-600 text-sm leading-relaxed">
                Yes, our location features wheelchair accessible parking, entrances, and seating to ensure a welcoming experience for all clients.
              </p>
            </details>

          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 lg:py-28 bg-neutral-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="px-3 py-1 rounded-full bg-white/10 text-amber-300 text-xs font-semibold tracking-wide uppercase border border-white/10">
                Get in Touch
              </span>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight">
                Let's Capture Your Story
              </h2>
              <p class="text-neutral-300 leading-relaxed text-sm">
                Reach out to discuss your wedding, commercial shoot, or event. We look forward to collaborating with you.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-center gap-4 text-neutral-300 text-sm">
                  <div class="size-10 rounded-xl bg-white/10 flex items-center justify-center text-amber-400 shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-neutral-400 font-medium uppercase">Phone</span>
                    <a :href="`tel:${bizPhone}`" class="font-semibold text-white hover:text-amber-300 transition-colors">
                      {{ bizPhone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-center gap-4 text-neutral-300 text-sm">
                  <div class="size-10 rounded-xl bg-white/10 flex items-center justify-center text-amber-400 shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-neutral-400 font-medium uppercase">Location</span>
                    <span class="font-semibold text-white">{{ fullAddress }}</span>
                  </div>
                </div>

                <div class="flex items-center gap-4 text-neutral-300 text-sm">
                  <div class="size-10 rounded-xl bg-white/10 flex items-center justify-center text-amber-400 shrink-0">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs text-neutral-400 font-medium uppercase">Hours</span>
                    <span class="font-semibold text-white">Open 24 Hours • Monday to Sunday</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7 bg-white text-neutral-900 p-8 sm:p-10 rounded-3xl shadow-xl">
              <h3 class="font-serif text-2xl font-bold text-neutral-900 mb-2">Send Us a Message</h3>
              <p class="text-neutral-600 text-sm mb-6">
                Fill out the form below. This will open your email application with your message ready to send.
              </p>

              <form @submit="handleContactSubmit" class="space-y-5" novalidate>
                <!-- Honeypot -->
                <div class="hidden" aria-hidden="true">
                  <label for="website">Website</label>
                  <input type="text" id="website" v-model="contactForm.website" tabindex="-1" autocomplete="off" />
                </div>

                <div>
                  <label for="name" class="block text-xs font-semibold uppercase tracking-wider text-neutral-700 mb-2">
                    Your Name <span class="text-red-500">*</span>
                  </label>
                  <input 
                    type="text" 
                    id="name" 
                    v-model="contactForm.name" 
                    required 
                    maxlength="100"
                    autocomplete="name"
                    placeholder="e.g. Ayesha Khan"
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-sm"
                  />
                </div>

                <div class="grid grid-cols-1 sm:grid-cols-2 gap-5">
                  <div>
                    <label for="email" class="block text-xs font-semibold uppercase tracking-wider text-neutral-700 mb-2">
                      Email Address <span class="text-red-500">*</span>
                    </label>
                    <input 
                      type="email" 
                      id="email" 
                      v-model="contactForm.email" 
                      required 
                      maxlength="254"
                      autocomplete="email"
                      placeholder="e.g. ayesha@example.com"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-sm"
                    />
                  </div>

                  <div>
                    <label for="phone" class="block text-xs font-semibold uppercase tracking-wider text-neutral-700 mb-2">
                      Phone Number (Optional)
                    </label>
                    <input 
                      type="tel" 
                      id="phone" 
                      v-model="contactForm.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      placeholder="e.g. +92 300 1234567"
                      class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-sm"
                    />
                  </div>
                </div>

                <div>
                  <label for="message" class="block text-xs font-semibold uppercase tracking-wider text-neutral-700 mb-2">
                    Message / Event Details <span class="text-red-500">*</span>
                  </label>
                  <textarea 
                    id="message" 
                    v-model="contactForm.message" 
                    required 
                    rows="4"
                    maxlength="2000"
                    placeholder="Tell us about your wedding dates, event type, or commercial photography requirements..."
                    class="w-full px-4 py-3 rounded-xl border border-neutral-300 focus:ring-2 focus:ring-(--brand) focus:outline-hidden text-sm"
                  ></textarea>
                </div>

                <div v-if="formStatus === 'error'" aria-live="polite" class="p-3 bg-red-50 text-red-700 rounded-xl text-xs font-medium">
                  {{ formErrorMsg }}
                </div>

                <div v-if="formStatus === 'success'" aria-live="polite" class="p-3 bg-emerald-50 text-emerald-700 rounded-xl text-xs font-medium">
                  Your email app should have opened. If it did not, contact us directly at {{ bizPhone }}.
                </div>

                <button 
                  type="submit" 
                  class="w-full py-4 rounded-xl bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold text-sm shadow-md transition-all active:scale-[0.99] cursor-pointer"
                >
                  Send Enquiry via Email App
                </button>
              </form>
            </div>

          </div>

        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-neutral-950 text-neutral-400 py-16 border-t border-neutral-900">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-12 mb-12">
          
          <div class="space-y-4">
            <span class="font-serif font-bold text-white text-lg tracking-tight">
              {{ bizTitle }}
            </span>
            <p class="text-xs text-neutral-400 leading-relaxed">
              Professional wedding photography, cinematic videography, and commercial media services based in {{ city }}.
            </p>
          </div>

          <div class="space-y-3">
            <h3 class="text-xs font-semibold uppercase tracking-wider text-white">Quick Links</h3>
            <ul class="space-y-2 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h3 class="text-xs font-semibold uppercase tracking-wider text-white">Contact Info</h3>
            <ul class="space-y-2 text-xs">
              <li>Phone: <a :href="`tel:${bizPhone}`" class="text-white hover:underline">{{ bizPhone }}</a></li>
              <li>Address: {{ fullAddress }}</li>
              <li>Hours: Open 24 Hours</li>
            </ul>
          </div>

          <div class="space-y-3">
            <h3 class="text-xs font-semibold uppercase tracking-wider text-white">Ratings</h3>
            <div class="flex items-center gap-1 text-amber-400">
              <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
            </div>
            <p class="text-xs text-neutral-400">
              Rated 5.0 out of 5 based on {{ reviewCount }} Google reviews.
            </p>
          </div>

        </div>

        <div class="pt-8 border-t border-neutral-900 flex flex-col sm:flex-row items-center justify-between text-xs text-neutral-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ bizTitle }}. All rights reserved.</p>
          <p>{{ city }}, Pakistan</p>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white/95 backdrop-blur-md border-t border-neutral-200 px-4 py-3 pb-[env(safe-area-inset-bottom)] shadow-lg flex items-center justify-between gap-3">
      <a 
        :href="`tel:${bizPhone}`" 
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-neutral-100 text-neutral-900 font-semibold text-xs active:bg-neutral-200"
      >
        <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
        <span>Call Now</span>
      </a>
      <a 
        href="#contact" 
        class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-(--brand) text-white font-semibold text-xs active:bg-(--brand-dark)"
      >
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Enquire</span>
      </a>
    </div>

  </div>
</template>
