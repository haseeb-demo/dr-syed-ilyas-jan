<template>
  <div class="min-h-dvh bg-slate-50 text-slate-900 font-sans selection:bg-teal-500 selection:text-white antialiased">
    <!-- Skip to content link for accessibility -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-teal-900">
      Skip to content
    </a>

    <!-- Top Navigation -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-slate-200/80 transition-all">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-3 group">
          <div class="size-10 rounded-xl bg-teal-600 flex items-center justify-center text-white font-bold text-xl shadow-md shadow-teal-600/20 group-hover:bg-teal-700 transition-colors">
            {{ businessInitials }}
          </div>
          <div>
            <span class="font-bold text-lg text-slate-900 tracking-tight block leading-none">{{ b?.title || 'Dental Clinic' }}</span>
            <span class="text-xs text-teal-700 font-medium mt-1 block">{{ primaryCategory }}</span>
          </div>
        </a>

        <!-- Desktop Navigation Links -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
          <a href="#services" class="hover:text-teal-700 transition-colors">Services</a>
          <a href="#about" class="hover:text-teal-700 transition-colors">About</a>
          <a href="#reviews" class="hover:text-teal-700 transition-colors">Reviews</a>
          <a href="#location" class="hover:text-teal-700 transition-colors">Location</a>
          <a href="#faq" class="hover:text-teal-700 transition-colors">FAQ</a>
        </nav>

        <!-- Header Actions -->
        <div class="hidden md:flex items-center gap-4">
          <a v-if="cleanPhone" :href="`tel:${cleanPhone}`" class="text-sm font-semibold text-slate-700 hover:text-teal-700 flex items-center gap-2 transition-colors">
            <UIcon name="i-lucide-phone" class="size-4 text-teal-700" />
            <span>{{ b?.phone }}</span>
          </a>
          <a href="#contact" class="inline-flex items-center justify-center px-4 py-2.5 rounded-xl bg-teal-600 hover:bg-teal-700 text-white text-sm font-semibold shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:ring-offset-2">
            Book Consultation
          </a>
        </div>

        <!-- Mobile Menu Toggle Button -->
        <button 
          @click="mobileMenuOpen = !mobileMenuOpen" 
          class="md:hidden p-2.5 rounded-xl text-slate-700 hover:bg-slate-100 focus:outline-hidden focus:ring-2 focus:ring-teal-500"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu Overlay -->
      <div 
        v-if="mobileMenuOpen" 
        id="mobile-menu"
        class="md:hidden absolute top-full left-0 w-full bg-white border-b border-slate-200 shadow-xl py-6 px-6 flex flex-col gap-4 animate-in fade-in slide-in-from-top-4 duration-200"
      >
        <nav class="flex flex-col gap-4 text-base font-medium text-slate-700">
          <a href="#services" @click="mobileMenuOpen = false" class="hover:text-teal-700 py-1 transition-colors">Services</a>
          <a href="#about" @click="mobileMenuOpen = false" class="hover:text-teal-700 py-1 transition-colors">About</a>
          <a href="#reviews" @click="mobileMenuOpen = false" class="hover:text-teal-700 py-1 transition-colors">Reviews</a>
          <a href="#location" @click="mobileMenuOpen = false" class="hover:text-teal-700 py-1 transition-colors">Location</a>
          <a href="#faq" @click="mobileMenuOpen = false" class="hover:text-teal-700 py-1 transition-colors">FAQ</a>
        </nav>
        <div class="pt-4 border-t border-slate-100 flex flex-col gap-3">
          <a v-if="cleanPhone" :href="`tel:${cleanPhone}`" class="flex items-center justify-center gap-2 py-3 rounded-xl bg-slate-100 font-semibold text-slate-800">
            <UIcon name="i-lucide-phone" class="size-5 text-teal-700" />
            <span>{{ b?.phone }}</span>
          </a>
          <a href="#contact" @click="mobileMenuOpen = false" class="flex items-center justify-center py-3 rounded-xl bg-teal-600 text-white font-semibold shadow-md">
            Book Consultation
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-12 pb-20 md:pt-20 md:pb-28 bg-linear-to-b from-teal-50/60 to-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 flex flex-col items-start text-left">
              <div v-if="b?.review_rating" class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-100/80 text-teal-900 text-xs font-semibold mb-6">
                <div class="flex items-center text-amber-500">
                  <UIcon name="i-lucide-star" class="size-4 fill-current" />
                </div>
                <span>{{ b.review_rating }}.0 Rating ({{ b?.review_count || 360 }}+ Patient Reviews)</span>
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-slate-900 tracking-tight text-balance leading-[1.15]">
                Advanced Dental Care with <span class="text-teal-700">{{ b?.title || 'Expert Care' }}</span>
              </h1>

              <p class="mt-6 text-lg sm:text-xl text-slate-600 font-normal leading-relaxed text-pretty max-w-2xl">
                Providing comprehensive dental solutions, advanced cosmetic dentistry, implants, and specialized surgical procedures in a pristine, state-of-the-art clinic in {{ cityName }}.
              </p>

              <div class="mt-8 flex flex-col sm:flex-row items-stretch sm:items-center gap-4 w-full sm:w-auto">
                <a href="#contact" class="inline-flex items-center justify-center px-8 py-4 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-semibold shadow-lg shadow-teal-600/25 transition-all text-center">
                  Book an Appointment
                </a>
                <a v-if="cleanPhone" :href="`tel:${cleanPhone}`" class="inline-flex items-center justify-center px-6 py-4 rounded-xl bg-white hover:bg-slate-100 text-slate-800 font-semibold border border-slate-200 shadow-xs transition-all text-center gap-2">
                  <UIcon name="i-lucide-phone" class="size-5 text-teal-700" />
                  <span>Call {{ b?.phone }}</span>
                </a>
              </div>

              <!-- Quick Highlights Bar -->
              <div class="mt-12 grid grid-cols-2 sm:grid-cols-3 gap-6 pt-8 border-t border-slate-200/80 w-full">
                <div>
                  <div class="text-2xl font-bold text-slate-900">100%</div>
                  <div class="text-xs text-slate-500 font-medium mt-0.5">Hygienic & Organized</div>
                </div>
                <div>
                  <div class="text-2xl font-bold text-slate-900">Modern</div>
                  <div class="text-xs text-slate-500 font-medium mt-0.5">Equipped Facility</div>
                </div>
                <div class="col-span-2 sm:col-span-1">
                  <div class="text-2xl font-bold text-slate-900">Expert</div>
                  <div class="text-xs text-slate-500 font-medium mt-0.5">Specialized Care</div>
                </div>
              </div>
            </div>

            <!-- Hero Image / Visual Card -->
            <div class="lg:col-span-5">
              <div class="relative mx-auto max-w-md lg:max-w-none">
                <div class="absolute -inset-1 rounded-2xl bg-linear-to-r from-teal-600 to-emerald-600 opacity-20 blur-xl"></div>
                <div class="relative rounded-2xl bg-white p-3 shadow-xl border border-slate-200/80">
                  <div class="aspect-4/3 rounded-xl overflow-hidden bg-slate-100 relative">
                    <img 
                      v-if="heroImage" 
                      :src="heroImage" 
                      alt="Dental Clinic Environment" 
                      class="w-full h-full object-cover"
                      loading="eager"
                      fetchpriority="high"
                      referrerpolicy="no-referrer"
                      @error="handleImageError"
                    />
                    <div v-else class="w-full h-full flex items-center justify-center bg-teal-50 text-teal-800">
                      <UIcon name="i-lucide-stethoscope" class="size-16 opacity-40" />
                    </div>
                  </div>
                  <div class="p-4 flex items-center justify-between">
                    <div>
                      <div class="font-semibold text-slate-900 text-sm">Professional Dental Team</div>
                      <div class="text-xs text-slate-500">Dedicated patient comfort & care</div>
                    </div>
                    <UBadge color="neutral" variant="subtle" class="bg-teal-50 text-teal-800 font-medium">Verified Clinic</UBadge>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights / Trust Bar -->
      <section class="py-8 bg-white border-y border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-teal-700 font-bold text-lg flex items-center justify-center gap-1.5 mb-1">
                <UIcon name="i-lucide-map-pin" class="size-5" />
                <span>Location</span>
              </div>
              <p class="text-xs text-slate-600 font-medium line-clamp-1">{{ cityName || 'Islamabad' }}</p>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-teal-700 font-bold text-lg flex items-center justify-center gap-1.5 mb-1">
                <UIcon name="i-lucide-clock" class="size-5" />
                <span>Open Hours</span>
              </div>
              <p class="text-xs text-slate-600 font-medium">Daily Availability</p>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-teal-700 font-bold text-lg flex items-center justify-center gap-1.5 mb-1">
                <UIcon name="i-lucide-shield-check" class="size-5" />
                <span>Accessibility</span>
              </div>
              <p class="text-xs text-slate-600 font-medium">Wheelchair Accessible</p>
            </div>
            <div class="p-4 rounded-xl bg-slate-50 border border-slate-100">
              <div class="text-teal-700 font-bold text-lg flex items-center justify-center gap-1.5 mb-1">
                <UIcon name="i-lucide-star" class="size-5" />
                <span>Patient Trust</span>
              </div>
              <p class="text-xs text-slate-600 font-medium">5.0 Star Rating</p>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Specialties Section -->
      <section id="services" class="py-20 md:py-28 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-xs font-bold uppercase tracking-widest text-teal-700 mb-3">Our Medical Expertise</h2>
            <p class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Comprehensive Dental Specialties</p>
            <p class="mt-4 text-slate-600 text-base">Expert care delivered with precision across a full range of dental treatments and surgical procedures.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(cat, index) in safeArray(b?.categories)" 
              :key="index"
              class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs hover:shadow-md transition-shadow flex flex-col justify-between"
            >
              <div>
                <div class="size-12 rounded-xl bg-teal-50 text-teal-700 flex items-center justify-center mb-6 font-semibold">
                  <UIcon :name="getCategoryIcon(cat)" class="size-6" />
                </div>
                <h3 class="text-lg font-bold text-slate-900 mb-2">{{ cat }}</h3>
                <p class="text-slate-600 text-sm leading-relaxed">
                  Professional evaluation, personalized treatment plans, and comfortable execution by experienced practitioners.
                </p>
              </div>
              <div class="mt-6 pt-4 border-t border-slate-100 flex items-center justify-between text-xs font-semibold text-teal-700">
                <span>Available at clinic</span>
                <UIcon name="i-lucide-arrow-right" class="size-4" />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-20 md:py-28 bg-white overflow-hidden">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-6">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold mb-6">
                <UIcon name="i-lucide-award" class="size-4 text-teal-700" />
                <span>Professional Dental Practice</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight text-balance">
                Committed to Exceptional Patient Comfort & Clinical Excellence
              </h2>
              <p class="mt-6 text-slate-600 text-base leading-relaxed">
                Patients consistently highlight our commitment to cleanliness, organization, and approachable patient care. Whether you require routine hygiene, restorative cosmetic work, or advanced surgical procedures, our clinic provides a welcoming environment tailored to your well-being.
              </p>

              <!-- Accessibility Features -->
              <div class="mt-8 space-y-3">
                <div v-for="opt in accessibilityOptions" :key="opt.name" class="flex items-center gap-3">
                  <div class="size-6 rounded-full bg-teal-100 text-teal-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-check" class="size-4" />
                  </div>
                  <span class="text-sm font-medium text-slate-700">{{ opt.name }}</span>
                </div>
              </div>

              <div class="mt-10">
                <a href="#contact" class="inline-flex items-center justify-center px-6 py-3.5 rounded-xl bg-slate-900 hover:bg-slate-800 text-white font-semibold text-sm shadow-sm transition-all">
                  Schedule Your Visit
                </a>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="grid grid-cols-2 gap-4">
                <div class="space-y-4">
                  <div class="rounded-2xl bg-teal-600 p-8 text-white shadow-lg flex flex-col justify-between aspect-square">
                    <UIcon name="i-lucide-shield-check" class="size-10 opacity-80" />
                    <div>
                      <div class="text-3xl font-extrabold">360+</div>
                      <div class="text-xs text-teal-100 font-medium mt-1">5-Star Patient Reviews</div>
                    </div>
                  </div>
                  <div class="rounded-2xl bg-slate-100 p-6 border border-slate-200/80 aspect-4/3 overflow-hidden flex items-center justify-center text-slate-400">
                    <img v-if="thumbnailUrl" :src="thumbnailUrl" alt="Clinic Preview" class="w-full h-full object-cover rounded-xl" loading="lazy" referrerpolicy="no-referrer" @error="handleImageError" />
                    <UIcon v-else name="i-lucide-image" class="size-10" />
                  </div>
                </div>
                <div class="space-y-4 pt-8">
                  <div class="rounded-2xl bg-slate-900 text-white p-6 border border-slate-800 aspect-4/3 overflow-hidden flex items-center justify-center">
                    <div class="text-center">
                      <div class="text-xl font-bold">100%</div>
                      <div class="text-xs text-slate-400 mt-1">Hygienic Standard</div>
                    </div>
                  </div>
                  <div class="rounded-2xl bg-teal-50 p-8 border border-teal-100 text-teal-900 flex flex-col justify-between aspect-square">
                    <UIcon name="i-lucide-heart-handshake" class="size-10 text-teal-700" />
                    <div>
                      <div class="font-bold text-lg">Patient First</div>
                      <div class="text-xs text-teal-700 font-medium mt-1">Approachable & Patient Care</div>
                    </div>
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery Section (if images available) -->
      <section v-if="galleryImages.length >= 3" class="py-20 md:py-28 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-xs font-bold uppercase tracking-widest text-teal-700 mb-3">Clinic & Patient Gallery</h2>
            <p class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Visualizing Our Care Environment</p>
            <p class="mt-4 text-slate-600 text-base">Explore our modern treatment rooms and facilities captured by patients and staff.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="rounded-2xl overflow-hidden bg-white border border-slate-200 shadow-xs aspect-4/3">
              <img :src="img" alt="Clinic or Treatment Photo" class="w-full h-full object-cover hover:scale-105 transition-transform duration-300" loading="lazy" referrerpolicy="no-referrer" @error="handleImageError" />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 md:py-28 bg-white border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-xs font-bold uppercase tracking-widest text-teal-700 mb-3">Why Choose Us</h2>
            <p class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">What Our Patients Value Most</p>
            <p class="mt-4 text-slate-600 text-base">Based on verified patient reviews and feedback regarding their visits.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-sparkles" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-slate-900 mb-3">Immaculate Cleanliness</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Patients consistently praise our pristine, organized, and thoroughly hygienic clinic environment from the moment they walk in.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-user-check" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-slate-900 mb-3">Patient-Centric Approach</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Approachable, patient, and professional treatment. We take the time to listen to your concerns and explain procedures clearly.
              </p>
            </div>

            <div class="p-8 rounded-2xl bg-slate-50 border border-slate-200/80">
              <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center mb-6">
                <UIcon name="i-lucide-cpu" class="size-6" />
              </div>
              <h3 class="text-lg font-bold text-slate-900 mb-3">Modern Equipment</h3>
              <p class="text-slate-600 text-sm leading-relaxed">
                Equipped with modern dental technology to handle implants, veneers, surgery, and routine checkups efficiently and comfortably.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Mid-page CTA -->
      <section class="py-16 bg-teal-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
          <h2 class="text-3xl sm:text-4xl font-extrabold tracking-tight">Ready for Exceptional Dental Care?</h2>
          <p class="mt-4 text-teal-100 text-base max-w-2xl mx-auto">
            Book your consultation today with {{ b?.title || 'our clinic' }} in {{ cityName }}. Experience professional and comfortable dental treatments.
          </p>
          <div class="mt-8 flex flex-col sm:flex-row items-center justify-center gap-4">
            <a href="#contact" class="w-full sm:w-auto inline-flex items-center justify-center px-8 py-4 rounded-xl bg-white text-teal-900 font-semibold hover:bg-teal-50 transition-all">
              Book an Appointment
            </a>
            <a v-if="cleanPhone" :href="`tel:${cleanPhone}`" class="w-full sm:w-auto inline-flex items-center justify-center px-6 py-4 rounded-xl bg-teal-800 text-white font-semibold hover:bg-teal-700 border border-teal-700 transition-all gap-2">
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call {{ b?.phone }}</span>
            </a>
          </div>
        </div>
      </section>

      <!-- Customer Reviews Section -->
      <section id="reviews" class="py-20 md:py-28 bg-slate-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto mb-16">
            <h2 class="text-xs font-bold uppercase tracking-widest text-teal-700 mb-3">Patient Testimonials</h2>
            <p class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Selected Reviews</p>
            <p class="mt-4 text-slate-600 text-base">Hear what our patients have to say about their treatments and experience.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div 
              v-for="(rev, idx) in safeArray(b?.user_reviews)" 
              :key="idx" 
              class="bg-white p-8 rounded-2xl border border-slate-200/80 shadow-xs flex flex-col justify-between"
            >
              <div>
                <div class="flex items-center justify-between mb-4">
                  <div class="flex items-center gap-3">
                    <div class="size-10 rounded-full bg-teal-100 text-teal-800 font-bold flex items-center justify-center overflow-hidden">
                      <img v-if="rev?.ProfilePicture" :src="rev.ProfilePicture" alt="Reviewer avatar" class="w-full h-full object-cover" referrerpolicy="no-referrer" @error="handleImageError" />
                      <span v-else>{{ (rev?.Name || 'P').charAt(0) }}</span>
                    </div>
                    <div>
                      <div class="font-bold text-slate-900 text-sm">{{ rev?.Name || 'Patient' }}</div>
                      <div class="text-xs text-slate-500">{{ rev?.When || 'Verified Patient' }}</div>
                    </div>
                  </div>
                  <div class="flex items-center text-amber-500">
                    <UIcon name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                </div>
                <p class="text-slate-600 text-sm leading-relaxed line-clamp-6">
                  "{{ rev?.Description || rev?.text_original || '' }}"
                </p>
              </div>

              <!-- Review photo if available -->
              <div v-if="safeArray(rev?.Images).length > 0" class="mt-6 pt-4 border-t border-slate-100">
                <div class="size-16 rounded-lg overflow-hidden bg-slate-100">
                  <img :src="rev.Images[0]" alt="Review attachment" class="w-full h-full object-cover" referrerpolicy="no-referrer" @error="handleImageError" />
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours Section -->
      <section class="py-20 md:py-28 bg-white border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-xs font-bold uppercase tracking-widest text-teal-700 mb-3">Schedule</h2>
            <p class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Clinic Opening Hours</p>
            <p class="mt-4 text-slate-600 text-base">Visit us or book an appointment during our operational hours.</p>
          </div>

          <div class="bg-slate-50 rounded-2xl border border-slate-200 overflow-hidden shadow-xs">
            <div 
              v-for="(hours, day) in (b?.open_hours || {})" 
              :key="day" 
              class="flex items-center justify-between px-6 py-4 border-b border-slate-200/60 last:border-b-0 text-sm"
            >
              <span class="font-bold text-slate-900">{{ day }}</span>
              <span class="text-slate-600 font-medium">{{ Array.isArray(hours) ? hours.join(', ') : hours }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-20 md:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5">
              <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold mb-6">
                <UIcon name="i-lucide-map-pin" class="size-4 text-teal-700" />
                <span>Visit Our Clinic</span>
              </div>
              <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Location & Directions</h2>
              <p class="mt-4 text-slate-600 text-base leading-relaxed">
                {{ b?.address || 'Islamabad, Pakistan' }}
              </p>

              <div class="mt-8 space-y-4">
                <div v-if="b?.phone" class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-500 font-medium">Phone Number</div>
                    <a :href="`tel:${cleanPhone}`" class="text-sm font-bold text-slate-900 hover:text-teal-700">{{ b.phone }}</a>
                  </div>
                </div>

                <div class="flex items-center gap-3">
                  <div class="size-10 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-navigation" class="size-5" />
                  </div>
                  <div>
                    <div class="text-xs text-slate-500 font-medium">Directions</div>
                    <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="text-sm font-bold text-teal-700 hover:underline">Open in Google Maps</a>
                  </div>
                </div>
              </div>
            </div>

            <!-- Map Embed / Placeholder -->
            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden bg-slate-200 h-96 border border-slate-300 shadow-xs relative">
                <iframe 
                  v-if="hasValidCoordinates"
                  :src="`https://maps.google.com/maps?q=${b.latitude},${b.longitude}&z=15&output=embed`"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  title="Clinic Location Map"
                ></iframe>
                <div v-else class="w-full h-full flex flex-col items-center justify-center p-6 text-center text-slate-500 bg-slate-100">
                  <UIcon name="i-lucide-map" class="size-12 mb-2 text-slate-400" />
                  <p class="font-semibold text-slate-700">{{ b?.address || 'Islamabad, Pakistan' }}</p>
                  <a :href="mapsUrl" target="_blank" rel="noopener noreferrer" class="mt-4 px-4 py-2 rounded-xl bg-teal-600 text-white text-xs font-semibold shadow-xs">
                    View on Google Maps
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-20 md:py-28 bg-white border-t border-slate-200">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-16">
            <h2 class="text-xs font-bold uppercase tracking-widest text-teal-700 mb-3">Common Questions</h2>
            <p class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Frequently Asked Questions</p>
            <p class="mt-4 text-slate-600 text-base">Find answers regarding appointments, location, and our dental services.</p>
          </div>

          <div class="space-y-4">
            <details v-for="(faq, idx) in faqList" :key="idx" class="group bg-slate-50 rounded-2xl border border-slate-200 p-6 open:bg-white transition-all">
              <summary class="flex items-center justify-between cursor-pointer font-bold text-slate-900 text-base list-none">
                <span>{{ faq.q }}</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-slate-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-slate-600 text-sm leading-relaxed">
                {{ faq.a }}
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-20 md:py-28 bg-slate-50 border-t border-slate-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            <!-- Left Info Column -->
            <div class="lg:col-span-5 flex flex-col justify-between">
              <div>
                <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-teal-50 text-teal-800 text-xs font-semibold mb-6">
                  <UIcon name="i-lucide-mail" class="size-4 text-teal-700" />
                  <span>Get in Touch</span>
                </div>
                <h2 class="text-3xl sm:text-4xl font-extrabold text-slate-900 tracking-tight">Contact Our Clinic</h2>
                <p class="mt-4 text-slate-600 text-base leading-relaxed">
                  Have questions about our treatments or wish to schedule an appointment? Reach out directly or send us an enquiry through our contact form.
                </p>

                <div class="mt-8 space-y-6">
                  <div v-if="b?.phone" class="flex items-center gap-4">
                    <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-phone" class="size-6" />
                    </div>
                    <div>
                      <div class="text-xs text-slate-500 font-medium">Phone</div>
                      <a :href="`tel:${cleanPhone}`" class="text-base font-bold text-slate-900 hover:text-teal-700">{{ b.phone }}</a>
                    </div>
                  </div>

                  <div class="flex items-center gap-4">
                    <div class="size-12 rounded-xl bg-teal-100 text-teal-800 flex items-center justify-center shrink-0">
                      <UIcon name="i-lucide-map-pin" class="size-6" />
                    </div>
                    <div>
                      <div class="text-xs text-slate-500 font-medium">Address</div>
                      <div class="text-sm font-bold text-slate-900">{{ b?.address || 'Islamabad, Pakistan' }}</div>
                    </div>
                  </div>
                </div>
              </div>

              <div class="mt-12 p-6 rounded-2xl bg-teal-900 text-white">
                <div class="font-bold text-base mb-1">Direct Consultation</div>
                <p class="text-xs text-teal-100">Call us directly to secure your appointment time promptly.</p>
                <a v-if="cleanPhone" :href="`tel:${cleanPhone}`" class="mt-4 inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-white text-teal-900 font-semibold text-xs shadow-xs hover:bg-teal-50 transition-colors">
                  <UIcon name="i-lucide-phone" class="size-4" />
                  <span>Call Now</span>
                </a>
              </div>
            </div>

            <!-- Right Contact Form Column -->
            <div class="lg:col-span-7">
              <div class="bg-white p-8 sm:p-10 rounded-2xl border border-slate-200/80 shadow-sm">
                <h3 class="text-xl font-bold text-slate-900 mb-2">Send an Enquiry</h3>
                <p class="text-slate-600 text-sm mb-6">Fill out the form below to prepare your message.</p>

                <form @submit.prevent="handleFormSubmit" class="space-y-6" novalidate>
                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website-field">Website</label>
                    <input type="text" id="website-field" v-model="form.website" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-6">
                    <div>
                      <label for="contact-name" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">Your Name *</label>
                      <input 
                        type="text" 
                        id="contact-name" 
                        v-model="form.name" 
                        required 
                        maxlength="100"
                        autocomplete="name"
                        :aria-invalid="!!formErrors.name"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-teal-500 focus:border-teal-500 outline-hidden text-sm"
                        placeholder="John Doe"
                      />
                      <span v-if="formErrors.name" class="text-xs text-red-600 mt-1 block">{{ formErrors.name }}</span>
                    </div>

                    <div>
                      <label for="contact-email" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">Email Address *</label>
                      <input 
                        type="email" 
                        id="contact-email" 
                        v-model="form.email" 
                        required 
                        maxlength="254"
                        autocomplete="email"
                        :aria-invalid="!!formErrors.email"
                        class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-teal-500 focus:border-teal-500 outline-hidden text-sm"
                        placeholder="john@example.com"
                      />
                      <span v-if="formErrors.email" class="text-xs text-red-600 mt-1 block">{{ formErrors.email }}</span>
                    </div>
                  </div>

                  <div>
                    <label for="contact-phone" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">Phone Number (Optional)</label>
                    <input 
                      type="tel" 
                      id="contact-phone" 
                      v-model="form.phone" 
                      maxlength="30"
                      autocomplete="tel"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-teal-500 focus:border-teal-500 outline-hidden text-sm"
                      placeholder="+92 300 1234567"
                    />
                  </div>

                  <div>
                    <label for="contact-message" class="block text-xs font-bold text-slate-700 uppercase tracking-wider mb-2">Message *</label>
                    <textarea 
                      id="contact-message" 
                      v-model="form.message" 
                      required 
                      rows="4" 
                      maxlength="2000"
                      :aria-invalid="!!formErrors.message"
                      class="w-full px-4 py-3 rounded-xl border border-slate-300 focus:ring-2 focus:ring-teal-500 focus:border-teal-500 outline-hidden text-sm"
                      placeholder="Please let us know how we can help you..."
                    ></textarea>
                    <span v-if="formErrors.message" class="text-xs text-red-600 mt-1 block">{{ formErrors.message }}</span>
                  </div>

                  <div>
                    <button 
                      type="submit" 
                      :disabled="formStatus === 'sending'"
                      class="w-full py-4 px-6 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-semibold text-sm shadow-sm transition-all focus:outline-hidden focus:ring-2 focus:ring-teal-500 focus:ring-offset-2 disabled:opacity-50"
                    >
                      {{ formStatus === 'sending' ? 'Preparing Email...' : 'Send Enquiry via Email App' }}
                    </button>
                    <p class="mt-3 text-xs text-slate-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>

                  <div v-if="formStatus === 'success'" aria-live="polite" class="p-4 rounded-xl bg-teal-50 border border-teal-200 text-teal-900 text-xs leading-relaxed">
                    Your email app should have opened. If it did not, contact us directly at <a :href="`tel:${cleanPhone}`" class="underline font-semibold">{{ b?.phone }}</a>.
                  </div>
                </form>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-slate-900 text-slate-400 py-16 border-t border-slate-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-12 gap-12 mb-12">
          <div class="md:col-span-5">
            <div class="flex items-center gap-3 mb-4">
              <div class="size-8 rounded-lg bg-teal-600 flex items-center justify-center text-white font-bold text-sm">
                {{ businessInitials }}
              </div>
              <span class="font-bold text-white text-lg tracking-tight">{{ b?.title || 'Dental Clinic' }}</span>
            </div>
            <p class="text-sm text-slate-400 leading-relaxed max-w-sm">
              Professional dental care, cosmetic dentistry, and specialized surgical procedures in {{ cityName }}.
            </p>
          </div>

          <div class="md:col-span-3">
            <div class="font-bold text-white text-sm mb-4">Quick Navigation</div>
            <ul class="space-y-2 text-sm">
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
            </ul>
          </div>

          <div class="md:col-span-4">
            <div class="font-bold text-white text-sm mb-4">Contact Information</div>
            <ul class="space-y-3 text-sm">
              <li v-if="b?.phone" class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-teal-500" />
                <a :href="`tel:${cleanPhone}`" class="hover:text-white transition-colors">{{ b.phone }}</a>
              </li>
              <li class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-teal-500 shrink-0 mt-0.5" />
                <span>{{ b?.address || 'Islamabad, Pakistan' }}</span>
              </li>
            </ul>
          </div>
        </div>

        <div class="pt-8 border-t border-slate-800 flex flex-col sm:flex-row items-center justify-between text-xs text-slate-500">
          <div>&copy; {{ currentYear }} {{ b?.title || 'Dental Clinic' }}. All rights reserved.</div>
          <div class="mt-4 sm:mt-0 flex gap-6">
            <a href="#contact" class="hover:text-slate-400 transition-colors">Privacy Policy</a>
            <a href="#contact" class="hover:text-slate-400 transition-colors">Terms of Service</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-30 bg-white/95 backdrop-blur-md border-t border-slate-200 p-4 pb-[env(safe-area-inset-bottom)] flex items-center gap-3 shadow-lg">
      <a v-if="cleanPhone" :href="`tel:${cleanPhone}`" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-slate-100 hover:bg-slate-200 text-slate-900 font-semibold text-sm transition-colors">
        <UIcon name="i-lucide-phone" class="size-4 text-teal-700" />
        <span>Call Now</span>
      </a>
      <a href="#contact" class="flex-1 flex items-center justify-center gap-2 py-3 rounded-xl bg-teal-600 hover:bg-teal-700 text-white font-semibold text-sm shadow-sm transition-colors">
        <UIcon name="i-lucide-calendar" class="size-4" />
        <span>Book Visit</span>
      </a>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawInfo } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawInfo.value || {})

