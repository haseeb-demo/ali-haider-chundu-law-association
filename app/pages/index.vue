<script setup lang="ts">
import { defineLocalBusiness, useSchemaOrg } from '#imports'

/**
 * ALI HAIDER CHUNDU LAW ASSOCIATION
 * Professional Legal Landing Page - Nuxt 4
 * Built with defensive programming, Tailwind CSS v4, and conversion-focused copy.
 */

definePageMeta({
  colorMode: 'light'
})

// Data Fetching
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive Data Mapping
const b = computed(() => {
  const data = live.value || {}
  return {
    title: cleanString(data.title) || 'Ali Haider Chundu Law Association',
    category: cleanString(data.category) || 'Lawyers Association',
    description: cleanString(data.description),
    phone: cleanString(data.phone),
    address: cleanString(data.address),
    city: cleanString(data.complete_address?.city) || 'Lahore',
    country: cleanString(data.complete_address?.country) || 'Pakistan',
    lat: safeNumber(data.latitude),
    lng: safeNumber(data.longtitude || data.longitude),
    rating: safeNumber(data.review_rating),
    reviewCount: safeNumber(data.review_count),
    reviews: safeArray(data.user_reviews).filter(r => cleanString(r.Description || r.text_original)),
    hours: data.open_hours || null,
    thumbnail: data.thumbnail || '',
    images: safeArray(data.images),
    website: cleanString(data.web_site),
    email: 'contact@example.com' // Placeholder as no email provided in JSON
  }
})

// Helper Functions
function cleanString(val: unknown): string {
  if (typeof val !== 'string') return ''
  const trimmed = val.trim().replace(/\s+/g, ' ')
  return (trimmed.toLowerCase() === 'n/a' || !trimmed) ? '' : trimmed
}

function safeArray<T>(val: unknown): T[] {
  return Array.isArray(val) ? val as T[] : []
}

function safeNumber(val: unknown): number | null {
  if (val === null || val === undefined || val === '') return null
  const n = Number(val)
  return Number.isFinite(n) ? n : null
}

// SEO & Meta
const seoTitle = computed(() => `${b.value.title} | ${b.value.category} in ${b.value.city}`)
const seoDesc = computed(() => `Ali Haider Chundu Law Association offers expert legal services and consultancy in ${b.value.city}. Specializing in medical law, registration matters, and PHC consultancy.`)

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

// Structured Data
useSchemaOrg([
  defineLocalBusiness({
    name: b.value.title,
    address: {
      streetAddress: b.value.address,
      addressLocality: b.value.city,
      addressCountry: b.value.country
    },
    geo: b.value.lat && b.value.lng ? {
      latitude: b.value.lat,
      longitude: b.value.lng
    } : undefined,
    telephone: b.value.phone,
    image: b.value.thumbnail,
    aggregateRating: b.value.rating ? {
      ratingValue: b.value.rating,
      reviewCount: b.value.reviewCount
    } : undefined
  })
])

// OG Images
defineOgImage(
  'BusinessInfo.takumi',
  {},
  { key: 'og', width: 1200, height: 630 }
)

defineOgImage(
  'BusinessInfoSquare.takumi',
  {},
  { key: 'whatsapp', width: 800, height: 800 }
)

// UI State
const isMenuOpen = ref(false)
const todayName = ref('')
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formData = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

onMounted(() => {
  todayName.value = new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(new Date())
  window.addEventListener('keydown', (e) => {
    if (e.key === 'Escape') isMenuOpen.value = false
  })
})

