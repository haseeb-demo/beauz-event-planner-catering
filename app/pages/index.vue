<script setup lang="ts">
definePageMeta({
  colorMode: 'light'
})

// Business Data (Single Source of Truth)
const business = {
  title: "Beauz Event Planner & Catering",
  category: "Catering food and drink supplier",
  categories: ["Catering food and drink supplier"],
  address: "21 Street 787, G-12, Islamabad, Pakistan",
  complete_address: {
    borough: "G-12",
    street: "21 Street 787",
    city: "Islamabad",
    postal_code: "",
    state: "",
    country: "PK"
  },
  phone: "+92 345 5957038",
  latitude: 33.6508807,
  longitude: 72.9746369,
  open_hours: {
    Monday: ["12 PM–12 AM"],
    Tuesday: ["12 PM–12 AM"],
    Wednesday: ["12 PM–12 AM"],
    Thursday: ["12 PM–12 AM"],
    Friday: ["12 PM–12 AM"],
    Saturday: ["12 PM–12 AM"],
    Sunday: ["12 PM–12 AM"]
  },
  timezone: "Asia/Karachi",
  review_count: 1,
  review_rating: 5,
  reviews_per_rating: {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 1
  },
  user_reviews: [
    {
      Name: "Ichu",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJWxWXMn-Uu079BIhhinAXVnzb8WLynTQXForS49RkDOlyHfQ=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "",
      Images: null,
      When: "3 years ago",
      review_id: "ChdDSUhNMG9nS0VJQ0FnSUQtNDhDSDRnRRAB",
      source: "Google",
      rating_scale: 5,
      rating_float: 5,
      author_url: "https://www.google.com/maps/contrib/100535782620325157632/reviews?hl=en-US",
      posted_at_unix_micros: 1670494023823986,
      updated_at_unix_micros: 1670494023823986,
      language: "",
      translated_lang": "",
      text_original": "",
      text_translated": "",
      published_at: "2022-12-08T10:07:03.823986Z"
    }
  ],
  link: "https://www.google.com/maps/place/Beauz+Event+Planner+%26+Catering/data=!4m7!3m6!1s0x38df97fa73dff5e7:0xdd5a0a2de631bc60!8m2!3d33.6508807!4d72.9746369!16s%2Fg%2F11q2w2zny7!19sChIJ5_Xfc_qX3zgRYLwx5i0KWt0?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  place_id: "ChIJ5_Xfc_qX3zgRYLwx5i0KWt0"
}

// SEO & Head Meta Setup
useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${business.title} | Catering & Event Services in Islamabad`,
  description: `Beauz Event Planner & Catering provides professional event planning, food, and drink catering services in G-12, Islamabad. Rated 5.0 stars on Google.`,
  ogTitle: `${business.title} | Catering & Event Services in Islamabad`,
  ogDescription: `Professional catering and event planning services in G-12, Islamabad. Call +92 345 5957038 for bookings and inquiries.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${business.title} | Catering & Event Services in Islamabad`,
  twitterDescription: `Professional catering and event planning services in G-12, Islamabad. Call +92 345 5957038 for bookings and inquiries.`
})

// Mandatory Open Graph Image Declarations
defineOgImage(
  'BusinessInfo.takumi',
  {},
  {
    key: 'og',
    width: 1200,
    height: 630
  }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  {
    key: 'whatsapp',
    width: 800,
    height: 800
  }
)

// Schema.org Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
    category: business.category,
    address: {
      streetAddress: business.complete_address.street,
      addressLocality: business.complete_address.city,
      addressRegion: business.complete_address.borough,
      addressCountry: business.complete_address.country
    },
    geo: {
      latitude: business.latitude,
      longitude: business.longitude
    },
    telephone: business.phone,
    url: business.link,
    aggregateRating: {
      ratingValue: business.review_rating,
      reviewCount: business.review_count
    }
  })
])

// Dynamic State & Hydration Safety
const isMobileMenuOpen = ref(false)
const todayDayName = ref<string | null>(null)

onMounted(() => {
  try {
    if (business.timezone) {
      todayDayName.value = new Intl.DateTimeFormat('en-US', {
        weekday: 'long',
        timeZone: business.timezone
      }).format(new Date())
    }
  } catch {
    todayDayName.value = null
  }

  const handleKeyDown = (e: KeyboardEvent) => {
    if (e.key === 'Escape' && isMobileMenuOpen.value) {
      isMobileMenuOpen.value = false
    }
  }
  window.addEventListener('keydown', handleKeyDown)
  onUnmounted(() => {
    window.removeEventListener('keydown', handleKeyDown)
  })
})

const closeMobileMenu = () => {
  isMobileMenuOpen.value = false
}

// Derived Computed Facts
const phoneClean = computed(() => business.phone.replace(/[^\d+]/g, ''))
const phoneHref = computed(() => `tel:${phoneClean.value}`)

const formattedAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.country === 'PK' ? 'Pakistan' : business.complete_address.country
  ].filter(Boolean)
  return parts.length > 0 ? parts.join(', ') : business.address
})

const googleMapsDirectionsUrl = computed(() => {
  if (business.latitude && business.longitude) {
    let url = `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
    if (business.place_id) {
      url += `&destination_place_id=${business.place_id}`
    }
    return url
  }
  return `https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(business.address)}`
})