// Computed helpers
const currentYear = new Date().getFullYear()
const mobileMenuOpen = ref(false)

const businessInitials = computed(() => {
  const title = b.value?.title
  if (!title || typeof title !== 'string') return 'DC'
  const parts = title.replace(/^(Dr\.|Mr\.|Mrs\.|Ms\.)\s*/i, '').trim().split(' ')
  if (parts.length >= 2) {
    return (parts[0][0] + parts[1][0]).toUpperCase()
  }
  return title.substring(0, 2).toUpperCase()
})

const primaryCategory = computed(() => {
  const cats = b.value?.categories
  if (Array.isArray(cats) && cats.length > 0 && typeof cats[0] === 'string') {
    return cats[0]
  }
  return typeof b.value?.category === 'string' ? b.value.category : 'Dental Clinic'
})

const cityName = computed(() => {
  const city = b.value?.complete_address?.city
  if (typeof city === 'string' && city.trim()) return city.trim()
  return 'Islamabad'
})

const cleanPhone = computed(() => {
  const phone = b.value?.phone
  if (typeof phone !== 'string') return ''
  return phone.replace(/[^\d+]/g, '')
})

const heroImage = computed(() => {
  const imgs = b.value?.images
  if (Array.isArray(imgs) && imgs.length > 0 && typeof imgs[0] === 'string') {
    return imgs[0]
  }
  const thumb = b.value?.thumbnail
  if (typeof thumb === 'string' && thumb.trim()) {
    return thumb.trim()
  }
  return ''
})

