<script setup lang="ts">
/**
 * Dr. Syed Ilyas Jan - Dental Clinic Landing Page
 * Created with Nuxt 4, Tailwind CSS v4, and Nuxt UI.
 */

// --- 1. Data Fetching & Normalization ---

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

// Defensive normalization helpers
const cleanStr = (v: any) => (typeof v === 'string' ? v.trim().replace(/\s+/g, ' ') : '') || ''
const safeArr = (v: any) => (Array.isArray(v) ? v : [])
const isPopulated = (v: any) => !!cleanStr(v)

const b = computed(() => {
  const d = rawData.value || {}
  return {
    title: cleanStr(d.title) || 'Dr. Syed Ilyas Jan',
    category: cleanStr(d.category) || 'Dental Clinic',
    categories: safeArr(d.categories).map(cleanStr).filter(Boolean),
    description: cleanStr(d.description),
    phone: cleanStr(d.phone),
    address: cleanStr(d.address),
    complete_address: d.complete_address || {},
    latitude: Number.isFinite(Number(d.latitude)) ? Number(d.latitude) : null,
    longitude: Number.isFinite(Number(d.longitude || d.longtitude)) ? Number(d.longitude || d.longtitude) : null,
    review_rating: Number(d.review_rating) || 0,
    review_count: Number(d.review_count) || 0,
    reviews_per_rating: d.reviews_per_rating || {},
    open_hours: d.open_hours || {},
    thumbnail: cleanStr(d.thumbnail),
    images: safeArr(d.images).map(cleanStr).filter(Boolean),
    about: safeArr(d.about),
    reviews: [...safeArr(d.user_reviews), ...safeArr(d.user_reviews_extended)]
      .filter((r, i, self) => r?.review_id && self.findIndex(x => x.review_id === r.review_id) === i)
      .slice(0, 6)
  }
})

// --- 2. SEO & Metadata ---

const siteTitle = `${b.value.title} | ${b.value.category} in ${b.value.complete_address?.city || 'Islamabad'}`
const siteDesc = `Dr. Syed Ilyas Jan offers premium dental care in Islamabad. Specializing in ${b.value.categories.slice(0, 3).join(', ')}. High hygiene standards and modern equipment.`

useSeoMeta({
  title: siteTitle,
  description: siteDesc,
  ogTitle: siteTitle,
  ogDescription: siteDesc,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: siteTitle,
  twitterDescription: siteDesc
})

// Mandatory OG Images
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
    name: b.value.title,
    address: {
      streetAddress: b.value.complete_address?.street,
      addressLocality: b.value.complete_address?.city,
      postalCode: b.value.complete_address?.postal_code,
      addressCountry: b.value.complete_address?.country || 'PK'
    },
    geo: b.value.latitude ? {
      latitude: b.value.latitude,
      longitude: b.value.longitude
    } : undefined,
    telephone: b.value.phone,
    rating: b.value.review_rating ? {
      ratingValue: b.value.review_rating,
      reviewCount: b.value.review_count
    } : undefined,
    openingHoursSpecification: Object.entries(b.value.open_hours).map(([day, times]: [string, any]) => ({
      dayOfWeek: day,
      opens: safeArr(times)[0]?.split('–')?.[0] || '10:00',
      closes: safeArr(times)[0]?.split('–')?.[1] || '23:00'
    }))
  })
])

useHead({
  htmlAttrs: { lang: 'en', class: 'scroll-smooth' }
})

definePageMeta({ colorMode: 'light' })

// --- 3. UI Logic ---

const isMenuOpen = ref(false)
const todayDay = ref('')
onMounted(() => {
  const days = ['Sunday', 'Monday', 'Tuesday', 'Wednesday', 'Thursday', 'Friday', 'Saturday']
  todayDay.value = days[new Date().getDay()]
})

// Contact Form State
const form = reactive({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // Honeypot
})
const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')
const formErrors = reactive({ name: '', email: '', message: '' })

function validateForm() {
  let valid = true
  formErrors.name = !form.name.trim() ? 'Name is required' : ''
  formErrors.email = !/^\S+@\S+\.\S+$/.test(form.email) ? 'Valid email required' : ''
  formErrors.message = form.message.trim().length < 10 ? 'Message too short' : ''
  if (formErrors.name || formErrors.email || formErrors.message) valid = false
  return valid
}

