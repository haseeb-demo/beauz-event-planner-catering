<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

const { data: b } = await useFetch('/api/info.json', { default: () => null })

// SEO & Metadata
const title = computed(() => {
  const name = b.value?.title || 'Event Planner'
  const city = b.value?.complete_address?.city || 'Islamabad'
  return `${name} | Catering & Event Planning in ${city}`
})

const desc = computed(() => 
  b.value?.description || `Professional catering and event planning services in ${b.value?.complete_address?.city || 'Islamabad'}. Exceptional service for your special occasions.`
)

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' },
  title: title.value
})

useSeoMeta({
  title: title.value,
  description: desc.value,
  ogTitle: title.value,
  ogDescription: desc.value,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

defineOgImage('BusinessInfo.takumi', {}, { key: 'og', width: 1200, height: 630 })
defineOgImage('BusinessInfoSquare.takumi', {}, { key: 'whatsapp', width: 800, height: 800 })

// Schema
useSchemaOrg([
  defineLocalBusiness({
    name: () => b.value?.title || '',
    address: () => ({ streetAddress: b.value?.complete_address?.street || '', addressLocality: b.value?.complete_address?.city || '', addressCountry: 'PK' }),
    telephone: () => b.value?.phone || '',
    priceRange: '$$'
  })
])

// State
const mobileMenuOpen = ref(false)
const contact = reactive({ name: '', email: '', phone: '', message: '', website: '' })
const status = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

// Helpers
const clean = (val: unknown) => typeof val === 'string' ? val.trim() : ''
const isMobile = ref(false)

onMounted(() => {
  isMobile.value = window.innerWidth < 768
  window.addEventListener('resize', () => isMobile.value = window.innerWidth < 768)
})

const submitForm = () => {
  if (contact.website) return // Honeypot
  status.value = 'sending'
  const subject = encodeURIComponent(`Enquiry from ${contact.name} via website`)
  const body = encodeURIComponent(`Name: ${contact.name}\nEmail: ${contact.email}\nPhone: ${contact.phone || 'N/A'}\n\nMessage:\n${contact.message}`)
  window.location.href = `mailto:${b.value?.emails?.[0] || 'info@example.com'}?subject=${subject}&body=${body}`
  status.value = 'success'
}
</script>

<template>
  <div class="min-h-screen bg-white text-slate-900" style="--brand: #e11d48; --brand-dark: #be123c; --brand-soft: #fff1f2; --brand-ink: #9f1239;">
    
    <!-- Header -->
    <header class="fixed top-0 inset-x-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between">
        <a href="#" class="text-xl font-bold tracking-tight text-slate-900">{{ b?.title || 'Beauz' }}</a>
        
        <div class="hidden md:flex gap-8 text-sm font-medium">
          <a href="#about" class="hover:text-(--brand)">About</a>
          <a href="#services" class="hover:text-(--brand)">Services</a>
          <a href="#contact" class="hover:text-(--brand)">Contact</a>
        </div>

        <UButton href="tel:+923455957038" size="sm" class="bg-(--brand) hover:bg-(--brand-dark)">Call Now</UButton>
      </nav>
    </header>

    <main class="pt-16">
      <!-- Hero -->
      <section class="py-20 md:py-32 px-4 text-center">
        <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 mb-6 text-balance">{{ b?.title || 'Event Planning Excellence' }}</h1>
        <p class="text-lg text-slate-600 mb-8 max-w-2xl mx-auto">Providing premium event planning and catering services in {{ b?.complete_address?.city || 'Islamabad' }}.</p>
        <div class="flex gap-4 justify-center">
          <UButton href="#contact" size="lg" class="bg-(--brand) hover:bg-(--brand-dark)">Plan Your Event</UButton>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="py-20 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4">
          <h2 class="text-3xl font-bold mb-12 text-center">Our Services</h2>
          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
              <UIcon name="i-lucide-chef-hat" class="size-8 mb-4 text-(--brand)" />
              <h3 class="text-xl font-semibold mb-2">Premium Catering</h3>
              <p class="text-slate-600">Customized menus for every occasion.</p>
            </div>
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
              <UIcon name="i-lucide-calendar-days" class="size-8 mb-4 text-(--brand)" />
              <h3 class="text-xl font-semibold mb-2">Event Planning</h3>
              <p class="text-slate-600">Complete coordination and management.</p>
            </div>
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100">
              <UIcon name="i-lucide-party-popper" class="size-8 mb-4 text-(--brand)" />
              <h3 class="text-xl font-semibold mb-2">Special Occasions</h3>
              <p class="text-slate-600">Making your big days memorable.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact -->
      <section id="contact" class="py-20 px-4 max-w-5xl mx-auto">
        <h2 class="text-3xl font-bold mb-12 text-center">Get In Touch</h2>
        <div class="grid md:grid-cols-2 gap-12">
          <div class="space-y-6">
            <h3 class="text-xl font-semibold">Contact Details</h3>
            <p class="flex items-center gap-3"><UIcon name="i-lucide-phone" /> {{ b?.phone || 'N/A' }}</p>
            <p class="flex items-center gap-3"><UIcon name="i-lucide-map-pin" /> {{ b?.address || 'Islamabad, Pakistan' }}</p>
          </div>
          <form @submit.prevent="submitForm" class="space-y-4">
            <input type="hidden" name="website" tabindex="-1" v-model="contact.website" />
            <div>
              <label class="block text-sm font-medium mb-1">Name</label>
              <input v-model="contact.name" required class="w-full p-2 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Email</label>
              <input v-model="contact.email" type="email" required class="w-full p-2 border rounded-md" />
            </div>
            <div>
              <label class="block text-sm font-medium mb-1">Message</label>
              <textarea v-model="contact.message" required class="w-full p-2 border rounded-md h-32"></textarea>
            </div>
            <p class="text-xs text-slate-500">This form opens your email app with your message ready to send.</p>
            <UButton type="submit" class="w-full bg-(--brand) hover:bg-(--brand-dark)">Open Email App</UButton>
          </form>
        </div>
      </section>
    </main>

    <footer class="py-12 border-t text-center text-slate-500 text-sm">
      &copy; {{ new Date().getFullYear() }} {{ b?.title || 'Beauz Event Planner' }}. All rights reserved.
    </footer>

    <!-- Mobile Bar -->
    <div v-if="isMobile" class="fixed bottom-0 inset-x-0 p-4 bg-white border-t flex gap-4 md:hidden pb-[env(safe-area-inset-bottom)] z-40">
      <UButton href="tel:+923455957038" class="flex-1 bg-(--brand)">Call</UButton>
      <UButton href="#contact" class="flex-1" variant="outline">Email</UButton>
    </div>
  </div>
</template>
