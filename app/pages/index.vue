<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({
  colorMode: 'light'
})

const { data: rawData } = await useFetch('/api/info.json', {
  default: () => null
})

const b = computed(() => rawData.value || {
  title: "SHAH DENTAL CARE CLINIC",
  category: "Dentist",
  categories: ["Dentist"],
  address: "Main stop Korangi #02, Sector 33/A Sector 41 A Korangi, Karachi, 74900, Pakistan",
  phone: "+92 312 1040273",
  complete_address: {
    street: "Main stop Korangi #02",
    city: "Karachi",
    postal_code: "74900",
    borough: "Sector 33/A Sector 41 A Korangi",
    country: "PK"
  },
  latitude: 24.8231701,
  longitude: 67.1396997,
  timezone: "Asia/Karachi",
  link: "https://www.google.com/maps/place/SHAH+DENTAL+CARE+CLINIC/data=!4m7!3m6!1s0x3eb33b80311fa5ef:0xf479feb57a3dc1c6!8m2!3d24.8231701!4d67.1396997!16s%2Fg%2F11xsy6sz2h!19sChIJ76UfMYA7sz4RxsE9erX-efQ?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMi4wIJJjKgBIAVAD&rclk=1",
  review_count: 0,
  review_rating: 0
})

const title = computed(() => b.value?.title || 'Shah Dental Care Clinic')
const category = computed(() => b.value?.category || 'Dentist')
const address = computed(() => b.value?.address || 'Main stop Korangi #02, Karachi, Pakistan')
const phone = computed(() => b.value?.phone || '+92 312 1040273')
const city = computed(() => b.value?.complete_address?.city || 'Karachi')

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
})