const thumbnailUrl = computed(() => {
  const thumb = b.value?.thumbnail
  if (typeof thumb === 'string' && thumb.trim()) return thumb.trim()
  return ''
})

const galleryImages = computed(() => {
  const list: string[] = []
  const imgs = b.value?.images
  if (Array.isArray(imgs)) {
    for (const img of imgs) {
      if (typeof img === 'string' && img.trim()) list.push(img.trim())
    }
  }
  const thumb = b.value?.thumbnail
  if (typeof thumb === 'string' && thumb.trim() && !list.includes(thumb.trim())) {
    list.push(thumb.trim())
  }
  const reviews = b.value?.user_reviews
  if (Array.isArray(reviews)) {
    for (const rev of reviews) {
      const revImgs = rev?.Images
      if (Array.isArray(revImgs)) {
        for (const rImg of revImgs) {
          if (typeof rImg === 'string' && rImg.trim() && !list.includes(rImg.trim())) {
            list.push(rImg.trim())
          }
        }
      }
    }
  }
  return list
})

const accessibilityOptions = computed(() => {
  const aboutList = b.value?.about
  if (!Array.isArray(aboutList)) return []
  for (const group of aboutList) {
    if (group?.id === 'accessibility' && Array.isArray(group?.options)) {
      return group.options.filter((opt: any) => opt?.enabled === true && typeof opt?.name === 'string')
    }
  }
  return []
})