// Contact Handling
const handleSubmit = () => {
  if (formData.website) {
    formStatus.value = 'success'
    return
  }

  if (!formData.name || !formData.email || !formData.message) return

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Legal Enquiry from ${formData.name.trim()}`)
  const body = encodeURIComponent(
    `Name: ${formData.name.trim()}\n` +
    `Email: ${formData.email.trim()}\n` +
    `Phone: ${formData.phone.trim() || 'Not provided'}\n\n` +
    `Message:\n${formData.message.trim()}`
  )

  window.location.href = `mailto:${b.value.email}?subject=${subject}&body=${body}`

  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// Navigation items
const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Expertise', href: '#expertise' },
  { name: 'Testimonials', href: '#reviews' },
  { name: 'Location', href: '#location' },
  { name: 'Contact', href: '#contact' }
]

// Stock Images Fallback
const stockHero = 'https://images.unsplash.com/photo-1589829545856-d10d557cf95f?auto=format&fit=crop&q=80&w=1200'
const stockConsult = 'https://images.unsplash.com/photo-1505664194779-8beaceb93744?auto=format&fit=crop&q=80&w=800'
const stockLaw = 'https://images.unsplash.com/photo-1450101499163-c8848c66ca85?auto=format&fit=crop&q=80&w=800'
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-blue-100" :style="{
    '--brand': '#1e293b',
    '--brand-dark': '#0f172a',
    '--brand-soft': '#f1f5f9',
    '--brand-ink': '#1e293b'
  }">
    <!-- Accessibility: Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 focus:z-50 focus:px-4 focus:py-2 focus:bg-white focus:shadow-lg focus:rounded-md focus:outline-blue-600">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <div class="flex items-center gap-2">
          <div class="size-10 bg-(--brand) rounded flex items-center justify-center text-white font-bold text-xl">A</div>
          <span class="font-bold text-lg tracking-tight sm:block hidden">{{ b.title }}</span>
          <span class="font-bold text-lg tracking-tight sm:hidden block truncate max-w-[200px]">AHC Law</span>
        </div>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="text-sm font-medium text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ link.name }}
          </a>
          <UButton :to="`tel:${b.phone}`" color="white" variant="solid" class="shadow-sm border border-slate-200">
            {{ b.phone }}
          </UButton>
        </nav>

        <!-- Mobile Menu Toggle -->
        <button 
          @click="isMenuOpen = !isMenuOpen"
          class="md:hidden p-2 text-slate-600"
          aria-label="Toggle Menu"
          :aria-expanded="isMenuOpen"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Nav Dropdown -->
      <Transition 
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-2"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-2"
      >
        <nav v-if="isMenuOpen" class="md:hidden bg-white border-b border-slate-100 absolute w-full left-0 px-4 py-6 shadow-xl">
          <div class="flex flex-col gap-4">
            <a 
              v-for="link in navLinks" 
              :key="link.href" 
              :href="link.href" 
              @click="isMenuOpen = false"
              class="text-lg font-medium text-slate-800 py-2 border-b border-slate-50"
            >
              {{ link.name }}
            </a>
            <UButton block :to="`tel:${b.phone}`" size="xl">
              Call Now
            </UButton>
          </div>
        </nav>
      </Transition>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative pt-12 pb-20 lg:pt-24 lg:pb-32 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7">
              <UBadge color="blue" variant="soft" class="mb-6 px-3 py-1">Professional Lawyers Association</UBadge>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-bold text-slate-900 tracking-tight text-balance leading-tight mb-6">
                Expert Legal Advocacy & Strategic Consultancy in Lahore
              </h1>
              <p class="text-lg text-slate-600 mb-10 text-pretty max-w-2xl leading-relaxed">
                Ali Haider Chundu Law Association provides comprehensive legal services tailored to complex pharmacy cases, registration matters, and healthcare commission consultancy. Trusted for meticulous expert opinions and court representation.
              </p>
              
              <div class="flex flex-col sm:flex-row gap-4">
                <UButton size="xl" :to="`tel:${b.phone}`" class="px-8 bg-(--brand) hover:bg-(--brand-dark) text-white font-semibold shadow-lg">
                  Speak with an Expert
                </UButton>
                <UButton size="xl" variant="outline" href="#contact" class="px-8 border-slate-200 text-slate-700 hover:bg-slate-50">
                  Request Information
                </UButton>
              </div>

              <div class="mt-12 flex items-center gap-6" v-if="b.rating">
                <div class="flex items-center">
                  <div class="flex text-amber-500 mr-2">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
                  </div>
                  <span class="font-bold text-slate-900">{{ b.rating }} Rating</span>
                </div>
                <div class="h-4 w-px bg-slate-200"></div>
                <div class="text-slate-500">{{ b.reviewCount }} Verified Reviews</div>
              </div>
            </div>
            
            <div class="lg:col-span-5 relative">
              <div class="relative z-10 rounded-2xl overflow-hidden shadow-2xl aspect-square lg:aspect-[4/5]">
                <img 
                  :src="b.thumbnail || stockHero" 
                  alt="Legal consultancy in Lahore" 
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  referrerpolicy="no-referrer"
                >
              </div>
              <!-- Decorative elements -->
              <div class="absolute -top-6 -right-6 size-48 bg-blue-50 rounded-full blur-3xl -z-10"></div>
              <div class="absolute -bottom-10 -left-10 size-64 bg-slate-100 rounded-full blur-3xl -z-10"></div>
            </div>
          </div>
        </div>
      </section>

      <!-- Stats / Highlights -->
      <section class="bg-slate-50 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand-ink) mb-1">24/7</div>
              <div class="text-sm text-slate-500 uppercase tracking-wider font-semibold">Availability</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand-ink) mb-1">5.0</div>
              <div class="text-sm text-slate-500 uppercase tracking-wider font-semibold">Client Rating</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand-ink) mb-1">PHC</div>
              <div class="text-sm text-slate-500 uppercase tracking-wider font-semibold">Expertise</div>
            </div>
            <div class="text-center">
              <div class="text-3xl font-bold text-(--brand-ink) mb-1">Lahore</div>
              <div class="text-sm text-slate-500 uppercase tracking-wider font-semibold">Local Roots</div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <img :src="stockConsult" alt="Expert legal advice" class="rounded-2xl shadow-xl w-full h-auto object-cover aspect-[3/2]" loading="lazy">
            </div>
            <div class="order-1 lg:order-2">
              <h2 class="text-3xl font-bold mb-6 text-slate-900 tracking-tight">Dedicated Legal Support for Complex Matters</h2>
              <div class="space-y-4 text-slate-600 leading-relaxed text-pretty">
                <p>
                  Ali Haider Chundu Law Association stands as a beacon of legal expertise in the heart of Lahore. We provide professional and expert opinions on intricate court matters, ensuring our clients receive the most strategic representation possible.
                </p>
                <p>
                  Our association is particularly recognized for its specialized work in medical and pharmacy-related legal cases. From regulatory registration matters to comprehensive Punjab Healthcare Commission (PHC) consultancy, we bridge the gap between complex legislation and practical compliance.
                </p>
                <p>
                  We believe in a courteous and professional approach, prioritizing client communication and transparent advice at every stage of the legal process.
                </p>
              </div>
              <div class="mt-10 grid sm:grid-cols-2 gap-6">
                <div class="flex items-start gap-3">
                  <div class="mt-1 size-6 rounded-full bg-blue-100 flex items-center justify-center text-blue-600 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">Medical Case Specialists</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 size-6 rounded-full bg-blue-100 flex items-center justify-center text-blue-600 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">Expert PHC Consultants</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 size-6 rounded-full bg-blue-100 flex items-center justify-center text-blue-600 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">Registration Guidance</span>
                </div>
                <div class="flex items-start gap-3">
                  <div class="mt-1 size-6 rounded-full bg-blue-100 flex items-center justify-center text-blue-600 shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">Professional Court Representation</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Expertise / Services Section -->
      <section id="expertise" class="py-20 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl font-bold mb-4 text-slate-900 tracking-tight">Specialized Legal Domains</h2>
            <p class="text-slate-600">Focused expertise in regulatory and medical law allows us to provide unmatched consultancy services for specialized sectors.</p>
          </div>

          <div class="grid md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-blue-100 rounded-xl flex items-center justify-center text-blue-600 mb-6">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-3">Medical & Pharmacy Law</h3>
              <p class="text-slate-600 text-sm leading-relaxed">Expert advocacy for complex cases within the medical and pharmaceutical sectors, including litigation and liability matters.</p>
            </div>
            
            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-blue-100 rounded-xl flex items-center justify-center text-blue-600 mb-6">
                <UIcon name="i-lucide-clipboard-check" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-3">PHC Consultancy</h3>
              <p class="text-slate-600 text-sm leading-relaxed">Comprehensive advisory services for Punjab Healthcare Commission compliance, quality standards, and regulatory audits.</p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md transition-shadow">
              <div class="size-12 bg-blue-100 rounded-xl flex items-center justify-center text-blue-600 mb-6">
                <UIcon name="i-lucide-file-text" class="size-6" />
              </div>
              <h3 class="text-xl font-bold mb-3">Registration Services</h3>
              <p class="text-slate-600 text-sm leading-relaxed">Specialized guidance through the registration process for pharmacies, medical practices, and healthcare establishments.</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="bg-(--brand) rounded-3xl p-8 md:p-16 text-white overflow-hidden relative">
            <div class="grid lg:grid-cols-2 gap-12 items-center relative z-10">
              <div>
                <h2 class="text-3xl font-bold mb-6">Why Clients Trust Ali Haider Chundu Law Association</h2>
                <div class="space-y-8">
                  <div class="flex gap-4">
                    <div class="shrink-0 size-10 bg-white/10 rounded-lg flex items-center justify-center">
                      <UIcon name="i-lucide-shield-check" class="size-6" />
                    </div>
                    <div>
                      <h4 class="font-bold text-lg mb-1">Deep Sector Expertise</h4>
                      <p class="text-slate-300 text-sm">Reviewers consistently highlight our brilliant advice on difficult medical and pharmacy registration matters.</p>
                    </div>
                  </div>
                  <div class="flex gap-4">
                    <div class="shrink-0 size-10 bg-white/10 rounded-lg flex items-center justify-center">
                      <UIcon name="i-lucide-clock" class="size-6" />
                    </div>
                    <div>
                      <h4 class="font-bold text-lg mb-1">24/7 Professionalism</h4>
                      <p class="text-slate-300 text-sm">We are available around the clock to ensure urgent legal needs are met with courteous and prompt service.</p>
                    </div>
                  </div>
                  <div class="flex gap-4">
                    <div class="shrink-0 size-10 bg-white/10 rounded-lg flex items-center justify-center">
                      <UIcon name="i-lucide-award" class="size-6" />
                    </div>
                    <div>
                      <h4 class="font-bold text-lg mb-1">Exceptional Track Record</h4>
                      <p class="text-slate-300 text-sm">A perfect 5.0 client satisfaction rating reflecting our commitment to professional excellence and court results.</p>
                    </div>
                  </div>
                </div>
              </div>
              <div class="hidden lg:block relative">
                <img :src="stockLaw" alt="Legal professional" class="rounded-2xl shadow-2xl grayscale" loading="lazy">
              </div>
            </div>
            <!-- Background Decoration -->
            <div class="absolute top-0 right-0 w-1/2 h-full bg-white/5 skew-x-12 -translate-y-1/4"></div>
          </div>
        </div>
      </section>

      <!-- Reviews Section -->
      <section id="reviews" class="py-20 bg-slate-50 scroll-mt-20" v-if="b.reviews.length">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="flex flex-col md:flex-row justify-between items-end mb-12 gap-6">
            <div class="max-w-xl">
              <h2 class="text-3xl font-bold mb-4 text-slate-900 tracking-tight">Client Testimonials</h2>
              <p class="text-slate-600">Selected reviews from professionals who have experienced our expert legal consultancy.</p>
            </div>
            <div class="flex items-center gap-2 bg-white px-4 py-2 rounded-full shadow-sm border border-slate-100">
              <div class="flex text-amber-500">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
              </div>
              <span class="font-bold text-slate-900">5.0 average rating</span>
            </div>
          </div>

          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="review in b.reviews.slice(0, 6)" :key="review.review_id" class="bg-white p-6 rounded-2xl border border-slate-100 shadow-sm flex flex-col h-full">
              <div class="flex items-center gap-3 mb-4">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                <div>
                  <div class="font-bold text-slate-900">{{ review.Name }}</div>
                  <div class="text-xs text-slate-400">{{ review.When }}</div>
                </div>
              </div>
              <div class="flex text-amber-500 mb-3">
                <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-3 fill-current" />
              </div>
              <p class="text-slate-600 text-sm italic leading-relaxed line-clamp-6">
                "{{ review.text_original || review.Description }}"
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto bg-white rounded-3xl border border-slate-100 shadow-sm overflow-hidden">
            <div class="bg-slate-50 p-8 border-b border-slate-100 text-center">
              <h2 class="text-2xl font-bold text-slate-900 mb-2">Availability & Consultations</h2>
              <p class="text-slate-500 text-sm">We provide 24/7 legal support to address your urgent matters at any time.</p>
            </div>
            <div class="p-8">
              <div class="grid gap-4">
                <div 
                  v-for="(ranges, day) in b.hours" 
                  :key="day" 
                  class="flex justify-between items-center py-3 border-b border-slate-50 last:border-0"
                  :class="{ 'bg-blue-50 -mx-4 px-4 rounded-lg font-bold text-blue-700': todayName === day }"
                >
                  <div class="flex items-center gap-3">
                    <span>{{ day }}</span>
                    <UBadge v-if="todayName === day" size="xs" color="blue">Today</UBadge>
                  </div>
                  <div class="text-slate-600">
                    <span v-for="range in ranges" :key="range">{{ range }}</span>
                  </div>
                </div>
              </div>
              <div class="mt-8 text-center">
                <p class="text-sm text-slate-500 italic">Consultations are available by appointment outside standard office hours for urgent court matters.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 bg-slate-50 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid lg:grid-cols-12 gap-12 items-start">
            <div class="lg:col-span-5">
              <h2 class="text-3xl font-bold mb-6 text-slate-900 tracking-tight">Our Office in Lahore</h2>
              <div class="space-y-6">
                <div class="flex gap-4">
                  <div class="shrink-0 size-10 bg-white rounded-xl shadow-sm border border-slate-100 flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-bold mb-1">Address</h4>
                    <p class="text-slate-600 text-sm leading-relaxed">{{ b.address }}</p>
                  </div>
                </div>
                
                <div class="flex gap-4" v-if="b.phone">
                  <div class="shrink-0 size-10 bg-white rounded-xl shadow-sm border border-slate-100 flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h4 class="font-bold mb-1">Direct Line</h4>
                    <p class="text-slate-600 text-sm">{{ b.phone }}</p>
                  </div>
                </div>

                <div class="pt-6">
                  <UButton block size="xl" color="blue" icon="i-lucide-navigation" :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" target="_blank">
                    Get Directions
                  </UButton>
                </div>
              </div>
            </div>
            
            <div class="lg:col-span-7 h-[450px] rounded-3xl overflow-hidden shadow-sm border border-slate-200">
              <iframe
                v-if="b.lat && b.lng"
                width="100%"
                height="100%"
                frameborder="0"
                style="border:0"
                :src="`https://www.google.com/maps/embed/v1/view?key=NO_API_KEY_NEEDED_FOR_V1_VIEW&center=${b.lat},${b.lng}&zoom=16`"
                allowfullscreen
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
              <div v-else class="w-full h-full bg-slate-200 flex items-center justify-center text-slate-400">
                Map view unavailable
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact Form Section -->
      <section id="contact" class="py-20 lg:py-32 scroll-mt-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-5xl mx-auto">
            <div class="grid md:grid-cols-2 gap-16">
              <div>
                <h2 class="text-3xl font-bold mb-6 text-slate-900 tracking-tight">Request a Consultation</h2>
                <p class="text-slate-600 mb-8 leading-relaxed">
                  Have a complex legal question or need representation in a medical or pharmacy-related case? Fill out the form and our legal team will prepare to assist you.
                </p>
                
                <div class="bg-blue-50 p-6 rounded-2xl border border-blue-100" v-if="formStatus === 'success'">
                  <div class="flex items-center gap-3 text-blue-800 mb-2">
                    <UIcon name="i-lucide-check-circle" class="size-6" />
                    <span class="font-bold">Form Ready</span>
                  </div>
                  <p class="text-blue-700 text-sm">
                    Your email app should have opened with your message. Please send it to complete your enquiry. If it didn't open, contact us at <strong>{{ b.email }}</strong>.
                  </p>
                </div>

                <div class="space-y-4 mt-8" v-else>
                  <div class="flex items-center gap-3 text-slate-500">
                    <UIcon name="i-lucide-mail" class="size-5" />
                    <span class="text-sm">Response within 24 hours</span>
                  </div>
                  <div class="flex items-center gap-3 text-slate-500">
                    <UIcon name="i-lucide-lock" class="size-5" />
                    <span class="text-sm">Confidential legal consultation</span>
                  </div>
                </div>
              </div>

              <form @submit.prevent="handleSubmit" class="space-y-5">
                <!-- Honeypot -->
                <input type="text" v-model="formData.website" class="hidden" aria-hidden="true" tabindex="-1">

                <div>
                  <label for="name" class="block text-sm font-semibold text-slate-700 mb-1">Full Name *</label>
                  <input 
                    type="text" id="name" required v-model="formData.name" maxlength="100"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-blue-500 focus:ring-4 focus:ring-blue-100 transition-all outline-none"
                    placeholder="John Doe"
                    autocomplete="name"
                  >
                </div>

                <div>
                  <label for="email" class="block text-sm font-semibold text-slate-700 mb-1">Email Address *</label>
                  <input 
                    type="email" id="email" required v-model="formData.email" maxlength="254"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-blue-500 focus:ring-4 focus:ring-blue-100 transition-all outline-none"
                    placeholder="john@example.com"
                    autocomplete="email"
                  >
                </div>

                <div>
                  <label for="phone" class="block text-sm font-semibold text-slate-700 mb-1">Phone Number (Optional)</label>
                  <input 
                    type="tel" id="phone" v-model="formData.phone" maxlength="30"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-blue-500 focus:ring-4 focus:ring-blue-100 transition-all outline-none"
                    placeholder="+92 XXX XXXXXXX"
                    autocomplete="tel"
                  >
                </div>

                <div>
                  <label for="message" class="block text-sm font-semibold text-slate-700 mb-1">Case Details *</label>
                  <textarea 
                    id="message" required v-model="formData.message" rows="4" maxlength="2000"
                    class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:border-blue-500 focus:ring-4 focus:ring-blue-100 transition-all outline-none resize-none"
                    placeholder="Briefly describe your legal needs..."
                  ></textarea>
                </div>

                <div class="pt-2">
                  <button 
                    type="submit" 
                    :disabled="formStatus === 'sending'"
                    class="w-full bg-(--brand) hover:bg-(--brand-dark) text-white font-bold py-4 rounded-xl shadow-lg transition-all active:scale-[0.98] disabled:opacity-50"
                  >
                    {{ formStatus === 'sending' ? 'Opening Email App...' : 'Launch Legal Inquiry' }}
                  </button>
                  <p class="mt-4 text-[10px] text-slate-400 text-center uppercase tracking-widest">
                    This form prepares an email in your default client.
                  </p>
                </div>
              </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-white pt-20 pb-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-4 gap-12 mb-16">
          <div class="col-span-1 md:col-span-2">
            <div class="flex items-center gap-2 mb-6">
              <div class="size-8 bg-blue-600 rounded flex items-center justify-center text-white font-bold">A</div>
              <span class="font-bold text-xl">{{ b.title }}</span>
            </div>
            <p class="text-slate-400 text-sm max-w-sm leading-relaxed mb-8">
              A premier legal association in Lahore specializing in regulatory consultancy, medical law, and professional court representation. Providing expert advice since inception.
            </p>
            <div class="flex gap-4">
              <UButton v-if="b.website" :to="b.website" icon="i-lucide-globe" color="white" variant="ghost" target="_blank" aria-label="Website" />
              <UButton v-if="b.phone" :to="`tel:${b.phone}`" icon="i-lucide-phone" color="white" variant="ghost" aria-label="Phone" />
            </div>
          </div>
          
          <div>
            <h4 class="font-bold mb-6 uppercase text-xs tracking-widest text-slate-500">Navigation</h4>
            <ul class="space-y-4">
              <li v-for="link in navLinks" :key="link.href">
                <a :href="link.href" class="text-slate-300 hover:text-white transition-colors text-sm">{{ link.name }}</a>
              </li>
            </ul>
          </div>

          <div>
            <h4 class="font-bold mb-6 uppercase text-xs tracking-widest text-slate-500">Contact Details</h4>
            <p class="text-slate-300 text-sm leading-relaxed mb-4">
              {{ b.address }}
            </p>
            <p class="text-slate-300 text-sm font-bold">{{ b.phone }}</p>
            <p class="text-slate-300 text-sm">24/7 Service Available</p>
          </div>
        </div>
        
        <div class="pt-8 border-t border-slate-800 flex flex-col md:flex-row justify-between items-center gap-4">
          <p class="text-slate-500 text-xs tracking-tight">&copy; {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved.</p>
          <div class="flex gap-6">
            <span class="text-slate-500 text-xs">Professional Legal Services</span>
            <span class="text-slate-500 text-xs">Lahore, Pakistan</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 bg-white/95 backdrop-blur-md border-t border-slate-100 px-4 py-3 flex gap-3 z-50 pb-[env(safe-area-inset-bottom,12px)] shadow-[0_-10px_20px_rgba(0,0,0,0.05)]">
      <UButton block size="xl" color="blue" icon="i-lucide-phone" class="flex-1" :to="`tel:${b.phone}`">
        Call Now
      </UButton>
      <UButton block size="xl" variant="outline" icon="i-lucide-map-pin" class="flex-1 border-slate-200" :href="`https://www.google.com/maps/dir/?api=1&destination=${encodeURIComponent(b.address)}`" target="_blank">
        Directions
      </UButton>
    </div>
  </div>
</template>

<style>
/* Nuxt UI Overrides */
:root {
  --ui-primary: rgb(30, 41, 59); /* slate-800 */
}

/* Custom transitions for smoother UI */
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}

@media (prefers-reduced-motion: reduce) {
  .scroll-smooth {
    scroll-behavior: auto;
  }
}
</style>
</template>