useSeoMeta({
  title: `${title.value} | Professional ${category.value} in ${city.value}`,
  description: `Visit ${title.value} located at ${address.value}. Professional dental care services in ${city.value}. Contact us at ${phone.value} for appointments.`,
  ogTitle: `${title.value} | ${category.value}`,
  ogDescription: `Professional dental care services at ${address.value}.`,
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: `${title.value}`,
  twitterDescription: `Professional dental care services in ${city.value}.`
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

useSchemaOrg([
  defineWebPage({
    name: title.value
  }),
  defineWebSite({
    name: title.value
  }),
  defineLocalBusiness({
    name: title.value,
    image: '',
    telephone: phone.value,
    address: {
      '@type': 'PostalAddress',
      streetAddress: b.value?.complete_address?.street || address.value,
      addressLocality: city.value,
      postalCode: b.value?.complete_address?.postal_code || '74900',
      addressCountry: b.value?.complete_address?.country || 'PK'
    },
    geo: {
      '@type': 'GeoCoordinates',
      latitude: b.value?.latitude || 24.8231701,
      longitude: b.value?.longitude || 67.1396997
    },
    url: ''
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
const formName = ref('')
const formEmail = ref('')
const formPhone = ref('')
const formMessage = ref('')
const formWebsite = ref('') // Honeypot
const formStatus = ref<'idle' | 'success'>('idle')

const handleContactSubmit = () => {
  if (formWebsite.value) {
    // Honeypot triggered silently
    formStatus.value = 'success'
    return
  }

  if (!formName.value.trim() || !formEmail.value.trim() || !formMessage.value.trim()) {
    return
  }

  const recipient = 'info@shahdentalcare.example' // Default fallback since no email provided in JSON
  const subject = encodeURIComponent(`Enquiry from ${formName.value.trim()} via website`)
  const body = encodeURIComponent(
    `Name: ${formName.value.trim()}\nEmail: ${formEmail.value.trim()}\nPhone: ${formPhone.value.trim() || 'N/A'}\n\nMessage:\n${formMessage.value.trim()}`
  )

  window.location.href = `mailto:${recipient}?subject=${subject}&body=${body}`
  formStatus.value = 'success'
}

onMounted(() => {
  // Client-side initialization if needed
})
</script>

<template>
  <div class="min-h-dvh bg-white text-zinc-900 selection:bg-cyan-100 selection:text-cyan-900 font-sans antialiased" style="--brand: #0e7490; --brand-dark: #155e75; --brand-soft: #ecfeff; --brand-ink: #164e63;">
    
    <!-- Skip Link -->
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-cyan-900 focus:shadow-md">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="flex items-center gap-2 text-xl font-bold tracking-tight text-zinc-900">
          <UIcon name="i-lucide-activity" class="size-6 text-(--brand)" />
          <span>{{ title }}</span>
        </a>

        <!-- Desktop Nav -->
        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-(--brand) transition-colors">About</a>
          <a href="#services" class="hover:text-(--brand) transition-colors">Services</a>
          <a href="#location" class="hover:text-(--brand) transition-colors">Location</a>
          <a href="#faq" class="hover:text-(--brand) transition-colors">FAQ</a>
          <a href="#contact" class="hover:text-(--brand) transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-3">
          <UButton
            :to="`tel:${phone}`"
            icon="i-lucide-phone"
            size="md"
            class="bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-4 py-2.5 rounded-lg shadow-xs transition-all"
          >
            Call Clinic
          </UButton>
        </div>

        <!-- Mobile Menu Toggle -->
        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-zinc-600 hover:text-zinc-900 hover:bg-zinc-100 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          aria-label="Toggle navigation menu"
          @click="toggleMobileMenu"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div
        v-if="mobileMenuOpen"
        id="mobile-menu"
        class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a
          href="#about"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          About
        </a>
        <a
          href="#services"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          Services
        </a>
        <a
          href="#location"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          Location
        </a>
        <a
          href="#faq"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          FAQ
        </a>
        <a
          href="#contact"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
          @click="closeMobileMenu"
        >
          Contact
        </a>
        <div class="pt-2">
          <UButton
            :to="`tel:${phone}`"
            icon="i-lucide-phone"
            block
            size="lg"
            class="bg-(--brand) text-white py-3 rounded-lg font-medium"
          >
            Call {{ phone }}
          </UButton>
        </div>
      </div>
    </header>

    <main id="main-content">
      
      <!-- Hero Section -->
      <section class="relative overflow-hidden pt-16 pb-24 lg:pt-24 lg:pb-32 bg-gradient-to-b from-(--brand-soft)/40 to-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-7 space-y-6 text-center lg:text-left">
              <UBadge variant="subtle" color="primary" class="inline-flex items-center gap-1.5 px-3 py-1 text-xs font-semibold uppercase tracking-wider bg-(--brand-soft) text-(--brand-ink) rounded-full">
                <UIcon name="i-lucide-shield-check" class="size-4" />
                Professional Healthcare
              </UBadge>
              
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-zinc-900 tracking-tight text-balance">
                {{ title }}
              </h1>
              
              <p class="text-lg sm:text-xl text-zinc-600 max-w-2xl mx-auto lg:mx-0 text-pretty leading-relaxed">
                Dedicated dental care services located in {{ city }}. Providing professional treatments and patient-focused oral health support.
              </p>

              <div class="flex flex-col sm:flex-row items-center justify-center lg:justify-start gap-4 pt-4">
                <UButton
                  to="#contact"
                  size="xl"
                  icon="i-lucide-calendar"
                  class="w-full sm:w-auto bg-(--brand) hover:bg-(--brand-dark) text-white font-medium px-8 py-4 rounded-xl shadow-md transition-all"
                >
                  Book Appointment
                </UButton>
                <UButton
                  :to="`tel:${phone}`"
                  variant="outline"
                  size="xl"
                  icon="i-lucide-phone"
                  class="w-full sm:w-auto border-zinc-300 text-zinc-700 hover:bg-zinc-50 font-medium px-8 py-4 rounded-xl transition-all"
                >
                  Call Now
                </UButton>
              </div>

              <div class="pt-6 flex items-center justify-center lg:justify-start gap-6 text-sm text-zinc-500 border-t border-zinc-200/60">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                  <span>{{ city }}</span>
                </div>
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-stethoscope" class="size-4 text-(--brand)" />
                  <span>{{ category }}</span>
                </div>
              </div>
            </div>

            <!-- Hero Visual / Graphic Card -->
            <div class="lg:col-span-5">
              <div class="bg-white p-8 rounded-3xl shadow-xl border border-zinc-100 relative overflow-hidden">
                <div class="absolute -right-10 -bottom-10 size-40 bg-(--brand-soft) rounded-full blur-2xl opacity-60"></div>
                
                <div class="relative space-y-6">
                  <div class="size-16 rounded-2xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                    <UIcon name="i-lucide-heart-pulse" class="size-8" />
                  </div>

                  <div>
                    <h2 class="text-2xl font-bold text-zinc-900">Patient-First Care</h2>
                    <p class="text-zinc-600 mt-2 text-sm leading-relaxed">
                      Our clinic at {{ address }} is structured to provide reliable, professional dental treatments tailored to your oral health requirements.
                    </p>
                  </div>

                  <div class="space-y-3 pt-2">
                    <div class="flex items-center gap-3 text-sm text-zinc-700">
                      <div class="size-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-check" class="size-4" />
                      </div>
                      <span>Professional clinical environment</span>
                    </div>
                    <div class="flex items-center gap-3 text-sm text-zinc-700">
                      <div class="size-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-check" class="size-4" />
                      </div>
                      <span>Convenient location in {{ city }}</span>
                    </div>
                    <div class="flex items-center gap-3 text-sm text-zinc-700">
                      <div class="size-6 rounded-full bg-emerald-50 text-emerald-600 flex items-center justify-center shrink-0">
                        <UIcon name="i-lucide-check" class="size-4" />
                      </div>
                      <span>Direct phone and in-person consultations</span>
                    </div>
                  </div>

                  <div class="pt-4 border-t border-zinc-100 flex items-center justify-between text-xs text-zinc-500">
                    <span>Direct Enquiries</span>
                    <a :to="`tel:${phone}`" class="font-semibold text-(--brand) hover:underline">{{ phone }}</a>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- About Section -->
      <section id="about" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                About Our Practice
              </div>
              
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Committed to Quality Dental Health in {{ city }}
              </h2>
              
              <p class="text-zinc-600 leading-relaxed">
                {{ title }} operates as a dedicated dental healthcare facility situated at {{ address }}. We focus on maintaining professional standards and delivering attentive care for every patient who visits our clinic.
              </p>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 pt-2">
                <div class="p-4 rounded-xl bg-zinc-50 border border-zinc-100">
                  <div class="font-semibold text-zinc-900 flex items-center gap-2 mb-1">
                    <UIcon name="i-lucide-map-pin" class="size-4 text-(--brand)" />
                    <span>Accessible Location</span>
                  </div>
                  <p class="text-xs text-zinc-500">Easily reachable at {{ address }}.</p>
                </div>
                <div class="p-4 rounded-xl bg-zinc-50 border border-zinc-100">
                  <div class="font-semibold text-zinc-900 flex items-center gap-2 mb-1">
                    <UIcon name="i-lucide-phone-call" class="size-4 text-(--brand)" />
                    <span>Direct Support</span>
                  </div>
                  <p class="text-xs text-zinc-500">Reach out directly via phone for bookings.</p>
                </div>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="bg-zinc-900 text-white p-8 sm:p-10 rounded-3xl relative overflow-hidden shadow-xl">
                <div class="absolute -right-20 -top-20 size-60 bg-(--brand) rounded-full blur-3xl opacity-20"></div>
                <div class="relative space-y-6">
                  <div class="size-12 rounded-xl bg-white/10 flex items-center justify-center text-cyan-400">
                    <UIcon name="i-lucide-clock" class="size-6" />
                  </div>
                  
                  <h3 class="text-2xl font-bold tracking-tight">Clinic Information</h3>
                  
                  <p class="text-zinc-300 text-sm leading-relaxed">
                    Plan your visit or get in touch with our staff for assistance regarding appointments, consultations, and directions.
                  </p>

                  <div class="space-y-4 pt-2 border-t border-zinc-800 text-sm">
                    <div class="flex items-start gap-3">
                      <UIcon name="i-lucide-map-pin" class="size-5 text-cyan-400 shrink-0 mt-0.5" />
                      <div>
                        <span class="block text-zinc-400 text-xs">Address</span>
                        <span class="text-white font-medium">{{ address }}</span>
                      </div>
                    </div>
                    <div class="flex items-start gap-3">
                      <UIcon name="i-lucide-phone" class="size-5 text-cyan-400 shrink-0 mt-0.5" />
                      <div>
                        <span class="block text-zinc-400 text-xs">Phone</span>
                        <a :href="`tel:${phone}`" class="text-white font-medium hover:underline">{{ phone }}</a>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- Services Section -->
      <section id="services" class="py-24 bg-zinc-50 border-y border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-3xl mx-auto space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
              Our Expertise
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Professional Dental Services
            </h2>
            <p class="text-zinc-600">
              Comprehensive dental care provided with professional attention and modern clinical standards.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
            <div class="bg-white p-8 rounded-2xl shadow-xs border border-zinc-200/80 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-stethoscope" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">General Consultation</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Routine dental check-ups, diagnostic examinations, and personalized oral health recommendations.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-zinc-200/80 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-smile" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Preventive Care</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Professional cleanings, plaque removal, and preventive guidance to maintain long-term dental hygiene.
              </p>
            </div>

            <div class="bg-white p-8 rounded-2xl shadow-xs border border-zinc-200/80 space-y-4">
              <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center">
                <UIcon name="i-lucide-shield-plus" class="size-6" />
              </div>
              <h3 class="text-xl font-bold text-zinc-900">Restorative Treatments</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Treatments designed to restore dental functionality and enhance your overall oral health.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Location Section -->
      <section id="location" class="py-24 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
                Visit Us
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Clinic Location & Directions
              </h2>
              <p class="text-zinc-600 leading-relaxed">
                Conveniently located at {{ address }}. Drop by our clinic or call ahead to schedule an appointment.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-zinc-100 text-zinc-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold uppercase tracking-wider text-zinc-400">Address</span>
                    <span class="text-zinc-800 font-medium text-sm">{{ address }}</span>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-zinc-100 text-zinc-700 flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold uppercase tracking-wider text-zinc-400">Phone</span>
                    <a :href="`tel:${phone}`" class="text-zinc-800 font-medium text-sm hover:underline">{{ phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <UButton
                  :to="b?.link || '#'"
                  target="_blank"
                  rel="noopener noreferrer"
                  icon="i-lucide-external-link"
                  size="lg"
                  class="bg-zinc-900 hover:bg-zinc-800 text-white font-medium px-6 py-3 rounded-xl shadow-xs"
                >
                  Open in Google Maps
                </UButton>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="w-full h-[400px] rounded-3xl overflow-hidden shadow-lg border border-zinc-200">
                <iframe
                  :src="`https://maps.google.com/maps?q=${encodeURIComponent(address)}&t=&z=15&ie=UTF8&iwloc=&output=embed`"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen="false"
                  loading="lazy"
                  referrerpolicy="no-referrer"
                  title="Clinic Location Map"
                ></iframe>
              </div>
            </div>

          </div>
        </div>
      </section>

      <!-- FAQ Section -->
      <section id="faq" class="py-24 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center space-y-4 mb-16">
            <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
              Common Questions
            </span>
            <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
              Frequently Asked Questions
            </h2>
            <p class="text-zinc-600">
              Find answers regarding appointments, location, and clinic contact information.
            </p>
          </div>

          <div class="space-y-4">
            <details class="group bg-white p-6 rounded-2xl shadow-xs border border-zinc-200/80">
              <summary class="flex justify-between items-center font-semibold text-zinc-900 cursor-pointer list-none">
                <span>How can I book an appointment at Shah Dental Care Clinic?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                You can easily schedule an appointment by calling us directly at {{ phone }} or by filling out our contact form below.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl shadow-xs border border-zinc-200/80">
              <summary class="flex justify-between items-center font-semibold text-zinc-900 cursor-pointer list-none">
                <span>Where is the clinic located?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                Our clinic is located at {{ address }}. You can find directions or view our location on the map above.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl shadow-xs border border-zinc-200/80">
              <summary class="flex justify-between items-center font-semibold text-zinc-900 cursor-pointer list-none">
                <span>What services are offered at the clinic?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                We provide general dental consultations, preventive care, and restorative treatments tailored to patient needs.
              </p>
            </details>

            <details class="group bg-white p-6 rounded-2xl shadow-xs border border-zinc-200/80">
              <summary class="flex justify-between items-center font-semibold text-zinc-900 cursor-pointer list-none">
                <span>How can I reach the clinic by phone?</span>
                <UIcon name="i-lucide-chevron-down" class="size-5 text-zinc-500 group-open:rotate-180 transition-transform" />
              </summary>
              <p class="mt-4 text-sm text-zinc-600 leading-relaxed">
                You can call our clinic directly at {{ phone }} during operational hours for prompt assistance.
              </p>
            </details>
          </div>
        </div>
      </section>

      <!-- Contact Section -->
      <section id="contact" class="py-24 bg-white border-t border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12">
            
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink) bg-(--brand-soft) px-3 py-1 rounded-full">
                Get In Touch
              </span>
              <h2 class="text-3xl sm:text-4xl font-bold tracking-tight text-zinc-900">
                Contact Our Clinic
              </h2>
              <p class="text-zinc-600 leading-relaxed">
                Reach out to us for appointments, inquiries, or dental care consultations. We are here to help.
              </p>

              <div class="space-y-4 pt-4">
                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="size-6" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold uppercase tracking-wider text-zinc-400">Call Us</span>
                    <a :href="`tel:${phone}`" class="text-zinc-900 font-bold text-lg hover:text-(--brand) transition-colors">{{ phone }}</a>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="size-6" />
                  </div>
                  <div>
                    <span class="block text-xs font-semibold uppercase tracking-wider text-zinc-400">Visit Us</span>
                    <span class="text-zinc-900 font-medium text-base">{{ address }}</span>
                  </div>
                </div>
              </div>
            </div>

            <!-- Contact Form -->
            <div class="lg:col-span-7">
              <div class="bg-zinc-50 p-8 sm:p-10 rounded-3xl border border-zinc-200/80 shadow-sm">
                
                <div v-if="formStatus === 'success'" class="bg-emerald-50 border border-emerald-200 text-emerald-800 p-6 rounded-2xl space-y-3" aria-live="polite">
                  <div class="flex items-center gap-3">
                    <div class="size-8 rounded-full bg-emerald-100 text-emerald-600 flex items-center justify-center">
                      <UIcon name="i-lucide-check" class="size-5" />
                    </div>
                    <h3 class="font-bold text-lg">Email Application Prepared</h3>
                  </div>
                  <p class="text-sm leading-relaxed">
                    Your email app should have opened with your message. If it did not, please contact us directly at <a :href="`tel:${phone}`" class="font-semibold underline">{{ phone }}</a>.
                  </p>
                </div>

                <form v-else @submit.prevent="handleContactSubmit" class="space-y-6">
                  <div>
                    <h3 class="text-xl font-bold text-zinc-900 mb-1">Send Us a Message</h3>
                    <p class="text-xs text-zinc-500">Fill out the form below to prepare an inquiry email.</p>
                  </div>

                  <!-- Honeypot -->
                  <div class="hidden" aria-hidden="true">
                    <label for="website">Website</label>
                    <input type="text" id="website" v-model="formWebsite" tabindex="-1" autocomplete="off" />
                  </div>

                  <div class="space-y-2">
                    <label for="name" class="block text-sm font-medium text-zinc-700">Full Name <span class="text-red-500">*</span></label>
                    <input
                      type="text"
                      id="name"
                      v-model="formName"
                      required
                      maxlength="100"
                      autocomplete="name"
                      placeholder="Enter your full name"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    />
                  </div>

                  <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                    <div class="space-y-2">
                      <label for="email" class="block text-sm font-medium text-zinc-700">Email Address <span class="text-red-500">*</span></label>
                      <input
                        type="email"
                        id="email"
                        v-model="formEmail"
                        required
                        maxlength="254"
                        autocomplete="email"
                        placeholder="name@example.com"
                        class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      />
                    </div>
                    <div class="space-y-2">
                      <label for="phone_input" class="block text-sm font-medium text-zinc-700">Phone Number (Optional)</label>
                      <input
                        type="tel"
                        id="phone_input"
                        v-model="formPhone"
                        maxlength="30"
                        autocomplete="tel"
                        placeholder="+92 ..."
                        class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                      />
                    </div>
                  </div>

                  <div class="space-y-2">
                    <label for="message" class="block text-sm font-medium text-zinc-700">Message <span class="text-red-500">*</span></label>
                    <textarea
                      id="message"
                      v-model="formMessage"
                      required
                      rows="4"
                      maxlength="2000"
                      placeholder="How can we help you with your dental care?"
                      class="w-full px-4 py-3 rounded-xl border border-zinc-300 bg-white text-zinc-900 focus:outline-hidden focus:ring-2 focus:ring-(--brand)"
                    ></textarea>
                  </div>

                  <div class="space-y-3 pt-2">
                    <button
                      type="submit"
                      class="w-full h-12 bg-(--brand) hover:bg-(--brand-dark) text-white font-medium rounded-xl shadow-md transition-all flex items-center justify-center gap-2 cursor-pointer"
                    >
                      <UIcon name="i-lucide-send" class="size-4" />
                      <span>Send Enquiry</span>
                    </button>
                    <p class="text-xs text-zinc-500 text-center">
                      This form opens your email app with your message ready to send.
                    </p>
                  </div>
                </form>

              </div>
            </div>

          </div>
        </div>
      </section>

    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-white pt-16 pb-24 md:pb-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-3 gap-12 pb-12 border-b border-zinc-800">
          
          <div class="space-y-4">
            <div class="flex items-center gap-2 text-xl font-bold tracking-tight text-white">
              <UIcon name="i-lucide-activity" class="size-6 text-cyan-400" />
              <span>{{ title }}</span>
            </div>
            <p class="text-sm text-zinc-400 leading-relaxed">
              Professional dental care services dedicated to patient health and comfort in {{ city }}.
            </p>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold uppercase tracking-wider text-zinc-300">Quick Links</h4>
            <ul class="space-y-2 text-sm text-zinc-400">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#location" class="hover:text-white transition-colors">Location</a></li>
              <li><a href="#faq" class="hover:text-white transition-colors">FAQ</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-4">
            <h4 class="text-sm font-semibold uppercase tracking-wider text-zinc-300">Contact Info</h4>
            <div class="space-y-3 text-sm text-zinc-400">
              <div class="flex items-start gap-2">
                <UIcon name="i-lucide-map-pin" class="size-4 text-cyan-400 shrink-0 mt-1" />
                <span>{{ address }}</span>
              </div>
              <div class="flex items-center gap-2">
                <UIcon name="i-lucide-phone" class="size-4 text-cyan-400 shrink-0" />
                <a :href="`tel:${phone}`" class="hover:text-white transition-colors">{{ phone }}</a>
              </div>
            </div>
          </div>

        </div>

        <div class="pt-8 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>&copy; {{ new Date().getFullYear() }} {{ title }}. All rights reserved.</p>
          <div class="flex items-center gap-6">
            <a href="#about" class="hover:text-zinc-400 transition-colors">Privacy & Terms</a>
          </div>
        </div>
      </div>
    </footer>

    <!-- Mobile Sticky Action Bar -->
    <div class="md:hidden fixed bottom-0 left-0 right-0 z-50 bg-white/95 backdrop-blur-md border-t border-zinc-200 px-4 py-3 pb-[calc(0.75rem+env(safe-area-inset-bottom))] flex items-center gap-3 shadow-lg">
      <UButton
        :to="`tel:${phone}`"
        icon="i-lucide-phone"
        block
        size="lg"
        class="flex-1 bg-(--brand) text-white font-medium py-3 rounded-xl shadow-xs"
      >
        Call Clinic
      </UButton>
      <UButton
        to="#contact"
        icon="i-lucide-calendar"
        block
        size="lg"
        variant="outline"
        class="flex-1 border-zinc-300 text-zinc-800 font-medium py-3 rounded-xl"
      >
        Enquire
      </UButton>
    </div>

  </div>
</template>