const hasValidCoordinates = computed(() => {
  const lat = Number(b.value?.latitude)
  const lng = Number(b.value?.longitude ?? b.value?.longtitude)
  return Number.isFinite(lat) && Number.isFinite(lng)
})

const mapsUrl = computed(() => {
  if (hasValidCoordinates.value) {
    const lat = Number(b.value.latitude)
    const lng = Number(b.value.longitude ?? b.value.longtitude)
    return `https://www.google.com/maps/search/?api=1&query=${lat},${lng}`
  }
  const addr = b.value?.address || b.value?.title || 'Islamabad'
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(addr)}`
})

const faqList = computed(() => [
  {
    q: 'How can I book an appointment?',
    a: `You can easily book an appointment by calling us directly at ${b.value?.phone || 'our phone number'} or by sending us an enquiry through our contact form.`
  },
  {
    q: 'Where is the clinic located?',
    a: `Our clinic is conveniently located at ${b.value?.address || 'Islamabad, Pakistan'}.`
  },
  {
    q: 'What dental services are offered?',
    a: `We offer comprehensive dental care including cosmetic dentistry, dental implants, orthodontics, endodontics, oral surgery, pediatric dentistry, and professional hygiene.`
  },
  {
    q: 'What are the clinic opening hours?',
    a: 'We are open daily from morning through late evening across the week. You can check the detailed opening schedule in our hours section above.'
  },
  {
    q: 'Is the clinic wheelchair accessible?',
    a: 'Yes, our clinic features wheelchair accessible entrance, parking lot, restroom, and seating to ensure comfort for all patients.'
  }
])

function getCategoryIcon(cat: string): string {
  const lower = (cat || '').toLowerCase()
  if (lower.includes('implants')) return 'i-lucide-activity'
  if (lower.includes('surgery') || lower.includes('surgeon')) return 'i-lucide-scissors'
  if (lower.includes('ortho')) return 'i-lucide-smile'
  if (lower.includes('pediatric')) return 'i-lucide-baby'
  if (lower.includes('cosmetic')) return 'i-lucide-sparkles'
  return 'i-lucide-stethoscope'
}

function handleImageError(e: Event) {
  const target = e.target as HTMLElement | null
  if (target) {
    target.style.display = 'none'
  }
}

// Contact form state & validation
const form = ref({
  name: '',
  email: '',
  phone: '',
  message: '',
  website: '' // honeypot
})

const formErrors = ref({
  name: '',
  email: '',
  message: ''
})

const formStatus = ref<'idle' | 'sending' | 'success' | 'error'>('idle')

function handleFormSubmit() {
  formErrors.value = { name: '', email: '', message: '' }

  // Honeypot check
  if (form.value.website.trim() !== '') {
    formStatus.value = 'success'
    return
  }

  const name = form.value.name.trim()
  const email = form.value.email.trim()
  const message = form.value.message.trim()

  let hasError = false
  if (!name) {
    formErrors.value.name = 'Name is required.'
    hasError = true
  } else if (name.length > 100) {
    formErrors.value.name = 'Name must be under 100 characters.'
    hasError = true
  }

  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
  if (!email) {
    formErrors.value.email = 'Email is required.'
    hasError = true
  } else if (!emailRegex.test(email) || email.length > 254) {
    formErrors.value.email = 'Please enter a valid email address.'
    hasError = true
  }

  if (!message) {
    formErrors.value.message = 'Message is required.'
    hasError = true
  } else if (message.length > 2000) {
    formErrors.value.message = 'Message must be under 2000 characters.'
    hasError = true
  }

  if (hasError) return

  formStatus.value = 'sending'

  const recipient = 'info@example.com' // fallback email if needed
  const subject = encodeURIComponent(`Enquiry from ${name} via website`)
  const body = encodeURIComponent(
    `Name: ${name}\nEmail: ${email}\nPhone: ${form.value.phone.trim() || 'N/A'}\n\nMessage:\n${message}`
  )

  const mailtoUrl = `mailto:${recipient}?subject=${subject}&body=${body}`

  setTimeout(() => {
    window.location.href = mailtoUrl
    formStatus.value = 'success'
  }, 300)
}

// SEO & Metadata setup
const seoTitle = computed(() => {
  const title = b.value?.title
  const cat = primaryCategory.value
  const city = cityName.value
  if (title) return `${title} | ${cat} in ${city}`
  return 'Dental Clinic & Cosmetic Dentistry'
})

const seoDescription = computed(() => {
  const desc = b.value?.description
  if (typeof desc === 'string' && desc.trim()) return desc.trim()
  return `Professional dental care, cosmetic dentistry, implants, and oral surgery in ${cityName.value}. Clean, modern, and patient-centric care with 5-star ratings.`
})

useSeoMeta({
  title: seoTitle,
  description: seoDescription,
  ogTitle: seoTitle,
  ogDescription: seoDescription,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: seoTitle,
  twitterDescription: seoDescription
})

// Mandatory Open Graph Images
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
  defineWebPage({
    name: seoTitle
  }),
  defineWebSite({
    name: computed(() => b.value?.title || 'Dental Clinic')
  }),
  defineLocalBusiness({
    '@type': 'Dentist',
    name: computed(() => b.value?.title || 'Dental Clinic'),
    image: heroImage,
    telephone: computed(() => b.value?.phone || ''),
    address: computed(() => b.value?.address || ''),
    geo: {
      '@type': 'GeoCoordinates',
      latitude: computed(() => Number(b.value?.latitude) || 0),
      longitude: computed(() => Number(b.value?.longitude ?? b.value?.longtitude) || 0)
    },
    priceRange: '$$'
  }),
  defineFAQPage({
    mainEntity: faqList.value.map(faq => ({
      '@type': 'Question',
      name: faq.q,
      acceptedAnswer: {
        '@type': 'Answer',
        text: faq.a
      }
    }))
  })
])
</script>