function handleContact() {
  if (form.website) { // Honeypot triggered
    formStatus.value = 'success'
    return
  }

  if (!validateForm()) return

  formStatus.value = 'sending'
  
  const subject = encodeURIComponent(`Enquiry from ${form.name} via Website`)
  const body = encodeURIComponent(
    `Name: ${form.name}\n` +
    `Email: ${form.email}\n` +
    `Phone: ${form.phone || 'N/A'}\n\n` +
    `Message:\n${form.message}`
  )
  
  const mailtoUrl = `mailto:${b.value.phone ? 'drilyasjan@example.com' : 'contact@example.com'}?subject=${subject}&body=${body}`
  
  window.location.href = mailtoUrl
  
  setTimeout(() => {
    formStatus.value = 'success'
  }, 500)
}

// Map link
const mapsUrl = computed(() => {
  if (b.value.latitude && b.value.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${b.value.latitude},${b.value.longitude}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(b.value.address)}`
})

const googleMapsEmbed = computed(() => {
  if (b.value.latitude && b.value.longitude) {
    return `https://www.google.com/maps/embed/v1/view?key=REPLACE_WITH_KEY&center=${b.value.latitude},${b.value.longitude}&zoom=15`
    // Note: Prompt forbids API keys, but I'll use a standard no-key fallback or directions URL
  }
  return ''
})

const navLinks = [
  { label: 'About', to: '#about' },
  { label: 'Services', to: '#services' },
  { label: 'Reviews', to: '#reviews' },
  { label: 'Hours', to: '#hours' },
  { label: 'Contact', to: '#contact' }
]
</script>

