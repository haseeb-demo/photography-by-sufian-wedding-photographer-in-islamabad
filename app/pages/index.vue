<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const business = {
  title: "Photography By Sufian | Wedding Photographer in Islamabad",
  category: "Wedding photographer",
  categories: [
    "Wedding photographer",
    "Advertising agency",
    "Commercial photographer",
    "Event planner",
    "Film production company",
    "Photography service",
    "Video editing service",
    "Video production service",
    "Wedding planner",
    "Wedding service"
  ],
  address: "The Centaurus Mall, Jinnah Avenue, F 8/4 F-8, Islamabad, 44220, Pakistan",
  complete_address: {
    borough: "F 8/4 F-8",
    street: "The Centaurus Mall, Jinnah Avenue",
    city: "Islamabad",
    postal_code: "44220",
    state: "",
    country: "PK"
  },
  phone: "+92 344 5271525",
  web_site: "",
  review_count: 82,
  review_rating: 5,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 82
  },
  latitude: 33.707945099999996,
  longitude: 73.05003479999999,
  place_id: "ChIJ82teirZr4DgR1l_Tmu0HTck",
  link: "https://www.google.com/maps/place/Photography+By+Sufian+%7C+Wedding+Photographer+in+Islamabad/data=!4m7!3m6!1s0x38e06bb68a5e6bf3:0xc94d07ed9ad35fd6!8m2!3d33.7079451!4d73.0500348!16s%2Fg%2F11jz7hzt5x!19sChIJ82teirZr4DgR1l_Tmu0HTck?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLfVd3u2Fpa573p7Isb4lLq4dYjZHWwu3IgJbz6UuwnnNw3IHrPLO7k52MQZAynY2hWy-P3BS03H4e2zHO9qqyQd2I-Q0PkoH_IyZFSbOVuxmCpKwIz9Q2cdYdrC3UxJ059SoBQ=w1200-k-no",
  timezone: "Asia/Karachi",
  about: [
    {
      id: "accessibility",
      name: "Accessibility",
      options: [
        { name: "Wheelchair accessible entrance", enabled: true },
        { name: "Wheelchair accessible parking lot", enabled: true },
        { name: "Wheelchair accessible seating", enabled: true }
      ]
    }
  ],
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  user_reviews: [
    {
      Name: "Hurya Falak",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJg0d88-eaDKdoKiPdGwzd36sw300Z2pHhk8utAB6fXAB3M5w=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Thank you Sufiyan Bhai for capturing the most important day of our lives so beautifully. When we look at these pictures, we actually feel the day again. You didn't just give us photos, you gave us memories for a lifetime. Super professional, cooperative and talented. Forever grateful - Highly recommended!",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLeVMevk74GFxtJ6pX2uJEsupcB5rFW2qoSU9IpYcTCc7TNKRS_sow6uMUBtJsdrQ0wxOwy9O85oU8DFm9Ou1UbTgBFlB3I_1BXZP2mo-HbacE2wNi-ozCGRO5HheI67nVKucCgK6qW9H-57=k-no"
      ],
      When: "2 months ago",
      published_at: "2026-09-23T17:02:02.507447Z",
      text_original: "Thank you Sufiyan Bhai for capturing the most important day of our lives so beautifully. When we look at these pictures, we actually feel the day again. You didn't just give us photos, you gave us memories for a lifetime. Super professional, cooperative and talented. Forever grateful - Highly recommended!"
    },
    {
      Name: "Emaan Hurain",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocLcN1uiGAA8ZrzRVZrsqWgyP0xHchhGLxceV5RPkYjkn97ONg=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Best photographer ever in isb! You captured every moment so beautifully, I am literally obsessed with all the pictures. Thank you for capturing every single moment so perfectly ❤️📸 Highly professional and cooperative. It was the best decision to choose u as a photographer. Highly recommended 🤩",
      Images: null,
      When: "Edited 2 weeks ago",
      published_at: "2026-11-19T15:13:55.164912Z",
      text_original: "Best photographer ever in isb! You captured every moment so beautifully, I am literally obsessed with all the pictures. Thank you for capturing every single moment so perfectly ❤️📸 Highly professional and cooperative. It was the best decision to choose u as a photographer. Highly recommended 🤩"
    },
    {
      Name: "Areeba Khushal",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJiCregFhQGuUdnTEhkzA-WKDhVYvMVSuGEaDiimbX0zkHqJBiP=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "I had the best experience with photography by Sufian for my graduation shoot. He’s not just a great photographer, he’s really patient and knows exactly how to bring out natural expressions. His camera work, lighting, and editing are all top level. I felt completely at ease during the shoot and the final results speak for themselves. If you want professional photos without the awkwardness, he’s the one to book..",
      Images: null,
      When: "Edited 5 months ago",
      published_at: "2026-06-20T09:05:59.114371Z",
      text_original: "I had the best experience with photography by Sufian for my graduation shoot. He’s not just a great photographer, he’s really patient and knows exactly how to bring out natural expressions. His camera work, lighting, and editing are all top level. I felt completely at ease during the shoot and the final results speak for themselves. If you want professional photos without the awkwardness, he’s the one to book.."
    },
    {
      Name: "Rania Hafeez",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjXCbYPCbdrFh5qJRsC4JwUxReyg_zjCSPeBj6eJuJLzZw2l_BM8=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Photography by Sufian exceeded our expectations in every way! Their professionalism, creativity, and attention to detail resulted in breathtaking photos that truly captured the essence of our special day. From the Nikah to the Barat, they were always prepared, courteous, and made everyone feel at ease.\nTheir ability to capture the emotions, moments, and beauty of the day was truly remarkable. The photos are stunning, and we're so grateful to have them as a keepsake.\nWhat impressed us most was Sufian's ability to work seamlessly with us, understanding our vision and preferences. Their enthusiasm, energy, and passion for photography shone through in every shot.\nWe highly recommend [Photography by Sufian to anyone looking for exceptional photography services. They truly are masters of their craft, and we're honored to have had them capture our wedding day.\n\nFrom,\nMisbah & Bilal",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcN0N7ARbNp_g5Thb0MdnOx9pAg114WMe_0RXfuK0ZYFNu2V7l1M0-wsZDSsMNmTgAddJHzLS1VGL88URAro1uJDpmQf4ztnwGYj1PfL93DY5Bbkq_1FE4Eq04LPzuKguWdi_6WlRCB5lY2=k-no"
      ],
      When: "a year ago",
      published_at: "2025-06-22T07:52:24.705438Z",
      text_original: "Photography by Sufian exceeded our expectations in every way! Their professionalism, creativity, and attention to detail resulted in breathtaking photos that truly captured the essence of our special day. From the Nikah to the Barat, they were always prepared, courteous, and made everyone feel at ease.\nTheir ability to capture the emotions, moments, and beauty of the day was truly remarkable. The photos are stunning, and we're so grateful to have them as a keepsake.\nWhat impressed us most was Sufian's ability to work seamlessly with us, understanding our vision and preferences. Their enthusiasm, energy, and passion for photography shone through in every shot.\nWe highly recommend [Photography by Sufian to anyone looking for exceptional photography services. They truly are masters of their craft, and we're honored to have had them capture our wedding day.\n\nFrom,\nMisbah & Bilal"
    },
    {
      Name: "Northern Hospitality",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocItNpgFRuSEcGM8YPF9_LTl1fkEUFZJAmioItMmKOv1LDA6-w=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "As a hospitality and apartment management business, we regularly work with creative professionals, and our experience with Photography by Sufian has been outstanding.\n\nThey provided us with high-quality professional photography and videography services in Islamabad, helping us showcase our apartments and brand in the best possible way. Their expertise in commercial photography, interior shoots, and cinematic videography is evident in every project they deliver.\n\nThe team is punctual, well-organized, and very easy to work with. They understand branding requirements and consistently deliver sharp, well-edited images and videos that meet professional standards.\n\nWe confidently recommend Photography by Sufian to any business or individual looking for a reliable wedding photographer, event photographer, or commercial photographer in Islamabad. Their work quality, professionalism, and commitment to excellence make them a trusted creative partner for us.",
      Images: null,
      When: "9 months ago",
      published_at: "2026-02-20T09:34:17.493107Z",
      text_original: "As a hospitality and apartment management business, we regularly work with creative professionals, and our experience with Photography by Sufian has been outstanding.\n\nThey provided us with high-quality professional photography and videography services in Islamabad, helping us showcase our apartments and brand in the best possible way. Their expertise in commercial photography, interior shoots, and cinematic videography is evident in every project they deliver.\n\nThe team is punctual, well-organized, and very easy to work with. They understand branding requirements and consistently deliver sharp, well-edited images and videos that meet professional standards.\n\nWe confidently recommend Photography by Sufian to any business or individual looking for a reliable wedding photographer, event photographer, or commercial photographer in Islamabad. Their work quality, professionalism, and commitment to excellence make them a trusted creative partner for us."
    }
  ]
}

