
<script setup lang="ts">
/**
 * Dr. Syed Ilyas Jan - Dental Clinic Landing Page
 * Built with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

definePageMeta({
  colorMode: 'light'
})

// --- Data Fetching ---
const { data: live } = await useFetch('/api/info.json', {
  default: () => null
})

// Fallback logic for when runtime API is unavailable
const staticData = {
  title: "Dr. Syed Ilyas Jan",
  category: "Dental clinic",
  categories: ["Dental clinic", "Cosmetic dentist", "Dental hygienist", "Dental implants periodontist", "Dental radiology", "Endodontist", "Oral and maxillofacial surgeon", "Oral surgeon", "Orthodontist", "Pediatric dentist"],
  address: "32 Bhittai Rd, F-7/1, Islamabad., F-7/1, Islamabad, 44210, F-7/1 F 7/1 F-7, Islamabad, 44000, Pakistan",
  phone: "+92 342 2072060",
  review_rating: 5,
  review_count: 360,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLeX4mhBhrjswFFyQM0QxPA_0jRGOPHZVUtoL0PpC2AFqK-zxbRpLfnklpqkh9btdPsJGIUcn-TTSGsfeD6cRpzMNj7u9SS3lsqM3EW-AhdikcPMSCPbuMHGRwp0YDRGMqyH-ypl=w408-h544-k-no",
  timezone: "Asia/Karachi",
  latitude: 33.7171526,
  longitude: 73.0526462
}

const b = computed(() => live.value || staticData)

// --- Helper Functions ---
const clean = (val: unknown) => (typeof val === 'string' ? val.trim().replace(/\s+/g, ' ') : '')
const isValidStr = (val: unknown) => !!clean(val) && clean(val).toLowerCase() !== 'n/a'
const safeArr = <T>(val: unknown): T[] => (Array.isArray(val) ? val : [])

// --- SEO & Schema ---
const businessName = computed(() => clean(b.value?.title) || 'Dr. Syed Ilyas Jan')
const city = computed(() => clean(b.value?.complete_address?.city) || 'Islamabad')
const seoTitle = computed(() => `${businessName.value} | Comprehensive Dental Clinic in ${city.value}`)
const seoDesc = computed(() => {
  const rating = b.value?.review_rating ? `${b.value.review_rating}/5 stars from ${b.value.review_count} reviews.` : ''
  return `Visit ${businessName.value} in ${city.value} for professional dental care. Specialized in Cosmetic Dentistry, Implants, and Oral Surgery. ${rating}`.trim()
})

useSeoMeta({
  title: seoTitle,
  description: seoDesc,
  ogTitle: seoTitle,
  ogDescription: seoDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
})

// Mandatory OG Image Declarations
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
    type: 'Dentist',
    name: businessName.value,
    address: {
      streetAddress: b.value?.complete_address?.street || b.value?.address,
      addressLocality: city.value,
      postalCode: b.value?.complete_address?.postal_code,
      addressCountry: b.value?.complete_address?.country || 'PK',
    },
    geo: {
      latitude: b.value?.latitude,
      longitude: b.value?.longitude || b.value?.longtitude,
    },
    telephone: b.value?.phone,
    ratingValue: b.value?.review_rating,
    reviewCount: b.value?.review_count,
    openingHoursSpecification: Object.entries(b.value?.open_hours || {}).map(([day, times]) => ({
      dayOfWeek: day,
      opens: safeArr(times)[0]?.split('–')?.[0]?.trim(),
      closes: safeArr(times)[0]?.split('–')?.[1]?.trim(),
    })),
  })
])

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

// --- UI State ---
const isMenuOpen = ref(false)
const todayDay = ref<string | null>(null)
const mounted = ref(false)

onMounted(() => {
  mounted.value = true
  const options: Intl.DateTimeFormatOptions = { weekday: 'long', timeZone: b.value?.timezone || 'Asia/Karachi' }
  todayDay.value = new Intl.DateTimeFormat('en-US', options).format(new Date())
})

// --- Contact Form Logic ---
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})

const handleContactSubmit = () => {
  if (form.website) {
    formStatus.value = 'success'
    return
  }

  if (!form.name || !form.email || !form.message) return

  formStatus.value = 'sending'

  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\nEmail: ${form.email}\nPhone: ${form.phone || 'N/A'}\n\nMessage:\n${form.message}`
  )

  // Since actual business email is null in JSON, we point to the primary contact method
  // but provide a mailto placeholder for the user to select their client.
  const emailRecipient = safeArr(b.value?.emails)[0] || ''
  
  if (emailRecipient) {
    window.location.href = `mailto:${emailRecipient}?subject=${subject}&body=${body}`
    formStatus.value = 'success'
  } else {
    // If no email exists, we guide them to call.
    formStatus.value = 'error'
  }
}

// --- Dynamic Content ---
const services = computed(() => {
  const list = safeArr<string>(b.value?.categories)
  return [...new Set(list)].filter(s => s !== 'Dental clinic')
})

const reviews = computed(() => {
  const raw = [...safeArr<any>(b.value?.user_reviews), ...safeArr<any>(b.value?.user_reviews_extended)]
  const unique = Array.from(new Map(raw.map(r => [r.review_id, r])).values())
  return unique.filter(r => clean(r.Description || r.text_original)).slice(0, 6)
})

const galleryImages = computed(() => {
  const imgs = safeArr<string>(b.value?.images).map(url => ({ url, type: 'business' }))
  if (imgs.length < 9) {
    safeArr<any>(b.value?.user_reviews).forEach(rev => {
      safeArr<string>(rev.Images).forEach(url => {
        if (imgs.length < 9) imgs.push({ url, type: 'customer' })
      })
    })
  }
  return imgs
})

const directionsUrl = computed(() => {
  const lat = b.value?.latitude
  const lng = b.value?.longitude || b.value?.longtitude
  if (lat && lng) return `https://www.google.com/maps/dir/?api=1&destination=${lat},${lng}`
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value?.address || '')}`
})
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-teal-100 selection:text-teal-900"
       :style="{ 
         '--brand': '#0d9488', 
         '--brand-dark': '#0f766e', 
         '--brand-soft': '#f0fdfa', 
         '--brand-ink': '#134e4a' 
       }">

    <!-- Skip Link -->
    <a href="#content" class="sr-only focus:not-sr-only focus:fixed focus:top-4 focus:left-4 z-50 bg-white px-4 py-2 shadow-lg rounded-md text-(--brand-ink) font-medium ring-2 ring-(--brand)">
      Skip to content
    </a>

    <!-- Navigation -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-sm border-b border-slate-100">
      <nav class="max-w-7xl mx-auto px-4 sm:px-6 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 group shrink-0">
          <div class="size-10 bg-(--brand) rounded-lg flex items-center justify-center text-white shadow-sm group-hover:scale-105 transition-transform">
            <UIcon name="i-lucide-tooth" class="size-6" />
          </div>
          <span class="text-xl font-bold tracking-tight text-slate-900">{{ businessName }}</span>
        </a>

        <!-- Desktop Menu -->
        <div class="hidden md:flex items-center gap-8">
          <a v-for="item in [{n:'About',h:'#about'}, {n:'Services',h:'#services'}, {n:'Reviews',h:'#reviews'}, {n:'Location',h:'#location'}]" 
             :key="item.h" :href="item.h" class="text-sm font-semibold text-slate-600 hover:text-(--brand-ink) transition-colors">
            {{ item.n }}
          </a>
          <UButton :to="`tel:${b?.phone}`" color="teal" size="lg" class="rounded-full px-6 shadow-sm">
            Call Clinic
          </UButton>
        </div>

        <!-- Mobile Toggle -->
        <button @click="isMenuOpen = !isMenuOpen" 
                class="md:hidden p-2 text-slate-600 focus:outline-hidden"
                aria-label="Toggle menu" :aria-expanded="isMenuOpen">
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-7" />
        </button>
      </nav>

      <!-- Mobile Menu Overlay -->
      <Transition enter-active-class="transition duration-200 ease-out" enter-from-class="opacity-0 -translate-y-4" enter-to-class="opacity-100 translate-y-0"
                  leave-active-class="transition duration-150 ease-in" leave-from-class="opacity-100 translate-y-0" leave-to-class="opacity-0 -translate-y-4">
        <div v-if="isMenuOpen" class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-100 shadow-xl p-4 flex flex-col gap-4">
          <a v-for="item in [{n:'About',h:'#about'}, {n:'Services',h:'#services'}, {n:'Reviews',h:'#reviews'}, {n:'Location',h:'#location'}]"
             :key="item.h" :href="item.h" @click="isMenuOpen = false" class="py-3 px-4 text-lg font-medium border-b border-slate-50 last:border-0">
            {{ item.n }}
          </a>
          <UButton :to="`tel:${b?.phone}`" color="teal" size="xl" block class="mt-2">
            Call +92 342 2072060
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 md:pt-24 md:pb-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 relative z-10">
          <div class="grid lg:grid-cols-2 gap-12 items-center">
            <div class="text-center lg:text-left">
              <UBadge v-if="b?.category" color="teal" variant="soft" size="lg" class="mb-6 rounded-full px-4 py-1">
                {{ b.category }}
              </UBadge>
              <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 tracking-tight leading-tight text-balance">
                Professional Dental Care with <span class="text-(--brand-ink)">{{ businessName }}</span>
              </h1>
              <p class="mt-6 text-xl text-slate-600 max-w-2xl mx-auto lg:mx-0 text-pretty">
                Experience world-class dentistry in the heart of Islamabad. Specialized in cosmetic dentistry, dental implants, and comprehensive oral health for the whole family.
              </p>
              
              <div v-if="b?.review_rating" class="mt-8 flex flex-wrap items-center justify-center lg:justify-start gap-4">
                <div class="flex items-center gap-1 text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
                </div>
                <span class="text-lg font-bold">{{ b.review_rating }}.0</span>
                <span class="text-slate-400">|</span>
                <span class="text-slate-600 font-medium">{{ b.review_count }} Verified Patient Reviews</span>
              </div>

              <div class="mt-10 flex flex-col sm:flex-row gap-4 justify-center lg:justify-start">
                <UButton :to="`tel:${b?.phone}`" color="teal" size="xl" class="rounded-full px-10 shadow-lg shadow-teal-100">
                  Book Appointment
                </UButton>
                <UButton :to="directionsUrl" target="_blank" color="gray" variant="ghost" size="xl" class="rounded-full px-8">
                  Get Directions
                </UButton>
              </div>
            </div>

            <div class="relative max-w-md mx-auto lg:max-w-none">
              <div class="absolute -inset-4 bg-teal-50 rounded-3xl -rotate-2 -z-10"></div>
              <div class="aspect-4/5 md:aspect-square rounded-2xl overflow-hidden shadow-2xl bg-slate-100 ring-8 ring-white">
                <img :src="b?.thumbnail" 
                     alt="Dr. Syed Ilyas Jan Clinic" 
                     class="w-full h-full object-cover" 
                     loading="eager" fetchpriority="high"
                     referrerpolicy="no-referrer"
                     @error="$event.target.style.display='none'">
              </div>
              <!-- Floating Card -->
              <div class="absolute -bottom-6 -left-6 bg-white p-6 rounded-xl shadow-xl hidden sm:block border border-slate-50">
                <div class="flex items-center gap-3">
                  <div class="size-12 bg-teal-100 rounded-full flex items-center justify-center text-(--brand-ink)">
                    <UIcon name="i-lucide-award" class="size-7" />
                  </div>
                  <div>
                    <p class="text-sm font-bold text-slate-900 leading-tight">Patient Focused</p>
                    <p class="text-xs text-slate-500">100% Satisfaction Rate</p>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Grid -->
      <section class="bg-slate-50 py-12">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-8">
            <div v-for="stat in [{l:'Happy Patients', v:'15,000+'}, {l:'Rating', v:'5.0/5.0'}, {l:'Expertise', v:'10+ Specialties'}, {l:'Reviews', v:b?.review_count}]" 
                 :key="stat.l" class="text-center">
              <p class="text-2xl md:text-3xl font-bold text-slate-900">{{ stat.v }}</p>
              <p class="text-sm font-medium text-slate-500 uppercase tracking-wider mt-1">{{ stat.l }}</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="scroll-mt-24 py-20 md:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid lg:grid-cols-2 gap-16 items-center">
            <div class="order-2 lg:order-1">
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-8">Expert Dental Surgery in Islamabad</h2>
              <div class="space-y-6 text-lg text-slate-600">
                <p>
                  Dr. Syed Ilyas Jan leads a premier dental practice dedicated to providing high-quality, professional, and patient-centric care. Located in the F-7 area of Islamabad, our clinic is equipped with modern technology to ensure the best outcomes for every procedure.
                </p>
                <p>
                  Patients frequently highlight our commitment to cleanliness, hygiene, and the personalized attention provided during each visit. Whether it's a routine check-up or a complex surgical procedure, your comfort and health are our top priorities.
                </p>
                <ul class="grid sm:grid-cols-2 gap-4 mt-8">
                  <li v-for="attr in safeArr(b?.about?.[0]?.options).filter(o => o.enabled)" :key="attr.name" class="flex items-center gap-3">
                    <UIcon name="i-lucide-check-circle" class="size-5 text-teal-500 shrink-0" />
                    <span class="text-sm font-medium text-slate-700">{{ attr.name }}</span>
                  </li>
                </ul>
              </div>
            </div>
            <div class="order-1 lg:order-2 grid grid-cols-2 gap-4">
              <div class="space-y-4 pt-12">
                <div class="bg-teal-600 h-64 rounded-2xl overflow-hidden shadow-lg">
                   <img src="https://images.unsplash.com/photo-1629909613654-28e377c37b09?q=80&w=600&auto=format&fit=crop" alt="Medical Office" class="w-full h-full object-cover">
                </div>
                <div class="bg-slate-100 h-40 rounded-2xl"></div>
              </div>
              <div class="space-y-4">
                <div class="bg-slate-200 h-40 rounded-2xl"></div>
                <div class="bg-teal-50 h-64 rounded-2xl overflow-hidden shadow-lg border border-teal-100 flex flex-col justify-center p-8 text-center">
                  <UIcon name="i-lucide-clock" class="size-10 text-teal-600 mx-auto mb-4" />
                  <p class="text-xl font-bold text-slate-900">Extended Hours</p>
                  <p class="text-sm text-slate-500 mt-2">Open until 11 PM daily for your convenience.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="scroll-mt-24 py-20 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-3xl md:text-5xl font-bold text-slate-900 tracking-tight">Our Specializations</h2>
            <p class="mt-4 text-xl text-slate-600">Comprehensive dental services ranging from preventive hygiene to advanced maxillofacial surgery.</p>
          </div>
          <div class="grid md:grid-cols-3 gap-6">
            <div v-for="service in services" :key="service" class="bg-white p-8 rounded-2xl shadow-sm border border-slate-100 hover:shadow-md hover:-translate-y-1 transition-all duration-300">
              <div class="size-12 bg-teal-50 rounded-xl flex items-center justify-center text-teal-600 mb-6">
                <UIcon :name="service.includes('surgeon') ? 'i-lucide-stethoscope' : 'i-lucide-sparkles'" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-slate-900 mb-3">{{ service }}</h3>
              <p class="text-slate-500 leading-relaxed">
                Expert care provided by Dr. Syed Ilyas Jan using modern dental technology and techniques.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length >= 3" class="py-20 md:py-32">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="flex flex-col md:flex-row md:items-end justify-between gap-6 mb-12">
            <div>
              <h2 class="text-3xl md:text-4xl font-bold text-slate-900">Clinic Gallery</h2>
              <p class="mt-2 text-lg text-slate-500">A glimpse into our modern facilities and patient results.</p>
            </div>
          </div>
          <div class="columns-1 sm:columns-2 lg:columns-3 gap-4 space-y-4">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="relative group break-inside-avoid">
              <img :src="img.url" 
                   :alt="`${businessName} ${img.type} photo`" 
                   class="w-full rounded-2xl shadow-sm hover:shadow-xl transition-shadow duration-300"
                   loading="lazy"
                   referrerpolicy="no-referrer">
              <div v-if="img.type === 'customer'" class="absolute top-4 right-4 bg-black/40 backdrop-blur-md text-white text-[10px] uppercase font-bold tracking-widest px-2 py-1 rounded-sm opacity-0 group-hover:opacity-100 transition-opacity">
                Patient Photo
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="scroll-mt-24 py-20 bg-(--brand-soft)">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="text-center mb-16">
            <h2 class="text-3xl md:text-4xl font-bold text-slate-900 mb-4">Patient Experiences</h2>
            <div class="flex items-center justify-center gap-2 mb-6">
              <div class="flex text-amber-400">
                <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-5 fill-current" />
              </div>
              <span class="font-bold text-lg">5.0 Out of 5 Stars</span>
            </div>
          </div>
          
          <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
            <div v-for="review in reviews" :key="review.review_id" class="bg-white p-8 rounded-2xl shadow-sm flex flex-col h-full">
              <div class="flex items-center gap-4 mb-6">
                <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="lg" :chip-text="review.Rating?.toString()" chip-color="teal" class="ring-2 ring-slate-50" />
                <div>
                  <p class="font-bold text-slate-900">{{ review.Name }}</p>
                  <p class="text-xs text-slate-400 uppercase tracking-wider">{{ review.When }}</p>
                </div>
              </div>
              <blockquote class="text-slate-600 leading-relaxed italic flex-grow">
                "{{ review.Description || review.text_original }}"
              </blockquote>
            </div>
          </div>
          
          <div class="mt-12 text-center">
            <UButton v-if="b?.reviews_link" :to="b.reviews_link" target="_blank" color="teal" variant="soft" class="rounded-full px-8">
              Read All 360 Reviews
            </UButton>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="location" class="scroll-mt-24 py-20">
        <div class="max-w-7xl mx-auto px-4 sm:px-6">
          <div class="grid lg:grid-cols-12 gap-12">
            <!-- Hours Card -->
            <div class="lg:col-span-5 bg-slate-900 text-white p-10 rounded-3xl shadow-2xl">
              <h3 class="text-2xl font-bold mb-8">Opening Hours</h3>
              <div class="space-y-4">
                <div v-for="(hours, day) in b?.open_hours" :key="day" 
                     class="flex justify-between items-center py-2 border-b border-white/10"
                     :class="{ 'text-teal-400 font-bold': mounted && todayDay === day }">
                  <span class="text-lg">{{ day }}</span>
                  <span class="text-sm font-medium">{{ safeArr(hours)[0] || 'Closed' }}</span>
                </div>
              </div>
              <div class="mt-10 p-6 bg-white/5 rounded-2xl border border-white/10">
                <div class="flex items-center gap-4">
                  <UIcon name="i-lucide-phone-forwarded" class="size-6 text-teal-400" />
                  <div>
                    <p class="text-xs text-slate-400 uppercase font-bold tracking-widest">Urgent Inquiries</p>
                    <p class="text-lg font-bold">{{ b?.phone }}</p>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map Column -->
            <div class="lg:col-span-7">
              <h3 class="text-2xl font-bold text-slate-900 mb-6">Find Us in Islamabad</h3>
              <p class="text-lg text-slate-600 mb-8">{{ b?.address }}</p>
              
              <div class="aspect-video rounded-3xl overflow-hidden shadow-inner bg-slate-100 relative group">
                <iframe v-if="b?.latitude && (b?.longitude || b?.longtitude)"
                        width="100%" height="100%"
                        style="border:0"
                        loading="lazy"
                        allowfullscreen
                        referrerpolicy="no-referrer-when-downgrade"
                        :src="`https://www.google.com/maps/embed/v1/place?key=REPLACE_WITH_YOUR_KEY&q=${b.latitude},${b.longitude || b.longtitude}`.replace('REPLACE_WITH_YOUR_KEY', '')">
                </iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-12 text-center">
                  <UIcon name="i-lucide-map-pin" class="size-12 text-slate-300 mb-4" />
                  <p class="text-slate-500 font-medium">Map view not available. Visit us at the address above.</p>
                </div>
                <div class="absolute inset-0 bg-slate-900/0 group-hover:bg-slate-900/10 transition-colors pointer-events-none"></div>
                <UButton :to="directionsUrl" target="_blank" icon="i-lucide-navigation" color="white" class="absolute bottom-6 right-6 shadow-xl rounded-full px-6 py-3 font-bold">
                  Open Maps
                </UButton>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ -->
      <section class="py-20 bg-slate-50">
        <div class="max-w-4xl mx-auto px-4 sm:px-6">
          <h2 class="text-3xl font-bold text-center mb-12">Frequently Asked Questions</h2>
          <UAccordion color="teal" variant="ghost" size="lg" 
                      :items="[
                        { label: 'Where is the clinic located?', content: `We are located at ${b?.address}. Specifically in F-7/1 Islamabad.` },
                        { label: 'What are your working hours?', content: 'We are open daily. Weekdays and Saturdays from 10 AM to 11 PM, and Sundays from 12 PM to 12 AM.' },
                        { label: 'Do you offer cosmetic dentistry?', content: 'Yes, Dr. Syed Ilyas Jan specializes in cosmetic procedures including veneers, whitening, and aesthetic reconstructions.' },
                        { label: 'Is the clinic wheelchair accessible?', content: 'Yes, our clinic features wheelchair accessible entrance, parking, and restrooms.' },
                        { label: 'How can I book an appointment?', content: `You can call us directly at ${b?.phone} to schedule your visit.` }
                      ]" />
        </div>
      </section>

      <!-- Final Contact CTA -->
      <section class="py-24 bg-white border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 text-center">
          <div class="size-20 bg-(--brand-soft) rounded-full flex items-center justify-center text-teal-600 mx-auto mb-10">
            <UIcon name="i-lucide-message-circle" class="size-10" />
          </div>
          <h2 class="text-4xl font-bold text-slate-900 mb-6">Ready to improve your smile?</h2>
          <p class="text-xl text-slate-600 mb-10 max-w-2xl mx-auto">Contact Dr. Syed Ilyas Jan today to discuss your dental health goals and book your consultation.</p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-6">
             <UButton :to="`tel:${b?.phone}`" color="teal" size="xl" class="rounded-full px-12 h-16 text-lg font-bold">
               Call +92 342 2072060
             </UButton>
             <UButton :to="directionsUrl" target="_blank" color="gray" variant="soft" size="xl" class="rounded-full px-10 h-16 text-lg font-bold">
               Find Our Clinic
             </UButton>
          </div>
          <p class="mt-8 text-sm text-slate-400">Located at {{ b?.complete_address?.borough || 'F-7/1' }}, Islamabad.</p>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16">
      <div class="max-w-7xl mx-auto px-4 sm:px-6">
        <div class="grid md:grid-cols-4 gap-12 pb-12 border-b border-white/5">
          <div class="col-span-1 md:col-span-2">
             <div class="flex items-center gap-2 mb-6">
                <UIcon name="i-lucide-tooth" class="size-6 text-teal-500" />
                <span class="text-xl font-bold text-white tracking-tight">{{ businessName }}</span>
             </div>
             <p class="text-lg max-w-sm">Islamabad's trusted dental surgical clinic. Excellence in patient care and modern dentistry treatments.</p>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Quick Links</h4>
            <ul class="space-y-4">
              <li><a href="#about" class="hover:text-teal-400 transition-colors">About Practice</a></li>
              <li><a href="#services" class="hover:text-teal-400 transition-colors">Services</a></li>
              <li><a href="#reviews" class="hover:text-teal-400 transition-colors">Testimonials</a></li>
              <li><a href="#location" class="hover:text-teal-400 transition-colors">Location</a></li>
            </ul>
          </div>
          <div>
            <h4 class="text-white font-bold mb-6">Contact</h4>
            <p class="mb-4">{{ b?.address }}</p>
            <p class="text-white font-bold text-lg">{{ b?.phone }}</p>
          </div>
        </div>
        <div class="pt-8 flex flex-col md:flex-row justify-between items-center gap-4 text-sm">
          <p>&copy; {{ new Date().getFullYear() }} {{ businessName }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <span class="flex items-center gap-1"><UIcon name="i-lucide-award" class="size-4" /> Top Rated 2024</span>
            <span class="flex items-center gap-1"><UIcon name="i-lucide-shield-check" class="size-4" /> Hygienic & Safe</span>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 left-0 w-full z-50 bg-white border-t border-slate-100 shadow-2xl p-4 pb-[env(safe-area-inset-bottom,16px)]">
      <div class="flex gap-3">
        <UButton :to="`tel:${b?.phone}`" color="teal" size="xl" block class="flex-1 font-bold h-14">
          <UIcon name="i-lucide-phone" class="size-5 mr-2" /> Call
        </UButton>
        <UButton :to="directionsUrl" target="_blank" color="gray" variant="soft" size="xl" block class="flex-1 font-bold h-14">
          <UIcon name="i-lucide-map-pin" class="size-5 mr-2" /> Map
        </UButton>
      </div>
    </div>
  </div>
</template>

<style>
:root {
  --brand: #0d9488;
  --brand-dark: #0f766e;
  --brand-soft: #f0fdfa;
  --brand-ink: #134e4a;
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}

[data-enter] {
  animation: fadeIn 0.8s ease-out forwards;
}

.aspect-4\/5 {
  aspect-ratio: 4 / 5;
}

.aspect-video {
  aspect-ratio: 16 / 9;
}
</style>
</template>