const mapEmbedUrl = computed(() => {
  return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
})

const daysOfWeek = ['Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday', 'Sunday']

const normalizedHours = computed(() => {
  return daysOfWeek.map((day) => {
    const rawList = business.open_hours[day as keyof typeof business.open_hours]
    const hoursText = rawList && rawList.length > 0 ? rawList.join(', ') : 'Closed'
    return {
      day,
      hours: hoursText,
      isToday: todayDayName.value === day
    }
  })
})

const todayHoursText = computed(() => {
  if (!todayDayName.value) return null
  const found = normalizedHours.value.find((h) => h.day === todayDayName.value)
  return found ? found.hours : null
})

const formatDate = (isoString: string) => {
  if (!isoString) return ''
  try {
    const date = new Date(isoString)
    return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(date)
  } catch {
    return ''
  }
}

// Brand Dynamic Theme Tokens
const brandStyles = {
  '--brand': '#059669',
  '--brand-dark': '#047857',
  '--brand-soft': '#ecfdf5',
  '--brand-ink': '#065f46'
}
</script>

<template>
  <div :style="brandStyles" class="min-h-dvh bg-slate-50 font-sans text-slate-800 antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <!-- Skip to Content Link -->
    <a
      href="#main-content"
      class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:bg-white focus:p-4 focus:text-slate-900 focus:shadow-lg focus:outline-hidden"
    >
      Skip to main content
    </a>

    <!-- Sticky Header Navigation -->
    <header class="sticky top-0 z-40 border-b border-slate-200/80 bg-white/95 backdrop-blur-xs">
      <div class="mx-auto flex max-w-7xl items-center justify-between px-4 py-3 sm:px-6 lg:px-8">
        <a
          href="#"
          class="text-lg font-bold tracking-tight text-slate-900 transition-colors hover:text-(--brand-ink) focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2"
        >
          {{ business.title }}
        </a>

        <!-- Desktop Navigation Links -->
        <nav aria-label="Main Navigation" class="hidden items-center gap-8 md:flex">
          <a
            href="#about"
            class="text-sm font-medium text-slate-600 transition-colors hover:text-slate-900 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2"
          >
            About
          </a>
          <a
            href="#services"
            class="text-sm font-medium text-slate-600 transition-colors hover:text-slate-900 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2"
          >
            Services
          </a>
          <a
            href="#reviews"
            class="text-sm font-medium text-slate-600 transition-colors hover:text-slate-900 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2"
          >
            Reviews
          </a>
          <a
            href="#hours"
            class="text-sm font-medium text-slate-600 transition-colors hover:text-slate-900 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2"
          >
            Hours
          </a>
          <a
            href="#location"
            class="text-sm font-medium text-slate-600 transition-colors hover:text-slate-900 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2"
          >
            Location
          </a>
        </nav>

        <!-- Primary CTA Button (Desktop) -->
        <div class="hidden items-center gap-3 md:flex">
          <a
            :href="phoneHref"
            class="inline-flex min-h-[44px] items-center justify-center gap-2 rounded-lg bg-(--brand) px-4 py-2.5 text-sm font-semibold text-white shadow-xs transition-colors hover:bg-(--brand-dark) focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 motion-reduce:transition-none"
          >
            <UIcon name="i-lucide-phone" class="size-4 shrink-0" aria-hidden="true" />
            <span>Call {{ business.phone }}</span>
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button
          type="button"
          class="inline-flex min-h-[44px] min-w-[44px] items-center justify-center rounded-lg p-2 text-slate-700 hover:bg-slate-100 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 md:hidden"
          :aria-expanded="isMobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle Navigation Menu"
          @click="isMobileMenuOpen = !isMobileMenuOpen"
        >
          <UIcon :name="isMobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" aria-hidden="true" />
        </button>
      </div>

      <!-- Mobile Dropdown Navigation -->
      <div
        id="mobile-menu"
        v-show="isMobileMenuOpen"
        class="border-b border-slate-200 bg-white px-4 pt-2 pb-6 md:hidden"
      >
        <nav aria-label="Mobile Navigation" class="flex flex-col gap-3">
          <a
            href="#about"
            class="rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
            @click="closeMobileMenu"
          >
            About
          </a>
          <a
            href="#services"
            class="rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
            @click="closeMobileMenu"
          >
            Services
          </a>
          <a
            href="#reviews"
            class="rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
            @click="closeMobileMenu"
          >
            Reviews
          </a>
          <a
            href="#hours"
            class="rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
            @click="closeMobileMenu"
          >
            Hours
          </a>
          <a
            href="#location"
            class="rounded-md px-3 py-2 text-base font-medium text-slate-700 hover:bg-slate-50 hover:text-slate-900"
            @click="closeMobileMenu"
          >
            Location
          </a>
          <div class="mt-2 pt-2 border-t border-slate-100">
            <a
              :href="phoneHref"
              class="flex min-h-[44px] w-full items-center justify-center gap-2 rounded-lg bg-(--brand) px-4 py-2.5 text-base font-semibold text-white shadow-xs hover:bg-(--brand-dark)"
              @click="closeMobileMenu"
            >
              <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
              <span>Call {{ business.phone }}</span>
            </a>
          </div>
        </nav>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden bg-white py-16 sm:py-24">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl">
            <div class="mb-4 inline-flex items-center gap-2 rounded-full bg-(--brand-soft) px-3 py-1 text-xs font-semibold text-(--brand-ink)">
              <UIcon name="i-lucide-map-pin" class="size-3.5 shrink-0" aria-hidden="true" />
              <span>{{ business.complete_address.borough }}, {{ business.complete_address.city }}</span>
            </div>
            <h1 class="text-4xl font-extrabold tracking-tight text-slate-900 sm:text-5xl lg:text-6xl text-balance">
              {{ business.title }}
            </h1>
            <p class="mt-5 text-xl leading-8 text-slate-600 text-pretty">
              Professional catering, food &amp; drink supply, and event planning services based in G-12, Islamabad. Delivering exceptional culinary experiences for your special occasions.
            </p>

            <!-- Rating badge -->
            <div class="mt-6 flex items-center gap-3">
              <div class="flex items-center text-amber-400" aria-label="5 out of 5 stars rating">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-amber-400" aria-hidden="true" />
              </div>
              <span class="text-sm font-semibold text-slate-900">
                {{ business.review_rating.toFixed(1) }}
              </span>
              <span class="text-sm text-slate-500">
                ({{ business.review_count }} review on Google)
              </span>
            </div>

            <!-- Hero Action Buttons -->
            <div class="mt-8 flex flex-wrap items-center gap-4">
              <a
                :href="phoneHref"
                class="inline-flex min-h-[44px] items-center justify-center gap-2 rounded-xl bg-(--brand) px-6 py-3.5 text-base font-semibold text-white shadow-sm transition-colors hover:bg-(--brand-dark) focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 motion-reduce:transition-none"
              >
                <UIcon name="i-lucide-phone" class="size-5 shrink-0" aria-hidden="true" />
                <span>Call Us for Inquiries</span>
              </a>
              <a
                :href="googleMapsDirectionsUrl"
                target="_blank"
                rel="noopener noreferrer"
                class="inline-flex min-h-[44px] items-center justify-center gap-2 rounded-xl border border-slate-300 bg-white px-6 py-3.5 text-base font-semibold text-slate-700 shadow-xs transition-colors hover:bg-slate-50 focus-visible:outline-hidden focus-visible:ring-2 focus-visible:ring-(--brand) focus-visible:ring-offset-2 motion-reduce:transition-none"
              >
                <UIcon name="i-lucide-map-pin" class="size-5 shrink-0 text-slate-500" aria-hidden="true" />
                <span>Get Directions</span>
              </a>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-y border-slate-200 bg-slate-100/70 py-6">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 gap-4 sm:grid-cols-4 lg:gap-8">
            <div class="flex items-center gap-3">
              <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-white shadow-xs text-(--brand-ink)">
                <UIcon name="i-lucide-star" class="size-5 fill-amber-400 text-amber-400" aria-hidden="true" />
              </div>
              <div>
                <p class="text-xs font-medium text-slate-500">Rating</p>
                <p class="text-sm font-bold text-slate-900">5.0 Star Rating</p>
              </div>
            </div>

            <div class="flex items-center gap-3">
              <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-white shadow-xs text-(--brand-ink)">
                <UIcon name="i-lucide-utensils" class="size-5" aria-hidden="true" />
              </div>
              <div>
                <p class="text-xs font-medium text-slate-500">Specialty</p>
                <p class="text-sm font-bold text-slate-900">Catering &amp; Events</p>
              </div>
            </div>

            <div class="flex items-center gap-3">
              <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-white shadow-xs text-(--brand-ink)">
                <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
              </div>
              <div>
                <p class="text-xs font-medium text-slate-500">Location</p>
                <p class="text-sm font-bold text-slate-900">G-12, Islamabad</p>
              </div>
            </div>

            <div class="flex items-center gap-3">
              <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-white shadow-xs text-(--brand-ink)">
                <UIcon name="i-lucide-clock" class="size-5" aria-hidden="true" />
              </div>
              <div>
                <p class="text-xs font-medium text-slate-500">Hours Today</p>
                <p class="text-sm font-bold text-slate-900">
                  <span v-if="todayHoursText">{{ todayHoursText }}</span>
                  <span v-else>12 PM–12 AM</span>
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 bg-white py-16 sm:py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 items-center gap-12 lg:grid-cols-12">
            <div class="lg:col-span-7">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">
                Dedicated Event Planning &amp; Food Catering in Islamabad
              </h2>
              <p class="mt-4 text-base leading-7 text-slate-600 sm:text-lg">
                Beauz Event Planner &amp; Catering operates out of G-12, Islamabad, providing event planning and catering food and drink supply services. We are open seven days a week from 12:00 PM to 12:00 AM to handle your catering demands and event coordination.
              </p>
              <p class="mt-4 text-base leading-7 text-slate-600 sm:text-lg">
                Whether organizing a private gathering or supplying food for an event, we focus on responsive service and reliable execution throughout Islamabad.
              </p>
              <div class="mt-8 flex flex-wrap gap-4">
                <div class="flex items-center gap-2 rounded-lg bg-slate-100 px-3.5 py-2 text-sm font-medium text-slate-700">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-(--brand-ink)" aria-hidden="true" />
                  <span>Catering Food &amp; Drink Supplier</span>
                </div>
                <div class="flex items-center gap-2 rounded-lg bg-slate-100 px-3.5 py-2 text-sm font-medium text-slate-700">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-(--brand-ink)" aria-hidden="true" />
                  <span>Open 7 Days a Week</span>
                </div>
                <div class="flex items-center gap-2 rounded-lg bg-slate-100 px-3.5 py-2 text-sm font-medium text-slate-700">
                  <UIcon name="i-lucide-check-circle" class="size-4 text-(--brand-ink)" aria-hidden="true" />
                  <span>G-12, Islamabad Location</span>
                </div>
              </div>
            </div>

            <!-- Feature Card Representation -->
            <div class="lg:col-span-5">
              <div class="rounded-2xl border border-slate-200 bg-slate-50 p-8 shadow-xs">
                <h3 class="text-xl font-bold text-slate-900">Quick Business Details</h3>
                <dl class="mt-6 space-y-4 text-sm leading-6">
                  <div class="flex justify-between border-b border-slate-200/80 pb-3">
                    <dt class="font-medium text-slate-500">Category</dt>
                    <dd class="font-semibold text-slate-900 text-right">{{ business.category }}</dd>
                  </div>
                  <div class="flex justify-between border-b border-slate-200/80 pb-3">
                    <dt class="font-medium text-slate-500">Service Area</dt>
                    <dd class="font-semibold text-slate-900 text-right">Islamabad &amp; Surrounding Areas</dd>
                  </div>
                  <div class="flex justify-between border-b border-slate-200/80 pb-3">
                    <dt class="font-medium text-slate-500">Direct Contact</dt>
                    <dd class="font-semibold text-(--brand-ink) text-right">
                      <a :href="phoneHref" class="hover:underline">{{ business.phone }}</a>
                    </dd>
                  </div>
                  <div class="flex justify-between pt-1">
                    <dt class="font-medium text-slate-500">Operating Schedule</dt>
                    <dd class="font-semibold text-slate-900 text-right">Daily: 12:00 PM – 12:00 AM</dd>
                  </div>
                </dl>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Offerings / Services Section -->
      <section id="services" class="scroll-mt-24 border-t border-slate-200 bg-slate-50 py-16 sm:py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">
              Our Core Services
            </h2>
            <p class="mt-3 text-lg text-slate-600">
              We focus on food and drink supply for gatherings along with event management support.
            </p>
          </div>

          <div class="mt-12 grid grid-cols-1 gap-8 sm:grid-cols-2 lg:grid-cols-2">
            <!-- Service Item 1 -->
            <div class="rounded-2xl border border-slate-200 bg-white p-8 shadow-xs">
              <div class="flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-utensils-crossed" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="mt-6 text-xl font-bold text-slate-900">Food &amp; Drink Catering</h3>
              <p class="mt-3 text-sm leading-6 text-slate-600">
                Complete catering services providing quality food and beverage solutions tailored for events, parties, and social functions in Islamabad.
              </p>
            </div>

            <!-- Service Item 2 -->
            <div class="rounded-2xl border border-slate-200 bg-white p-8 shadow-xs">
              <div class="flex size-12 items-center justify-center rounded-xl bg-(--brand-soft) text-(--brand-ink)">
                <UIcon name="i-lucide-calendar-heart" class="size-6" aria-hidden="true" />
              </div>
              <h3 class="mt-6 text-xl font-bold text-slate-900">Event Planning Coordination</h3>
              <p class="mt-3 text-sm leading-6 text-slate-600">
                Assistance with planning logistics and setup to ensure your catering and event execution proceed smoothly from start to finish.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="scroll-mt-24 bg-white py-16 sm:py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-12 lg:grid-cols-12">
            <!-- Summary Column -->
            <div class="lg:col-span-4">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">Selected Reviews</h2>
              <p class="mt-2 text-base text-slate-600">Google customer feedback for our services.</p>

              <div class="mt-6 flex items-baseline gap-3">
                <span class="text-5xl font-extrabold text-slate-900">{{ business.review_rating.toFixed(1) }}</span>
                <div>
                  <div class="flex items-center text-amber-400">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-amber-400" aria-hidden="true" />
                  </div>
                  <p class="mt-1 text-xs text-slate-500">Based on {{ business.review_count }} review</p>
                </div>
              </div>

              <!-- Rating Distribution Bar -->
              <div class="mt-6 space-y-2">
                <div v-for="stars in [5, 4, 3, 2, 1]" :key="stars" class="flex items-center gap-3 text-xs">
                  <span class="w-3 font-medium text-slate-600">{{ stars }}</span>
                  <UIcon name="i-lucide-star" class="size-3 text-slate-400" aria-hidden="true" />
                  <div class="h-2 grow overflow-hidden rounded-full bg-slate-100">
                    <div
                      class="h-full rounded-full bg-amber-400"
                      :style="{ width: stars === 5 ? '100%' : '0%' }"
                    ></div>
                  </div>
                  <span class="w-6 text-right text-slate-400">
                    {{ stars === 5 ? '1' : '0' }}
                  </span>
                </div>
              </div>

              <div class="mt-8">
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex min-h-[44px] items-center gap-2 text-sm font-semibold text-(--brand-ink) hover:underline"
                >
                  <span>View listing on Google Maps</span>
                  <UIcon name="i-lucide-external-link" class="size-4" aria-hidden="true" />
                </a>
              </div>
            </div>

            <!-- Review Cards Column -->
            <div class="lg:col-span-8">
              <div class="space-y-6">
                <div
                  v-for="(review, index) in business.user_reviews"
                  :key="index"
                  class="rounded-2xl border border-slate-200 bg-slate-50 p-6 shadow-xs"
                >
                  <div class="flex items-center justify-between gap-4">
                    <div class="flex items-center gap-3">
                      <UAvatar
                        :src="review.ProfilePicture || undefined"
                        :alt="review.Name"
                        size="md"
                        class="bg-slate-200"
                      />
                      <div>
                        <p class="text-sm font-bold text-slate-900">{{ review.Name }}</p>
                        <p class="text-xs text-slate-500">{{ formatDate(review.published_at) }}</p>
                      </div>
                    </div>
                    <div class="flex items-center text-amber-400">
                      <UIcon
                        v-for="i in 5"
                        :key="i"
                        name="i-lucide-star"
                        class="size-4"
                        :class="i <= review.Rating ? 'fill-amber-400 text-amber-400' : 'text-slate-300'"
                        aria-hidden="true"
                      />
                    </div>
                  </div>

                  <p class="mt-4 text-sm italic text-slate-600">
                    Verified Google rating submitted for Beauz Event Planner &amp; Catering.
                  </p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section id="hours" class="scroll-mt-24 border-t border-slate-200 bg-slate-50 py-16 sm:py-20">
        <div class="mx-auto max-w-4xl px-4 sm:px-6 lg:px-8">
          <div class="text-center">
            <h2 class="text-3xl font-bold tracking-tight text-slate-900 sm:text-4xl">Opening Hours</h2>
            <p class="mt-2 text-base text-slate-600">We are open daily for your catering orders and planning queries.</p>
          </div>

          <div class="mt-10 overflow-hidden rounded-2xl border border-slate-200 bg-white shadow-xs">
            <ul role="list" class="divide-y divide-slate-100">
              <li
                v-for="item in normalizedHours"
                :key="item.day"
                class="flex items-center justify-between px-6 py-4 text-sm transition-colors"
                :class="item.isToday ? 'bg-(--brand-soft) font-semibold text-(--brand-ink)' : 'text-slate-700'"
              >
                <div class="flex items-center gap-2">
                  <span>{{ item.day }}</span>
                  <span
                    v-if="item.isToday"
                    class="rounded-full bg-(--brand) px-2 py-0.5 text-xs font-bold text-white"
                  >
                    Today
                  </span>
                </div>
                <span class="font-mono text-xs sm:text-sm">{{ item.hours }}</span>
              </li>
            </ul>
          </div>
        </div>
      </section>

      <!-- Visit Us / Location Section -->
      <section id="location" class="scroll-mt-24 bg-white py-16 sm:py-20">
        <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 gap-12 lg:grid-cols-12">
            <div class="lg:col-span-5">
              <h2 class="text-3xl font-bold tracking-tight text-slate-900">Visit Our Office</h2>
              <p class="mt-3 text-slate-600">Located in Sector G-12, Islamabad.</p>

              <div class="mt-8 space-y-6">
                <div class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-slate-900">Address</h3>
                    <p class="mt-1 text-sm text-slate-600">{{ formattedAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="flex size-10 shrink-0 items-center justify-center rounded-lg bg-(--brand-soft) text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="text-sm font-semibold text-slate-900">Phone</h3>
                    <p class="mt-1 text-sm text-slate-600">
                      <a :href="phoneHref" class="font-semibold text-(--brand-ink) hover:underline">
                        {{ business.phone }}
                      </a>
                    </p>
                  </div>
                </div>
              </div>

              <div class="mt-8">
                <a
                  :href="googleMapsDirectionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex min-h-[44px] items-center justify-center gap-2 rounded-xl bg-(--brand) px-6 py-3 text-sm font-semibold text-white shadow-xs hover:bg-(--brand-dark)"
                >
                  <UIcon name="i-lucide-navigation" class="size-4" aria-hidden="true" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <!-- Embedded Google Map -->
            <div class="lg:col-span-7">
              <div class="h-96 w-full overflow-hidden rounded-2xl border border-slate-200 bg-slate-100 shadow-xs">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border: 0"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :title="`Map showing location of ${business.title}`"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact CTA Section -->
      <section id="contact" class="scroll-mt-24 border-t border-slate-200 bg-slate-900 py-16 text-white sm:py-20">
        <div class="mx-auto max-w-7xl px-4 text-center sm:px-6 lg:px-8">
          <h2 class="text-3xl font-bold tracking-tight sm:text-4xl">
            Plan Your Next Event Catering
          </h2>
          <p class="mx-auto mt-4 max-w-2xl text-base text-slate-300 sm:text-lg">
            Contact Beauz Event Planner &amp; Catering to discuss food, drink, and event coordination in Islamabad.
          </p>
          <div class="mt-8 flex flex-wrap justify-center gap-4">
            <a
              :href="phoneHref"
              class="inline-flex min-h-[44px] items-center gap-2 rounded-xl bg-(--brand) px-6 py-3.5 text-base font-semibold text-white shadow-xs transition-colors hover:bg-(--brand-dark)"
            >
              <UIcon name="i-lucide-phone" class="size-5" aria-hidden="true" />
              <span>Call {{ business.phone }}</span>
            </a>
            <a
              :href="googleMapsDirectionsUrl"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex min-h-[44px] items-center gap-2 rounded-xl border border-slate-700 bg-slate-800 px-6 py-3.5 text-base font-semibold text-slate-200 shadow-xs hover:bg-slate-700 hover:text-white"
            >
              <UIcon name="i-lucide-map-pin" class="size-5" aria-hidden="true" />
              <span>Directions</span>
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="border-t border-slate-200 bg-white py-12 text-slate-600">
      <div class="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 gap-8 md:grid-cols-4">
          <div class="md:col-span-2">
            <p class="text-lg font-bold text-slate-900">{{ business.title }}</p>
            <p class="mt-2 text-sm text-slate-500">
              Catering food and drink supplier &amp; event planning services in G-12, Islamabad.
            </p>
            <p class="mt-4 text-xs text-slate-400">
              &copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.
            </p>
          </div>

          <div>
            <p class="text-sm font-semibold text-slate-900">Navigation</p>
            <ul role="list" class="mt-3 space-y-2 text-sm">
              <li><a href="#about" class="hover:text-slate-900">About</a></li>
              <li><a href="#services" class="hover:text-slate-900">Services</a></li>
              <li><a href="#reviews" class="hover:text-slate-900">Reviews</a></li>
              <li><a href="#hours" class="hover:text-slate-900">Hours</a></li>
              <li><a href="#location" class="hover:text-slate-900">Location</a></li>
            </ul>
          </div>

          <div>
            <p class="text-sm font-semibold text-slate-900">Contact &amp; Address</p>
            <address class="mt-3 space-y-2 text-sm not-italic">
              <p>{{ formattedAddress }}</p>
              <p>
                <a :href="phoneHref" class="font-medium text-(--brand-ink) hover:underline">
                  {{ business.phone }}
                </a>
              </p>
              <p class="text-xs text-slate-500">Daily: 12:00 PM – 12:00 AM</p>
            </address>
          </div>
        </div>
      </div>
    </footer>
  </div>
</template>