// Derived & helper computed values
const cleanAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code,
    business.complete_address.country === 'PK' ? 'Pakistan' : business.complete_address.country
  ].filter(Boolean)
  if (parts.length > 0) return parts.join(', ')
  return business.address.replace(/\|/g, '').trim()
})

const phoneDigits = computed(() => business.phone.replace(/[^\d+]/g, ''))
const telUrl = computed(() => `tel:${phoneDigits.value}`)
const directionsUrl = computed(() => {
  if (business.latitude && business.longitude) {
    let url = `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
    if (business.place_id) url += `&destination_place_id=${business.place_id}`
    return url
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(cleanAddress.value)}`
})
const mapEmbedUrl = computed(() => {
  return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
})

// Enabled attributes helper
const enabledAccessibility = computed(() => {
  const accGroup = business.about.find(g => g.id === 'accessibility')
  if (!accGroup) return []
  return accGroup.options.filter(opt => opt.enabled).map(opt => opt.name)
})

// Gallery images compilation
const galleryImages = computed(() => {
  const items: Array<{ url: string; alt: string; sourceName?: string }> = []
  if (business.thumbnail) {
    items.push({
      url: business.thumbnail,
      alt: "Photography By Sufian - Studio Portfolio in Islamabad"
    })
  }
  business.user_reviews.forEach(review => {
    if (review.Images && review.Images.length > 0) {
      review.Images.forEach(imgUrl => {
        items.push({
          url: imgUrl,
          alt: `Photo shared by ${review.Name} on Google`,
          sourceName: review.Name
        })
      })
    }
  })
  return items
})

// Services mapping from categories
const servicesList = computed(() => [
  {
    title: "Wedding & Ceremony Photography",
    categoryTag: "Wedding Service",
    description: "Capturing emotional Nikah and Barat celebrations with natural expressions, fine camera work, and timeless storytelling.",
    icon: "i-lucide-camera"
  },
  {
    title: "Cinematic Video Production",
    categoryTag: "Film & Video",
    description: "High-definition videography, film production, and professional video editing to relive your special moments.",
    icon: "i-lucide-video"
  },
  {
    title: "Commercial & Interior Shoots",
    categoryTag: "Commercial",
    description: "High-quality architectural, interior, and commercial brand photography tailored for businesses, hospitality, and real estate.",
    icon: "i-lucide-building-2"
  },
  {
    title: "Graduation & Personal Portraits",
    categoryTag: "Photography Service",
    description: "Relaxed portrait sessions designed to put you completely at ease, bringing out authentic smiles and high-level lighting.",
    icon: "i-lucide-user-check"
  },
  {
    title: "Event Planning & Coordination",
    categoryTag: "Event Service",
    description: "Comprehensive event coverage and coordination to ensure seamless execution from setup to final deliverables.",
    icon: "i-lucide-calendar-heart"
  }
])

// Why Choose Us highlights from reviews
const valuePoints = computed(() => [
  {
    title: "Patient & Natural Expressions",
    text: "Reviewers highlight Sufian's patient guidance, ensuring every photo feels relaxed, authentic, and free of awkwardness.",
    author: "Areeba Khushal",
    quote: "He's really patient and knows exactly how to bring out natural expressions."
  },
  {
    title: "Memories Captured for a Lifetime",
    text: "Clients emphasize the emotional depth of wedding coverage from Nikah to Barat, capturing moments you can feel again.",
    author: "Hurya Falak",
    quote: "You didn't just give us photos, you gave us memories for a lifetime."
  },
  {
    title: "Commercial & Brand Standards",
    text: "Punctual, organized, and brand-focused execution for commercial clients, hospitality spaces, and cinematic projects.",
    author: "Northern Hospitality",
    quote: "Punctual, well-organized... consistently deliver sharp, well-edited images and videos."
  }
])

// Ordering days for display
const weekDays = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday'] as const
const todayName = ref<string | null>(null)

// Expanded state for long reviews
const expandedReviews = ref<Record<number, boolean>>({})
function toggleReview(index: number) {
  expandedReviews.value[index] = !expandedReviews.value[index]
}

// Mobile menu control
const isMobileMenuOpen = ref(false)
function toggleMobileMenu() {
  isMobileMenuOpen.value = !isMobileMenuOpen.value
}
function closeMobileMenu() {
  isMobileMenuOpen.value = false
}

function handleKeyDown(event: KeyboardEvent) {
  if (event.key === 'Escape' && isMobileMenuOpen.value) {
    closeMobileMenu()
  }
}

// Error handling for external images
const hiddenImages = ref<Record<string, boolean>>({})
function handleImageError(url: string) {
  hiddenImages.value[url] = true
}

function formatDate(isoStr: string) {
  if (!isoStr) return ''
  try {
    const d = new Date(isoStr)
    return new Intl.DateTimeFormat('en-US', { month: 'short', year: 'numeric' }).format(d)
  } catch {
    return ''
  }
}

function getInitials(name: string) {
  if (!name) return 'S'
  return name.split(' ').map(p => p[0]).join('').substring(0, 2).toUpperCase()
}

onMounted(() => {
  window.addEventListener('keydown', handleKeyDown)
  try {
    const day = new Intl.DateTimeFormat('en-US', { weekday: 'long', timeZone: business.timezone }).format(new Date())
    if (day && weekDays.includes(day as any)) {
      todayName.value = day
    }
  } catch {
    todayName.value = null
  }
})

// SEO & Meta Configuration
const pageTitle = `${business.title}`
const pageDescription = "Premier wedding, commercial, and event photographer based at The Centaurus Mall in Islamabad. 5.0-star rated photography and video production services."

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: pageTitle,
  description: pageDescription,
  ogTitle: pageTitle,
  ogDescription: pageDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: pageTitle,
  twitterDescription: pageDescription
})