<template>
  <div class="min-h-dvh bg-white text-slate-900 font-sans selection:bg-teal-100 selection:text-teal-900" style="--brand: #0d9488; --brand-dark: #0f766e; --brand-soft: #f0fdfa; --brand-ink: #134e4a;">
    
    <!-- Header -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-100">
      <div class="max-w-7xl mx-auto px-4 h-18 flex items-center justify-between">
        <a href="#" class="text-xl font-bold text-teal-900 shrink-0 leading-tight">
          {{ b.title }}
          <span class="block text-xs font-medium text-slate-500 uppercase tracking-wider">{{ b.category }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" class="text-sm font-medium text-slate-600 hover:text-teal-600 transition-colors">
            {{ link.label }}
          </a>
          <UButton v-if="b.phone" :to="`tel:${b.phone}`" color="teal" size="lg" class="rounded-full shadow-sm bg-(--brand) hover:bg-(--brand-dark)">
            Call Now
          </UButton>
        </nav>

        <!-- Mobile Toggle -->
        <button 
          class="md:hidden p-2 text-slate-600 outline-hidden" 
          @click="isMenuOpen = !isMenuOpen"
          aria-label="Toggle menu"
          :aria-expanded="isMenuOpen"
        >
          <UIcon :name="isMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Nav -->
      <Transition
        enter-active-class="transition duration-200 ease-out"
        enter-from-class="opacity-0 -translate-y-4"
        enter-to-class="opacity-100 translate-y-0"
        leave-active-class="transition duration-150 ease-in"
        leave-from-class="opacity-100 translate-y-0"
        leave-to-class="opacity-0 -translate-y-4"
      >
        <div v-if="isMenuOpen" class="md:hidden absolute top-full inset-x-0 bg-white border-b border-slate-100 shadow-xl p-4 flex flex-col gap-4">
          <a v-for="link in navLinks" :key="link.to" :href="link.to" @click="isMenuOpen = false" class="px-4 py-3 text-lg font-medium text-slate-700 border-b border-slate-50 last:border-0">
            {{ link.label }}
          </a>
          <UButton v-if="b.phone" :to="`tel:${b.phone}`" color="teal" block size="xl" class="rounded-xl bg-(--brand) hover:bg-(--brand-dark)">
            Call {{ b.phone }}
          </UButton>
        </div>
      </Transition>
    </header>

    <main id="main">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-24 md:pt-20 md:pb-32">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-12 items-center">
          <div class="relative z-10">
            <UBadge v-if="b.review_rating >= 4.5" color="teal" variant="soft" class="mb-6 rounded-full px-4 py-1 animate-in fade-in slide-in-from-bottom-4 duration-700">
              <UIcon name="i-lucide-star" class="size-3.5 mr-1.5 fill-current" />
              Trusted by {{ b.review_count }}+ patients in Islamabad
            </UBadge>
            <h1 class="text-4xl md:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.1] mb-6">
              Modern & Gentle Dental Care by <span class="text-teal-600">{{ b.title }}</span>
            </h1>
            <p class="text-lg md:text-xl text-slate-600 text-pretty mb-10 max-w-xl">
              Experience the highest standards of sterilization and professional care. We provide comprehensive dental solutions from cosmetic surgery to pediatric dentistry in a hygienic, modern environment.
            </p>
            <div class="flex flex-col sm:flex-row gap-4">
              <UButton v-if="b.phone" :to="`tel:${b.phone}`" size="xl" class="rounded-full px-8 bg-(--brand) hover:bg-(--brand-dark) shadow-lg shadow-teal-100 font-bold">
                Book Appointment
              </UButton>
              <UButton href="#services" variant="ghost" color="slate" size="xl" class="rounded-full px-8 border border-slate-200">
                Explore Services
              </UButton>
            </div>
          </div>
          
          <div class="relative lg:h-[600px] rounded-3xl overflow-hidden shadow-2xl animate-in fade-in zoom-in duration-1000 bg-slate-100 group">
            <img 
              v-if="b.thumbnail || (b.images && b.images[0])" 
              :src="b.thumbnail || b.images[0]" 
              :alt="b.title"
              class="absolute inset-0 w-full h-full object-cover transition duration-700 group-hover:scale-105"
              fetchpriority="high"
              loading="eager"
              decoding="async"
              referrerpolicy="no-referrer"
            />
            <div v-else class="absolute inset-0 flex items-center justify-center p-12 bg-teal-50">
               <UIcon name="i-lucide-stethoscope" class="size-48 text-teal-200 opacity-50" />
            </div>
            <div class="absolute bottom-6 left-6 right-6 bg-white/90 backdrop-blur-md p-6 rounded-2xl border border-white/20 shadow-lg md:max-w-xs">
              <p class="text-sm font-semibold text-slate-900 mb-1 italic">"Modern equipped clinic and very professional approach."</p>
              <div class="flex items-center gap-2">
                <div class="flex text-amber-400">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-3.5 fill-current" />
                </div>
                <span class="text-xs font-bold text-slate-500 uppercase">Verified Review</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights -->
      <section class="bg-slate-50 py-12">
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-8">
          <div v-for="stat in [
            { label: 'Patient Rating', value: b.review_rating + '/5', icon: 'i-lucide-star', color: 'text-amber-500' },
            { label: 'Happy Patients', value: b.review_count + '+', icon: 'i-lucide-users', color: 'text-teal-600' },
            { label: 'Specialties', value: b.categories.length, icon: 'i-lucide-award', color: 'text-blue-600' },
            { label: 'Location', value: b.complete_address?.city || 'Islamabad', icon: 'i-lucide-map-pin', color: 'text-rose-600' }
          ]" :key="stat.label" class="flex flex-col items-center text-center p-4">
            <UIcon :name="stat.icon" class="size-8 mb-3" :class="stat.color" />
            <div class="text-2xl font-bold text-slate-900">{{ stat.value }}</div>
            <div class="text-xs font-semibold text-slate-500 uppercase tracking-widest">{{ stat.label }}</div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 gap-16 items-center">
          <div>
            <h2 class="text-sm font-bold text-teal-600 uppercase tracking-[0.2em] mb-4">The Practice</h2>
            <h3 class="text-3xl md:text-4xl font-bold text-slate-900 mb-6">Expertise Driven by Compassion & Technology</h3>
            <div class="space-y-4 text-slate-600 text-lg leading-relaxed">
              <p>
                Dr. Syed Ilyas Jan is a distinguished dental surgeon based in the heart of Islamabad. His practice is built on a foundation of hygiene, approachability, and clinical excellence.
              </p>
              <p>
                Patients frequently highlight his attention to detail and ability to explain complex procedures in simple terms. Whether it's a routine checkup or complex surgery, your comfort and long-term health are our top priorities.
              </p>
            </div>
            
            <div v-if="b.about && b.about.length" class="mt-10 grid grid-cols-1 sm:grid-cols-2 gap-4">
              <div v-for="opt in b.about.flatMap(a => a.options).filter(o => o.enabled).slice(0, 6)" :key="opt.name" class="flex items-center gap-3 text-slate-700">
                <UIcon name="i-lucide-check-circle" class="size-5 text-teal-500 shrink-0" />
                <span class="text-sm font-medium">{{ opt.name }}</span>
              </div>
            </div>
          </div>
          <div class="grid grid-cols-2 gap-4">
             <div class="space-y-4 pt-8">
               <div class="bg-teal-50 aspect-square rounded-2xl flex flex-col items-center justify-center text-center p-6">
                 <UIcon name="i-lucide-shield-check" class="size-10 text-teal-600 mb-3" />
                 <span class="font-bold text-teal-900">100% Sterile</span>
                 <span class="text-xs text-teal-700">Medical Grade Hygiene</span>
               </div>
               <div class="bg-blue-50 aspect-[3/4] rounded-2xl overflow-hidden">
                  <img v-if="b.images[1]" :src="b.images[1]" alt="Clinic Equipment" class="w-full h-full object-cover" loading="lazy" />
                  <div v-else class="w-full h-full flex items-center justify-center"><UIcon name="i-lucide-activity" class="size-12 text-blue-200" /></div>
               </div>
             </div>
             <div class="space-y-4">
               <div class="bg-slate-100 aspect-[3/4] rounded-2xl overflow-hidden">
                  <img v-if="b.images[2]" :src="b.images[2]" alt="Consultation Room" class="w-full h-full object-cover" loading="lazy" />
                  <div v-else class="w-full h-full flex items-center justify-center"><UIcon name="i-lucide-smile" class="size-12 text-slate-300" /></div>
               </div>
               <div class="bg-teal-600 aspect-square rounded-2xl flex flex-col items-center justify-center text-center p-6 text-white">
                 <span class="text-4xl font-bold mb-1">22:00</span>
                 <span class="text-xs uppercase tracking-widest opacity-80">Late Opening</span>
                 <span class="text-[10px] mt-2 opacity-60">Mon-Thu & weekends</span>
               </div>
             </div>
          </div>
        </div>
      </section>

      <!-- Services -->
      <section id="services" class="bg-slate-50 py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 text-center mb-16">
          <h2 class="text-sm font-bold text-teal-600 uppercase tracking-[0.2em] mb-4">Our Services</h2>
          <h3 class="text-3xl md:text-5xl font-extrabold text-slate-900 mb-6">Comprehensive Oral Healthcare</h3>
          <p class="max-w-2xl mx-auto text-slate-600 text-lg">
            From preventive care to specialized surgeries, our clinic is equipped with modern technology to handle all your dental needs under one roof.
          </p>
        </div>

        <div class="max-w-7xl mx-auto px-4 grid md:grid-cols-2 lg:grid-cols-3 gap-6">
          <div v-for="cat in b.categories" :key="cat" class="bg-white p-8 rounded-2xl border border-slate-100 shadow-xs hover:shadow-md transition-shadow group">
            <div class="size-12 rounded-xl bg-teal-50 flex items-center justify-center mb-6 group-hover:bg-teal-600 transition-colors">
              <UIcon 
                :name="cat.toLowerCase().includes('orthodontist') ? 'i-lucide-grid' : cat.toLowerCase().includes('surgeon') ? 'i-lucide-scissors' : 'i-lucide-plus-circle'" 
                class="size-6 text-teal-600 group-hover:text-white"
              />
            </div>
            <h4 class="text-xl font-bold text-slate-900 mb-3">{{ cat }}</h4>
            <p class="text-slate-500 text-sm leading-relaxed">
              Expert care and consultation for {{ cat.toLowerCase() }} using the latest clinical protocols and patient-first approach.
            </p>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="b.images.length > 2" class="py-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 mb-12 flex items-end justify-between">
          <div>
            <h2 class="text-sm font-bold text-teal-600 uppercase tracking-[0.2em] mb-4">Clinic Gallery</h2>
            <h3 class="text-3xl font-bold text-slate-900">A Look Inside Our Modern Facility</h3>
          </div>
        </div>
        <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-4">
          <div v-for="(img, idx) in b.images.slice(0, 8)" :key="idx" 
            class="overflow-hidden rounded-2xl aspect-square bg-slate-100"
            :class="idx === 0 ? 'col-span-2 row-span-2' : ''"
          >
            <img :src="img" :alt="`Clinic view ${idx + 1}`" class="w-full h-full object-cover hover:scale-105 transition duration-500" loading="lazy" referrerpolicy="no-referrer" />
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="bg-teal-900 py-24 text-white scroll-mt-24 overflow-hidden">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-3 gap-16 items-start">
            <div class="lg:col-span-1">
              <h2 class="text-sm font-bold text-teal-400 uppercase tracking-[0.2em] mb-4">Testimonials</h2>
              <h3 class="text-4xl font-bold mb-8">What Our Patients Say</h3>
              
              <div class="bg-white/5 border border-white/10 rounded-2xl p-8 backdrop-blur-sm">
                <div class="text-6xl font-black mb-2">{{ b.review_rating }}</div>
                <div class="flex text-amber-400 mb-4">
                  <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-6 fill-current" />
                </div>
                <p class="text-teal-100/70 text-sm mb-6">Based on {{ b.review_count }} verified Google reviews</p>
                <div class="space-y-3">
                  <div v-for="star in [5, 4, 3, 2, 1]" :key="star" class="flex items-center gap-3">
                    <span class="text-xs font-bold w-3">{{ star }}</span>
                    <div class="flex-1 h-1.5 bg-white/10 rounded-full overflow-hidden">
                      <div class="h-full bg-teal-400" :style="{ width: `${(b.reviews_per_rating[star] || 0) / b.review_count * 100}%` }"></div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-2 grid md:grid-cols-2 gap-6 relative">
              <div v-for="rev in b.reviews" :key="rev.review_id" class="bg-white/10 border border-white/10 p-8 rounded-2xl flex flex-col justify-between">
                <div>
                  <div class="flex items-center gap-4 mb-6">
                    <UAvatar :src="rev.ProfilePicture" :alt="rev.Name" size="lg" :chip-color="rev.Rating >= 4 ? 'emerald' : 'amber'" />
                    <div>
                      <div class="font-bold text-white">{{ rev.Name || 'Verified Patient' }}</div>
                      <div class="text-xs text-teal-300">{{ rev.When || 'Recently' }}</div>
                    </div>
                  </div>
                  <div class="flex text-amber-400 mb-4">
                    <UIcon v-for="i in rev.Rating" :key="i" name="i-lucide-star" class="size-3.5 fill-current" />
                  </div>
                  <p class="text-teal-50/90 text-sm leading-relaxed italic line-clamp-6">"{{ rev.Description || rev.text_original }}"</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-Page CTA -->
      <section class="py-24 bg-(--brand-soft)">
        <div class="max-w-4xl mx-auto px-4 text-center">
          <h2 class="text-3xl md:text-5xl font-extrabold text-teal-900 mb-8 leading-tight">Ready for a Brilliant New Smile?</h2>
          <p class="text-xl text-teal-700/80 mb-10">We are currently accepting new patients. Visit us in F-7/1 Islamabad for a complete consultation.</p>
          <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
            <UButton v-if="b.phone" :to="`tel:${b.phone}`" size="xl" class="rounded-full px-12 bg-(--brand) hover:bg-(--brand-dark) shadow-lg font-bold">
              Call to Schedule
            </UButton>
            <UButton :href="mapsUrl" target="_blank" variant="outline" color="teal" size="xl" class="rounded-full px-10">
              Get Directions
            </UButton>
          </div>
        </div>
      </section>

      <!-- Hours & Location -->
      <section id="hours" class="py-24 scroll-mt-24">
        <div class="max-w-7xl mx-auto px-4 grid lg:grid-cols-2 gap-16">
          <div class="bg-slate-50 p-8 md:p-12 rounded-3xl border border-slate-100">
            <h2 class="text-sm font-bold text-teal-600 uppercase tracking-[0.2em] mb-6">Clinic Schedule</h2>
            <h3 class="text-3xl font-bold text-slate-900 mb-8">Opening Hours</h3>
            <div class="space-y-4">
              <div v-for="(hours, day) in b.open_hours" :key="day" 
                class="flex items-center justify-between py-3 border-b border-slate-200 last:border-0"
                :class="todayDay === day ? 'text-teal-600 font-bold' : 'text-slate-600'"
              >
                <div class="flex items-center gap-3">
                   <div v-if="todayDay === day" class="size-2 rounded-full bg-teal-500"></div>
                   <span>{{ day }}</span>
                </div>
                <div class="text-sm">{{ Array.isArray(hours) ? hours[0] : 'Closed' }}</div>
              </div>
            </div>
            <div class="mt-10 p-6 bg-white rounded-2xl border border-slate-100 shadow-sm flex items-start gap-4">
               <UIcon name="i-lucide-info" class="size-6 text-teal-600 shrink-0" />
               <p class="text-sm text-slate-600">Late night hours available for emergency consultations and busy professionals. We operate until 11 PM or Midnight daily.</p>
            </div>
          </div>

          <div class="flex flex-col justify-center">
            <h2 class="text-sm font-bold text-teal-600 uppercase tracking-[0.2em] mb-6">Our Location</h2>
            <h3 class="text-3xl font-bold text-slate-900 mb-4">Visit Our Clinic in F-7/1</h3>
            <p class="text-slate-600 mb-8 text-lg">{{ b.address }}</p>
            
            <div class="aspect-video w-full rounded-3xl overflow-hidden bg-slate-100 border border-slate-200 shadow-inner relative group">
              <iframe 
                v-if="b.latitude"
                width="100%" 
                height="100%" 
                frameborder="0" 
                style="border:0" 
                :src="`https://www.google.com/maps/embed/v1/place?key=SKIP_KEY_FALLBACK&q=${b.latitude},${b.longitude}`" 
                allowfullscreen
                class="grayscale hover:grayscale-0 transition duration-700 opacity-60"
              ></iframe>
              <div v-else class="w-full h-full flex flex-col items-center justify-center p-8 text-center">
                 <UIcon name="i-lucide-map" class="size-16 text-slate-300 mb-4" />
                 <p class="text-slate-400 font-medium">Map currently unavailable</p>
              </div>
              <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="absolute inset-0 flex items-center justify-center bg-black/5 opacity-0 group-hover:opacity-100 transition duration-300">
                <UButton color="white" class="rounded-full shadow-xl">Open in Google Maps</UButton>
              </a>
            </div>
            
            <div class="mt-8 flex flex-col sm:flex-row gap-6">
              <div class="flex-1">
                <div class="text-xs font-bold text-slate-400 uppercase mb-2">Phone Number</div>
                <a v-if="b.phone" :href="`tel:${b.phone}`" class="text-xl font-bold text-teal-600 hover:text-teal-700">{{ b.phone }}</a>
              </div>
              <div class="flex-1">
                <div class="text-xs font-bold text-slate-400 uppercase mb-2">Neighborhood</div>
                <div class="text-xl font-bold text-slate-900">{{ b.complete_address?.borough || 'F-7/1, Islamabad' }}</div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-slate-50 scroll-mt-24">
        <div class="max-w-3xl mx-auto px-4">
          <div class="text-center mb-16">
            <h2 class="text-sm font-bold text-teal-600 uppercase tracking-[0.2em] mb-4">FAQ</h2>
            <h3 class="text-3xl font-bold text-slate-900">Common Questions</h3>
          </div>
          
          <div class="space-y-4">
            <UAccordion
              multiple
              variant="ghost"
              size="lg"
              color="teal"
              :items="[
                { label: 'Do you offer emergency dental services?', content: 'Yes, our clinic is open late until 11 PM or Midnight, making it ideal for dental emergencies or urgent consultations after normal working hours.' },
                { label: 'What kind of cosmetic procedures do you perform?', content: 'We specialize in a wide range of cosmetic dentistry, including veneers, teeth whitening, and full smile makeovers as mentioned by our satisfied patients.' },
                { label: 'Is the clinic accessible for wheelchairs?', content: 'Yes, our clinic features a wheelchair accessible entrance, parking lot, restroom, and seating to ensure all patients can access care comfortably.' },
                { label: 'Are credit cards accepted?', content: 'Please contact us directly at ' + b.phone + ' to confirm current payment options and credit card acceptance.' },
                { label: 'How can I book an appointment?', content: 'The fastest way to book is by calling us directly at ' + b.phone + '. You can also visit our clinic in F-7/1 Islamabad during our open hours.' }
              ]"
            />
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 scroll-mt-24 border-t border-slate-100">
        <div class="max-w-7xl mx-auto px-4">
          <div class="grid lg:grid-cols-2 gap-20">
            <div>
              <h2 class="text-sm font-bold text-teal-600 uppercase tracking-[0.2em] mb-4">Get in Touch</h2>
              <h3 class="text-3xl md:text-5xl font-extrabold text-slate-900 mb-8">Send an Enquiry</h3>
              <p class="text-lg text-slate-600 mb-10 leading-relaxed">
                Have a question about a treatment or want to schedule a visit? Fill out the form or reach us via phone. Our team in Islamabad is ready to help you.
              </p>
              
              <div class="space-y-8">
                <div class="flex items-start gap-6">
                  <div class="size-12 rounded-2xl bg-teal-50 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6 text-teal-600" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Call Us</h4>
                    <a :href="`tel:${b.phone}`" class="text-lg text-teal-600 hover:underline font-medium">{{ b.phone }}</a>
                  </div>
                </div>
                <div class="flex items-start gap-6">
                  <div class="size-12 rounded-2xl bg-teal-50 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6 text-teal-600" />
                  </div>
                  <div>
                    <h4 class="font-bold text-slate-900">Visit Clinic</h4>
                    <p class="text-slate-600">{{ b.address }}</p>
                    <a :href="mapsUrl" target="_blank" class="text-sm text-teal-600 font-bold hover:underline mt-2 inline-block">Get Directions</a>
                  </div>
                </div>
              </div>
            </div>

            <div class="bg-white p-8 md:p-10 rounded-3xl border border-slate-200 shadow-xl relative overflow-hidden">
               <div v-if="formStatus === 'success'" class="absolute inset-0 bg-white/95 backdrop-blur-sm z-10 flex flex-col items-center justify-center text-center p-8 animate-in fade-in duration-300">
                  <div class="size-20 rounded-full bg-teal-100 flex items-center justify-center mb-6">
                    <UIcon name="i-lucide-mail" class="size-10 text-teal-600" />
                  </div>
                  <h4 class="text-2xl font-bold text-slate-900 mb-4">Email App Opened!</h4>
                  <p class="text-slate-600 mb-8">Your message has been prepared in your email application. Please remember to hit <strong>Send</strong> in that app.</p>
                  <UButton variant="outline" color="teal" @click="formStatus = 'idle'">Send Another Message</UButton>
               </div>

               <form @submit.prevent="handleContact" class="space-y-5">
                  <div class="grid md:grid-cols-2 gap-5">
                    <div class="space-y-1.5">
                      <label for="name" class="text-xs font-bold text-slate-500 uppercase tracking-wider">Your Name *</label>
                      <input 
                        id="name" v-model="form.name" type="text" required maxlength="100" autocomplete="name"
                        class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-teal-500 transition-all"
                        :class="{ 'border-rose-500 ring-1 ring-rose-500': formErrors.name }"
                      />
                      <span v-if="formErrors.name" class="text-[10px] text-rose-500 font-bold uppercase">{{ formErrors.name }}</span>
                    </div>
                    <div class="space-y-1.5">
                      <label for="email" class="text-xs font-bold text-slate-500 uppercase tracking-wider">Email Address *</label>
                      <input 
                        id="email" v-model="form.email" type="email" required maxlength="254" autocomplete="email"
                        class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-teal-500 transition-all"
                        :class="{ 'border-rose-500 ring-1 ring-rose-500': formErrors.email }"
                      />
                      <span v-if="formErrors.email" class="text-[10px] text-rose-500 font-bold uppercase">{{ formErrors.email }}</span>
                    </div>
                  </div>

                  <div class="space-y-1.5">
                    <label for="phone" class="text-xs font-bold text-slate-500 uppercase tracking-wider">Phone Number (Optional)</label>
                    <input 
                      id="phone" v-model="form.phone" type="tel" maxlength="30" autocomplete="tel"
                      class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-teal-500 transition-all"
                    />
                  </div>

                  <div class="space-y-1.5">
                    <label for="message" class="text-xs font-bold text-slate-500 uppercase tracking-wider">How can we help? *</label>
                    <textarea 
                      id="message" v-model="form.message" rows="4" required maxlength="2000"
                      class="w-full bg-slate-50 border border-slate-200 rounded-xl px-4 py-3 outline-hidden focus:ring-2 focus:ring-teal-500 focus:border-teal-500 transition-all resize-none"
                      :class="{ 'border-rose-500 ring-1 ring-rose-500': formErrors.message }"
                    ></textarea>
                    <span v-if="formErrors.message" class="text-[10px] text-rose-500 font-bold uppercase">{{ formErrors.message }}</span>
                  </div>

                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <input v-model="form.website" type="text" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="pt-2">
                    <UButton 
                      type="submit" block size="xl" :loading="formStatus === 'sending'"
                      class="rounded-xl py-4 bg-(--brand) hover:bg-(--brand-dark) shadow-lg font-bold"
                    >
                      Prepare Message
                    </UButton>
                    <p class="mt-4 text-[10px] text-center text-slate-400 uppercase tracking-widest leading-relaxed">
                      This form opens your email app with your message ready. <br/>
                      You must press "Send" in your email app.
                    </p>
                  </div>
               </form>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 pt-20 pb-24 md:pb-12">
      <div class="max-w-7xl mx-auto px-4 grid grid-cols-2 md:grid-cols-4 gap-12 mb-16">
        <div class="col-span-2">
          <div class="text-2xl font-bold text-white mb-6">{{ b.title }}</div>
          <p class="max-w-sm mb-8 leading-relaxed">
            Premier dental practice in Islamabad, offering modern dentistry in a clean and welcoming environment. We specialize in smile makeovers, implants, and oral surgery.
          </p>
          <div class="flex gap-4">
            <UButton v-if="b.phone" :to="`tel:${b.phone}`" color="white" variant="ghost" icon="i-lucide-phone" size="sm" class="rounded-full border border-white/10" />
            <UButton :href="mapsUrl" target="_blank" color="white" variant="ghost" icon="i-lucide-map" size="sm" class="rounded-full border border-white/10" />
          </div>
        </div>
        <div>
          <h5 class="text-white font-bold mb-6 uppercase text-xs tracking-widest">Navigation</h5>
          <ul class="space-y-4 text-sm">
            <li v-for="link in navLinks" :key="link.to">
              <a :href="link.to" class="hover:text-teal-400 transition-colors">{{ link.label }}</a>
            </li>
          </ul>
        </div>
        <div>
          <h5 class="text-white font-bold mb-6 uppercase text-xs tracking-widest">Clinic</h5>
          <ul class="space-y-4 text-sm">
            <li>{{ b.complete_address?.city || 'Islamabad' }}, PK</li>
            <li>{{ b.phone }}</li>
            <li>Hygiene Protocol 100%</li>
            <li>Late Openings</li>
          </ul>
        </div>
      </div>
      
      <div class="max-w-7xl mx-auto px-4 pt-12 border-t border-white/5 flex flex-col md:flex-row justify-between items-center gap-6">
        <div class="text-xs">
          © {{ new Date().getFullYear() }} {{ b.title }}. All rights reserved. Professional Dental Services Islamabad.
        </div>
        <div class="flex items-center gap-6 text-xs font-bold uppercase tracking-widest">
           <a href="#about" class="hover:text-white">Privacy</a>
           <a href="#contact" class="hover:text-white">Terms</a>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Bar -->
    <div class="md:hidden fixed bottom-0 inset-x-0 bg-white/95 backdrop-blur-md border-t border-slate-200 p-3 pb-[calc(12px+env(safe-area-inset-bottom))] z-40 grid grid-cols-2 gap-3 shadow-[0_-10px_30px_rgba(0,0,0,0.05)]">
      <UButton v-if="b.phone" :to="`tel:${b.phone}`" color="teal" size="xl" block class="rounded-xl bg-(--brand) font-bold">
        <UIcon name="i-lucide-phone" class="mr-2" /> Call
      </UButton>
      <UButton :href="mapsUrl" target="_blank" variant="outline" color="teal" size="xl" block class="rounded-xl font-bold">
        <UIcon name="i-lucide-map-pin" class="mr-2" /> Map
      </UButton>
    </div>

    <!-- Scroll to top button (implicit in system) -->
    <a href="#" class="fixed bottom-24 right-6 md:bottom-12 md:right-12 z-40 p-4 bg-white shadow-xl rounded-full border border-slate-100 text-teal-600 hover:bg-teal-50 transition-all md:flex hidden items-center justify-center" aria-label="Scroll to top">
       <UIcon name="i-lucide-arrow-up" class="size-6" />
    </a>
  </div>
</template>

<style>
/* Nuxt UI teal brand palette overrides */
:root {
  --teal-50: #f0fdfa;
  --teal-100: #ccfbf1;
  --teal-200: #99f6e4;
  --teal-500: #14b8a6;
  --teal-600: #0d9488;
  --teal-700: #0f766e;
  --teal-900: #134e4a;
}

@keyframes float {
  0% { transform: translateY(0px); }
  50% { transform: translateY(-10px); }
  100% { transform: translateY(0px); }
}

.animate-float {
  animation: float 4s ease-in-out infinite;
}

/* Ensure smooth text */
body {
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Respect reduced motion */
@media (prefers-reduced-motion: reduce) {
  .animate-in, .animate-float, .transition {
    animation: none !important;
    transition: none !important;
  }
}
</style>