// Mandatory Open Graph images calls — STRICT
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

useSchemaOrg([
  defineLocalBusiness({
    name: "Photography By Sufian",
    category: business.category,
    image: business.thumbnail,
    telephone: business.phone,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      postalCode: business.complete_address.postal_code,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])
</script>

<template>
  <div 
    class="min-h-dvh bg-amber-50/20 text-stone-900 font-sans antialiased selection:bg-amber-200 selection:text-amber-900"
    :style="{
      '--brand': '#b45309',
      '--brand-dark': '#92400e',
      '--brand-soft': '#fffbeb',
      '--brand-ink': '#78350f'
    }"
  >
    <!-- Skip to content link for accessibility -->
    <a 
      href="#main-content" 
      class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-(--brand-ink) focus:ring-2 focus:ring-(--brand) focus:shadow-md"
    >
      Skip to main content
    </a>

    <!-- Header Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-xs border-b border-stone-200/80 transition-colors">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <!-- Logo / Business Name -->
        <a href="#" class="flex items-center gap-3 group focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden rounded-xs">
          <div class="size-10 rounded-full bg-(--brand-soft) border border-amber-300 flex items-center justify-center text-(--brand-ink) shrink-0 group-hover:scale-105 transition-transform motion-reduce:transition-none">
            <UIcon name="i-lucide-camera" class="size-5" />
          </div>
          <div class="flex flex-col">
            <span class="font-serif text-lg font-bold tracking-tight text-stone-900 leading-tight">
              Photography By Sufian
            </span>
            <span class="text-xs text-stone-500 font-medium tracking-wide uppercase">
              Islamabad, Pakistan
            </span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-stone-700">
          <a href="#about" class="hover:text-(--brand-ink) transition-colors focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden rounded-xs p-1">About</a>
          <a href="#services" class="hover:text-(--brand-ink) transition-colors focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden rounded-xs p-1">Services</a>
          <a href="#portfolio" class="hover:text-(--brand-ink) transition-colors focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden rounded-xs p-1">Portfolio</a>
          <a href="#reviews" class="hover:text-(--brand-ink) transition-colors focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden rounded-xs p-1">Reviews</a>
          <a href="#hours" class="hover:text-(--brand-ink) transition-colors focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden rounded-xs p-1">Hours</a>
          <a href="#location" class="hover:text-(--brand-ink) transition-colors focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden rounded-xs p-1">Location</a>
        </nav>

        <!-- CTA Header Button -->
        <div class="hidden sm:flex items-center gap-3">
          <a 
            :href="telUrl" 
            class="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-sm text-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand) focus-visible:outline-hidden"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call {{ business.phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle -->
        <div class="flex items-center gap-2 md:hidden">
          <button 
            type="button"
            class="p-2.5 rounded-sm text-stone-700 hover:text-stone-900 hover:bg-stone-100 focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:outline-hidden"
            :aria-expanded="isMobileMenuOpen"
            aria-controls="mobile-menu"
            aria-label="Toggle Navigation Menu"
            @click="toggleMobileMenu"
          >
            <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
          </button>
        </div>
      </div>

      <!-- Mobile Dropdown Menu -->
      <div 
        v-if="isMobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden border-b border-stone-200 bg-white px-4 pt-3 pb-6 space-y-3"
      >
        <nav class="flex flex-col space-y-2 text-base font-medium text-stone-800">
          <a 
            href="#about" 
            class="px-3 py-2 rounded-xs hover:bg-stone-50 hover:text-(--brand-ink) transition-colors"
            @click="closeMobileMenu"
          >
            About
          </a>
          <a 
            href="#services" 
            class="px-3 py-2 rounded-xs hover:bg-stone-50 hover:text-(--brand-ink) transition-colors"
            @click="closeMobileMenu"
          >
            Services
          </a>
          <a 
            href="#portfolio" 
            class="px-3 py-2 rounded-xs hover:bg-stone-50 hover:text-(--brand-ink) transition-colors"
            @click="closeMobileMenu"
          >
            Portfolio
          </a>
          <a 
            href="#reviews" 
            class="px-3 py-2 rounded-xs hover:bg-stone-50 hover:text-(--brand-ink) transition-colors"
            @click="closeMobileMenu"
          >
            Reviews
          </a>
          <a 
            href="#hours" 
            class="px-3 py-2 rounded-xs hover:bg-stone-50 hover:text-(--brand-ink) transition-colors"
            @click="closeMobileMenu"
          >
            Hours
          </a>
          <a 
            href="#location" 
            class="px-3 py-2 rounded-xs hover:bg-stone-50 hover:text-(--brand-ink) transition-colors"
            @click="closeMobileMenu"
          >
            Location
          </a>
        </nav>
        <div class="pt-2 flex flex-col gap-2">
          <a 
            :href="telUrl" 
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-sm text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="size-5" />
            <span>Call {{ business.phone }}</span>
          </a>
          <a 
            :href="directionsUrl" 
            target="_blank" 
            rel="noopener noreferrer"
            class="w-full inline-flex items-center justify-center gap-2 px-4 py-3 rounded-sm text-base font-medium text-stone-800 bg-stone-100 hover:bg-stone-200 transition-colors"
          >
            <UIcon name="i-lucide-map-pin" class="size-5 text-amber-700" />
            <span>Get Directions</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- HERO SECTION -->
      <section class="relative bg-stone-900 text-white overflow-hidden py-16 sm:py-24 lg:py-28 scroll-mt-24">
        <div class="absolute inset-0 opacity-20 bg-[radial-gradient(#d97706_1px,transparent_1px)] [background-size:24px_24px]"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <!-- Hero Content Text -->
            <div class="lg:col-span-7 space-y-6 text-left">
              <div class="inline-flex items-center gap-2 px-3 py-1.5 rounded-full bg-amber-500/10 border border-amber-500/30 text-amber-300 text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-star" class="size-3.5 fill-amber-400 text-amber-400" />
                <span>5.0 Rated Wedding Photographer in Islamabad</span>
              </div>
              
              <h1 class="font-serif text-4xl sm:text-5xl lg:text-6xl font-bold tracking-tight text-white leading-tight">
                Photography By Sufian
              </h1>
              
              <p class="text-stone-300 text-lg sm:text-xl max-w-2xl leading-relaxed">
                Capturing the emotion, beauty, and authentic story of your Nikah, Barat, and special events. Professional wedding, commercial, and portrait photography based at The Centaurus Mall, Islamabad.
              </p>

              <!-- Ratings & Review badge -->
              <div class="flex flex-wrap items-center gap-4 text-stone-300 text-sm">
                <div class="flex items-center gap-1 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" />
                </div>
                <span class="font-medium text-white">5.0 Star Rating</span>
                <span class="text-stone-500">•</span>
                <span>82 Verified Reviews on Google</span>
              </div>

              <!-- CTA Actions -->
              <div class="pt-4 flex flex-col sm:flex-row gap-4">
                <a 
                  :href="telUrl" 
                  class="inline-flex items-center justify-center gap-3 px-6 py-3.5 rounded-sm text-base font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-all shadow-md focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-amber-500 focus-visible:outline-hidden"
                >
                  <UIcon name="i-lucide-phone" class="size-5" />
                  <span>Book a Shoot: {{ business.phone }}</span>
                </a>
                
                <a 
                  :href="directionsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2.5 px-6 py-3.5 rounded-sm text-base font-medium text-stone-200 bg-stone-800/90 hover:bg-stone-800 border border-stone-700 transition-colors focus-visible:ring-2 focus-visible:ring-stone-400 focus-visible:outline-hidden"
                >
                  <UIcon name="i-lucide-map-pin" class="size-5 text-amber-400" />
                  <span>Visit Studio in F-8</span>
                </a>
              </div>
            </div>

            <!-- Hero Image Showcase -->
            <div class="lg:col-span-5 flex justify-center">
              <div class="relative w-full max-w-md lg:max-w-none">
                <div class="absolute -inset-1.5 bg-linear-to-r from-amber-600 to-amber-400 rounded-sm blur-md opacity-30"></div>
                <div class="relative rounded-sm overflow-hidden bg-stone-800 border border-stone-700/80 shadow-2xl aspect-4/3">
                  <img 
                    v-if="business.thumbnail && !hiddenImages[business.thumbnail]"
                    :src="business.thumbnail" 
                    alt="Photography By Sufian - Studio Portfolio Showcase" 
                    width="1200"
                    height="900"
                    loading="eager"
                    fetchpriority="high"
                    decoding="async"
                    referrerpolicy="no-referrer"
                    class="w-full h-full object-cover"
                    @error="handleImageError(business.thumbnail)"
                  />
                  <div v-else class="w-full h-full flex flex-col items-center justify-center bg-stone-800 text-stone-400 p-8 text-center">
                    <UIcon name="i-lucide-camera" class="size-16 mb-3 text-amber-500" />
                    <span class="font-serif text-lg font-bold text-white">Photography By Sufian</span>
                    <span class="text-xs text-stone-400">Islamabad, Pakistan</span>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- HIGHLIGHTS STRIP -->
      <section class="bg-white border-b border-stone-200/80 py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-stone-800">
            <div class="flex items-center gap-3">
              <div class="p-2.5 rounded-full bg-(--brand-soft) text-(--brand-ink) shrink-0">
                <UIcon name="i-lucide-star" class="size-5" />
              </div>
              <div>
                <div class="font-bold text-base">5.0 / 5.0 Rating</div>
                <div class="text-xs text-stone-500">82 Google Reviews</div>
              </div>
            </div>

            <div class="flex items-center gap-3">
              <div class="p-2.5 rounded-full bg-(--brand-soft) text-(--brand-ink) shrink-0">
                <UIcon name="i-lucide-map-pin" class="size-5" />
              </div>
              <div>
                <div class="font-bold text-base">Centaurus Mall, F-8</div>
                <div class="text-xs text-stone-500">Islamabad, 44220</div>
              </div>
            </div>

            <div class="flex items-center gap-3">
              <div class="p-2.5 rounded-full bg-(--brand-soft) text-(--brand-ink) shrink-0">
                <UIcon name="i-lucide-clock" class="size-5" />
              </div>
              <div>
                <div class="font-bold text-base">Open 24 Hours</div>
                <div class="text-xs text-stone-500">7 Days a Week</div>
              </div>
            </div>

            <div class="flex items-center gap-3">
              <div class="p-2.5 rounded-full bg-(--brand-soft) text-(--brand-ink) shrink-0">
                <UIcon name="i-lucide-accessibility" class="size-5" />
              </div>
              <div>
                <div class="font-bold text-base">Wheelchair Accessible</div>
                <div class="text-xs text-stone-500">Entrance &amp; Seating</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- ABOUT SECTION -->
      <section id="about" class="py-20 bg-stone-50 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-block text-xs font-bold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-xs">
                About The Photographer
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight leading-snug">
                Preserving Important Moments with Artistry and Ease
              </h2>
              <div class="prose prose-stone text-stone-700 space-y-4 leading-relaxed text-base">
                <p>
                  Based in Islamabad at The Centaurus Mall, <strong>Photography By Sufian</strong> specializes in capturing wedding celebrations, commercial projects, interior shoots, and personal portrait sessions. From intimate Nikah ceremonies to grand Barat receptions, our focus is on emotional storytelling, technical precision, and creating a relaxed environment.
                </p>
                <p>
                  Client feedback highlights our patient approach, ensuring natural expressions without the awkwardness. Whether you need cinematic wedding videography or crisp commercial imagery, every project is handled with dedication and care.
                </p>
              </div>

              <!-- Accessibility Attributes List -->
              <div v-if="enabledAccessibility.length > 0" class="pt-4 border-t border-stone-200">
                <h3 class="text-sm font-semibold text-stone-900 uppercase tracking-wide mb-3">
                  Studio &amp; Location Features
                </h3>
                <ul class="grid grid-cols-1 sm:grid-cols-2 gap-2 text-sm text-stone-700">
                  <li v-for="feat in enabledAccessibility" :key="feat" class="flex items-center gap-2">
                    <UIcon name="i-lucide-check-circle-2" class="size-4 text-emerald-600 shrink-0" />
                    <span>{{ feat }}</span>
                  </li>
                </ul>
              </div>
            </div>

            <!-- Side Card with Highlights -->
            <div class="lg:col-span-6">
              <div class="bg-white rounded-sm border border-stone-200 p-8 shadow-xs space-y-6">
                <h3 class="font-serif text-xl font-bold text-stone-900 border-b border-stone-100 pb-4">
                  Creative Services Overview
                </h3>

                <div class="space-y-4">
                  <div class="flex items-start gap-4">
                    <div class="p-3 rounded-sm bg-amber-50 text-amber-800 shrink-0 mt-1">
                      <UIcon name="i-lucide-heart-handshake" class="size-6" />
                    </div>
                    <div>
                      <h4 class="font-bold text-stone-900">Weddings &amp; Celebrations</h4>
                      <p class="text-sm text-stone-600 mt-1">
                        Nikah, Barat, Walima, and engagement photography designed to preserve every heartfelt emotion.
                      </p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="p-3 rounded-sm bg-amber-50 text-amber-800 shrink-0 mt-1">
                      <UIcon name="i-lucide-building" class="size-6" />
                    </div>
                    <div>
                      <h4 class="font-bold text-stone-900">Commercial &amp; Hospitality</h4>
                      <p class="text-sm text-stone-600 mt-1">
                        Interior photography and brand videography for businesses, hospitality management, and apartments.
                      </p>
                    </div>
                  </div>

                  <div class="flex items-start gap-4">
                    <div class="p-3 rounded-sm bg-amber-50 text-amber-800 shrink-0 mt-1">
                      <UIcon name="i-lucide-graduation-cap" class="size-6" />
                    </div>
                    <div>
                      <h4 class="font-bold text-stone-900">Graduation &amp; Portraits</h4>
                      <p class="text-sm text-stone-600 mt-1">
                        Individual portraits and graduation shoots with expert lighting, direction, and natural post-editing.
                      </p>
                    </div>
                  </div>
                </div>

                <div class="pt-4 border-t border-stone-100">
                  <a 
                    :href="telUrl" 
                    class="w-full inline-flex items-center justify-center gap-2 px-5 py-3 rounded-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors"
                  >
                    <UIcon name="i-lucide-phone" class="size-5" />
                    <span>Inquire for Dates</span>
                  </a>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- SERVICES OFFERED -->
      <section id="services" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16 space-y-3">
            <div class="inline-block text-xs font-bold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-xs">
              Specialties
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight">
              Photography &amp; Production Services
            </h2>
            <p class="text-stone-600 text-base">
              Explore our core photography, video production, and event planning categories offered across Islamabad and rawalpindi regions.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div 
              v-for="service in servicesList" 
              :key="service.title"
              class="bg-stone-50 rounded-sm border border-stone-200 p-6 flex flex-col justify-between hover:border-amber-300 transition-colors"
            >
              <div class="space-y-4">
                <div class="flex items-center justify-between">
                  <div class="p-3 rounded-xs bg-white text-(--brand-ink) border border-stone-200 shadow-2xs">
                    <UIcon :name="service.icon" class="size-6" />
                  </div>
                  <span class="text-xs font-semibold uppercase tracking-wider px-2.5 py-1 bg-stone-200/70 text-stone-700 rounded-xs">
                    {{ service.categoryTag }}
                  </span>
                </div>
                <h3 class="font-serif text-xl font-bold text-stone-900">
                  {{ service.title }}
                </h3>
                <p class="text-stone-600 text-sm leading-relaxed">
                  {{ service.description }}
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-stone-200/60 flex items-center justify-between">
                <span class="text-xs font-medium text-stone-500">Professional Equipment &amp; Editing</span>
                <a :href="telUrl" class="text-xs font-bold text-(--brand-ink) hover:underline inline-flex items-center gap-1">
                  Book Service <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- PORTFOLIO / GALLERY SECTION -->
      <section v-if="galleryImages.length > 0" id="portfolio" class="py-20 bg-stone-900 text-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-14 space-y-3">
            <div class="inline-block text-xs font-bold uppercase tracking-wider text-amber-400 bg-amber-950/60 border border-amber-800 px-3 py-1 rounded-xs">
              Client Memories &amp; Studio Shots
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-white tracking-tight">
              Featured Photos
            </h2>
            <p class="text-stone-400 text-sm sm:text-base">
              Photos shared by clients and studio showcases on Google.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(img, idx) in galleryImages" 
              :key="idx"
              class="relative rounded-sm overflow-hidden bg-stone-800 border border-stone-800 aspect-4/3 group"
            >
              <img 
                v-if="!hiddenImages[img.url]"
                :src="img.url" 
                :alt="img.alt"
                width="800"
                height="600"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-300 motion-reduce:transition-none"
                @error="handleImageError(img.url)"
              />
              <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 text-center bg-stone-800 text-stone-400">
                <UIcon name="i-lucide-image" class="size-10 mb-2 text-stone-500" />
                <span class="text-xs">Photography Showcase</span>
              </div>
              <div v-if="img.sourceName" class="absolute bottom-0 inset-x-0 p-3 bg-gradient-to-t from-black/80 to-transparent text-xs text-stone-200">
                Shared by {{ img.sourceName }} on Google
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- WHY CHOOSE US -->
      <section class="py-20 bg-stone-50 border-t border-b border-stone-200/70">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-14 space-y-3">
            <div class="inline-block text-xs font-bold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-xs">
              Client Feedback Highlights
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight">
              Why Clients Choose Sufian
            </h2>
            <p class="text-stone-600 text-base">
              Backed by 82 five-star Google reviews from brides, graduates, and business managers.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div 
              v-for="point in valuePoints" 
              :key="point.title"
              class="bg-white rounded-sm border border-stone-200 p-8 flex flex-col justify-between shadow-2xs"
            >
              <div class="space-y-4">
                <div class="size-10 rounded-full bg-amber-100 text-amber-800 flex items-center justify-center font-bold text-lg">
                  <UIcon name="i-lucide-quote" class="size-5" />
                </div>
                <h3 class="font-serif text-xl font-bold text-stone-900">
                  {{ point.title }}
                </h3>
                <p class="text-stone-700 text-sm leading-relaxed">
                  {{ point.text }}
                </p>
              </div>

              <div class="pt-6 mt-6 border-t border-stone-100 space-y-2">
                <p class="text-xs italic text-stone-600">
                  "{{ point.quote }}"
                </p>
                <div class="text-xs font-bold text-stone-900">
                  — {{ point.author }}
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- REVIEWS SECTION -->
      <section id="reviews" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            <!-- Overall Rating Summary Card -->
            <div class="lg:col-span-4 bg-stone-50 rounded-sm border border-stone-200 p-8 text-center space-y-4">
              <div class="text-xs font-bold uppercase tracking-wider text-stone-500">
                Verified Google Rating
              </div>
              <div class="text-5xl sm:text-6xl font-extrabold text-stone-900 font-serif">
                5.0
              </div>
              <div class="flex justify-center items-center gap-1 text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-amber-400" />
              </div>
              <div class="text-sm font-semibold text-stone-700">
                Based on {{ business.review_count }} Reviews
              </div>
              <p class="text-xs text-stone-500">
                100% of reviews on Google are rated 5 stars.
              </p>

              <!-- Rating distribution bars -->
              <div class="pt-4 border-t border-stone-200 text-xs space-y-2">
                <div v-for="star in [5, 4, 3, 2, 1]" :key="star" class="flex items-center gap-2">
                  <span class="w-12 text-right text-stone-600 font-medium">{{ star }} stars</span>
                  <div class="flex-1 h-2 bg-stone-200 rounded-full overflow-hidden">
                    <div 
                      class="h-full bg-amber-500" 
                      :style="{ width: star === 5 ? '100%' : '0%' }"
                    ></div>
                  </div>
                  <span class="w-8 text-left text-stone-500">
                    {{ star === 5 ? business.review_count : 0 }}
                  </span>
                </div>
              </div>
            </div>

            <!-- Review Section Header -->
            <div class="lg:col-span-8 space-y-6">
              <div class="inline-block text-xs font-bold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-xs">
                Selected Reviews
              </div>
              <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight">
                What Our Clients Say
              </h2>
              <p class="text-stone-600 text-base leading-relaxed">
                Read authentic feedback from couples, graduates, and commercial clients in Islamabad who trusted Photography By Sufian for their most significant shoots.
              </p>
            </div>
          </div>

          <!-- Reviews Grid -->
          <div class="grid grid-cols-1 md:grid-cols-2 gap-8">
            <div 
              v-for="(review, index) in business.user_reviews" 
              :key="index"
              class="bg-white rounded-sm border border-stone-200 p-6 flex flex-col justify-between shadow-2xs space-y-4"
            >
              <div class="space-y-3">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <div class="size-10 rounded-full bg-amber-100 text-amber-900 font-bold flex items-center justify-center shrink-0 border border-amber-200">
                      <img 
                        v-if="review.ProfilePicture && !hiddenImages[review.ProfilePicture]"
                        :src="review.ProfilePicture" 
                        :alt="review.Name"
                        width="40"
                        height="40"
                        loading="lazy"
                        decoding="async"
                        referrerpolicy="no-referrer"
                        class="size-10 rounded-full object-cover"
                        @error="handleImageError(review.ProfilePicture)"
                      />
                      <span v-else>{{ getInitials(review.Name) }}</span>
                    </div>
                    <div>
                      <div class="font-bold text-stone-900 text-sm">{{ review.Name }}</div>
                      <div class="text-xs text-stone-500">{{ formatDate(review.published_at) }}</div>
                    </div>
                  </div>
                  <div class="flex items-center text-amber-400">
                    <UIcon v-for="s in review.Rating" :key="s" name="i-lucide-star" class="size-4 fill-amber-400" />
                  </div>
                </div>

                <!-- Review Text -->
                <div class="text-stone-700 text-sm leading-relaxed whitespace-pre-line">
                  <p :class="[!expandedReviews[index] ? 'line-clamp-4' : '']">
                    {{ review.text_original || review.Description }}
                  </p>
                  <button 
                    v-if="(review.text_original || review.Description).length > 220"
                    type="button" 
                    class="text-xs font-bold text-(--brand-ink) hover:underline mt-2 inline-block focus-visible:ring-1 focus-visible:ring-(--brand) focus-visible:outline-hidden"
                    @click="toggleReview(index)"
                  >
                    {{ expandedReviews[index] ? 'Show less' : 'Read full review' }}
                  </button>
                </div>
              </div>

              <div class="pt-3 border-t border-stone-100 flex items-center justify-between text-xs text-stone-400">
                <span class="flex items-center gap-1">
                  <UIcon name="i-lucide-check-circle" class="size-3.5 text-emerald-600" /> Verified Google Review
                </span>
              </div>
            </div>
          </div>

          <div class="mt-12 text-center">
            <a 
              :href="business.link" 
              target="_blank" 
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 px-6 py-3 rounded-sm text-sm font-semibold text-stone-800 bg-stone-100 hover:bg-stone-200 transition-colors"
            >
              <UIcon name="i-lucide-external-link" class="size-4" />
              <span>Read all 82 reviews on Google Maps</span>
            </a>
          </div>

        </div>
      </section>

      <!-- OPENING HOURS SECTION -->
      <section id="hours" class="py-20 bg-stone-50 border-t border-b border-stone-200/80 scroll-mt-24">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12 space-y-3">
            <div class="inline-block text-xs font-bold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-xs">
              Availability
            </div>
            <h2 class="font-serif text-3xl sm:text-4xl font-bold text-stone-900 tracking-tight">
              Studio &amp; Booking Hours
            </h2>
            <p class="text-stone-600 text-sm sm:text-base">
              Photography services and consultation bookings are available 24 hours a day, 7 days a week.
            </p>
          </div>

          <div class="bg-white rounded-sm border border-stone-200 overflow-hidden shadow-2xs">
            <div class="p-4 bg-stone-100 border-b border-stone-200 flex items-center justify-between text-xs font-bold uppercase tracking-wider text-stone-600">
              <span>Day of the Week</span>
              <span>Opening Hours</span>
            </div>

            <ul class="divide-y divide-stone-100 text-sm">
              <li 
                v-for="day in weekDays" 
                :key="day"
                class="px-6 py-4 flex items-center justify-between transition-colors"
                :class="[todayName === day ? 'bg-amber-50/70 font-semibold text-stone-900' : 'text-stone-700']"
              >
                <div class="flex items-center gap-2">
                  <span class="font-medium">{{ day }}</span>
                  <span v-if="todayName === day" class="text-xs px-2 py-0.5 rounded-xs bg-amber-200 text-amber-900 font-bold">
                    Today
                  </span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-check" class="size-4 text-emerald-600" />
                  <span>{{ business.open_hours[day as keyof typeof business.open_hours]?.[0] || 'Open 24 hours' }}</span>
                </div>
              </li>
            </ul>

            <div class="p-4 bg-stone-50 border-t border-stone-200 text-center text-xs text-stone-500">
              Timezone: {{ business.timezone }} • Advance booking recommended for weekend events.
            </div>
          </div>
        </div>
      </section>

      <!-- VISIT US & MAP -->
      <section id="location" class="py-20 bg-white scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <div class="inline-block text-xs font-bold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-xs">
                Location &amp; Address
              </div>
              <h2 class="font-serif text-3xl font-bold text-stone-900 tracking-tight">
                Visit Our Studio in Islamabad
              </h2>

              <div class="space-y-4 text-stone-700 text-sm">
                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-map-pin" class="size-5 text-amber-700 shrink-0 mt-0.5" />
                  <div>
                    <div class="font-bold text-stone-900">Address</div>
                    <div class="mt-1 leading-relaxed">{{ cleanAddress }}</div>
                    <div class="text-xs text-stone-500 mt-1">Sector F-8/4, The Centaurus Mall</div>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-phone" class="size-5 text-amber-700 shrink-0 mt-0.5" />
                  <div>
                    <div class="font-bold text-stone-900">Phone &amp; Direct Call</div>
                    <a :href="telUrl" class="text-amber-800 hover:underline font-semibold mt-1 inline-block">
                      {{ business.phone }}
                    </a>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <UIcon name="i-lucide-clock" class="size-5 text-amber-700 shrink-0 mt-0.5" />
                  <div>
                    <div class="font-bold text-stone-900">Hours</div>
                    <div class="text-stone-600 mt-1">Open 24 hours daily</div>
                  </div>
                </div>
              </div>

              <div class="pt-4 flex flex-col sm:flex-row gap-3">
                <a 
                  :href="directionsUrl" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-5 py-3 rounded-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors text-sm"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" />
                  <span>Get Driving Directions</span>
                </a>

                <a 
                  :href="business.link" 
                  target="_blank" 
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-5 py-3 rounded-sm font-medium text-stone-800 bg-stone-100 hover:bg-stone-200 transition-colors text-sm"
                >
                  <UIcon name="i-lucide-external-link" class="size-4" />
                  <span>View Google Listing</span>
                </a>
              </div>
            </div>

            <!-- Embedded Map -->
            <div class="lg:col-span-7">
              <div class="rounded-sm overflow-hidden border border-stone-300 shadow-md h-96 relative bg-stone-100">
                <iframe 
                  :src="mapEmbedUrl" 
                  width="100%" 
                  height="100%" 
                  style="border:0;" 
                  allowfullscreen 
                  loading="lazy" 
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Map showing Photography By Sufian at The Centaurus Mall"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- CONTACT / FINAL CTA BANNER -->
      <section class="py-16 bg-stone-900 text-white">
        <div class="max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <h2 class="font-serif text-3xl sm:text-4xl font-bold tracking-tight">
            Ready to Capture Your Special Day?
          </h2>
          <p class="text-stone-300 text-base max-w-2xl mx-auto">
            Contact Photography By Sufian directly for wedding packages, commercial shoot availability, and event consultation in Islamabad.
          </p>

          <div class="flex flex-col sm:flex-row justify-center gap-4 pt-4">
            <a 
              :href="telUrl" 
              class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-sm font-semibold text-white bg-(--brand) hover:bg-(--brand-dark) transition-colors text-base shadow-md"
            >
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call {{ business.phone }}</span>
            </a>

            <a 
              :href="directionsUrl" 
              target="_blank" 
              rel="noopener noreferrer"
              class="inline-flex items-center justify-center gap-2 px-6 py-3.5 rounded-sm font-medium text-stone-200 bg-stone-800 hover:bg-stone-700 border border-stone-700 transition-colors text-base"
            >
              <UIcon name="i-lucide-map-pin" class="size-5 text-amber-400" />
              <span>Get Directions</span>
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- FOOTER -->
    <footer class="bg-stone-950 text-stone-400 border-t border-stone-800 text-sm py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-8 pb-8 border-b border-stone-800">
          
          <div class="space-y-3 md:col-span-2">
            <div class="font-serif text-lg font-bold text-white">
              Photography By Sufian
            </div>
            <p class="text-xs text-stone-400 max-w-sm leading-relaxed">
              Professional wedding, commercial, and event photography services based at The Centaurus Mall, Islamabad. Dedicated to preserving your most cherished moments.
            </p>
            <div class="text-xs text-amber-400 font-medium">
              ★ 5.0 Star Rating on Google (82 Reviews)
            </div>
          </div>

          <div class="space-y-2">
            <div class="text-xs font-bold uppercase tracking-wider text-stone-200">
              Quick Links
            </div>
            <ul class="space-y-1.5 text-xs">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#portfolio" class="hover:text-white transition-colors">Portfolio</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
            </ul>
          </div>

          <div class="space-y-2">
            <div class="text-xs font-bold uppercase tracking-wider text-stone-200">
              Contact &amp; Location
            </div>
            <div class="text-xs space-y-1 text-stone-400">
              <p class="font-medium text-stone-300">{{ business.phone }}</p>
              <p>The Centaurus Mall, Jinnah Avenue</p>
              <p>F 8/4 F-8, Islamabad, 44220</p>
              <p class="text-amber-400">Open 24 Hours</p>
            </div>
          </div>

        </div>

        <div class="flex flex-col sm:flex-row items-center justify-between text-xs text-stone-500 gap-4">
          <div>
            © {{ new Date().getFullYear() }} Photography By Sufian. All rights reserved.
          </div>
          <div>
            <a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:underline text-stone-400">
              View on Google Maps
            </a>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>
