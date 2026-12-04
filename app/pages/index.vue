<script setup lang="ts">
definePageMeta({ colorMode: 'light' })

useSeoMeta({
  title: 'Jilliani Light & Decor | Event Management Company in Islamabad',
  description: 'Jilliani Light & Decor offers event planning, catering, interior decoration, and lighting consulting in Barakahu, Islamabad. Rated 4.8 on Google.',
  ogTitle: 'Jilliani Light & Decor | Event Management Company in Islamabad',
  ogDescription: 'Event planning, catering, interior decoration, and lighting consulting in Barakahu, Islamabad.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Jilliani Light & Decor | Event Management Company in Islamabad',
  twitterDescription: 'Event planning, catering, interior decoration, and lighting consulting in Barakahu, Islamabad.'
})

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  }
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

const business = {
  title: 'Jilliani Light & Decor',
  category: 'Event management company',
  categories: [
    'Event management company',
    'Caterer',
    'Event planner',
    'Interior Decorator',
    'Lighting consultant',
    'Wedding planner'
  ],
  address: 'Jilliani twon, near Korang Road, Barakahu, Islamabad, 44000, Pakistan',
  complete_address: {
    borough: 'Barakahu',
    street: 'Jilliani twon, near Korang Road',
    city: 'Islamabad',
    postal_code: '44000',
    state: '',
    country: 'PK'
  },
  phone: '+92 325 8300516',
  web_site: '',
  review_count: 9,
  review_rating: 4.8,
  reviews_per_rating: {
    '1': 0,
    '2': 0,
    '3': 1,
    '4': 0,
    '5': 8
  },
  latitude: 33.733443099999995,
  longitude: 73.1709939,
  thumbnail: 'https://lh3.googleusercontent.com/grass-cs/AABkmLddHd9Ub9tfQhwAbT-GpSNwI-eZBGLUwRpYJGEQUfe6WE8hRRTPToB33OYcMhMzDbuqRerU0RmhTl0Liy56DYWoTJkR_GKysiMDEbQMKYjU1L4n-ofMxxdLoP8rNmlgD2QlYnRF1dkWr1A=w1200-k-no',
  timezone: 'Asia/Karachi',
  open_hours: {
    Monday: ['Open 24 hours'],
    Tuesday: ['Open 24 hours'],
    Wednesday: ['Open 24 hours'],
    Thursday: ['Open 24 hours'],
    Friday: ['Open 24 hours'],
    Saturday: ['Open 24 hours'],
    Sunday: ['Open 24 hours']
  },
  user_reviews: [
    {
      Name: 'Sohail Abbasi',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocKU1RvU9xVtt-fmDdPdV3f5u43bQeSc56d7OEjOnhVIdFLuzIE=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Good work by Jillani caterings & food\nKeep it up boys 💪\nImprove day by day with passion honesty and dedication 🌹',
      Images: null,
      published_at: '2026-05-02T18:59:32.67067Z'
    },
    {
      Name: 'Faisal Arfaat Khan',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjWp2NfJ5aTzN1eiRFkMSVqCH8WOcYfGdJNF3hivQZfxkNoOdXEAsg=s120-c-rp-mo-ba12-br100',
      Rating: 3,
      Description: "I don't know",
      Images: null,
      published_at: '2026-09-30T09:03:28.863097Z'
    },
    {
      Name: 'Muhammad Umair',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUyIqo3JjeLvm6gKfY1kHTPbjOCjkxMqTPG74pQYdo6d4KNjvLt=s120-c-rp-mo-ba12-br100',
      Rating: 5,
      Description: 'Beautiful palace',
      Images: null,
      published_at: '2026-04-07T11:58:36.952179Z'
    },
    {
      Name: 'Hasnain Mehmood',
      ProfilePicture: 'https://lh3.googleusercontent.com/a-/ALV-UjUfTpK6M9BFoH5hMcnO8oR-bEdMEG8Ea5Hk0EGdgAp-XBdWgYgf=s120-c-rp-mo-br100',
      Rating: 5,
      Description: 'Wonderful',
      Images: null,
      published_at: '2026-05-05T15:04:52.318688Z'
    },
    {
      Name: 'doctor rajpoot',
      ProfilePicture: 'https://lh3.googleusercontent.com/a/ACg8ocIbnUCTO7iUqyGnutKVsSNGRwRfX4enK0gjvq9sHdWs998LPw=s120-c-rp-mo-br100',
      Rating: 5,
      Description: '',
      Images: [
        'https://lh3.googleusercontent.com/grass-cs/AABkmLdmINIzPngEFWZDB_X4ZodckyL6C1XnDTFpFAERhoisU4PSMqhHLeX0BLgsUB48l0RQK2GPwqfmEVyLUbtJH0RJu3apTTYkIU8CnOc5EW9FTFLnSt5txA7KFdEILpdX--Md7FpDNfghcpE=k-no'
      ],
      published_at: '2026-05-14T10:34:04.346764Z'
    }
  ]
}

const themeStyles = {
  '--brand': '#d97706',
  '--brand-dark': '#b45309',
  '--brand-soft': '#fef3c7',
  '--brand-ink': '#92400e'
}

const mobileMenuOpen = ref(false)
const todayDayName = ref<string | null>(null)
const imageLoaded = ref(true)

onMounted(() => {
  try {
    todayDayName.value = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone
    }).format(new Date())
  } catch {
    todayDayName.value = null
  }
})

const cleanAddress = computed(() => {
  const parts = business.complete_address
  const chunks = [parts.street, parts.borough, parts.city, parts.postal_code].filter(Boolean)
  if (chunks.length > 0) return chunks.join(', ')
  return business.address.replace(/\|/g, '').trim()
})

const telLink = computed(() => {
  const digits = business.phone.replace(/[^\+\d]/g, '')
  return `tel:${digits}`
})

const directionsLink = computed(() => {
  return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
})

const mapEmbedSrc = computed(() => {
  return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
})

const ratingPercentages = computed(() => {
  const total = business.review_count || 1
  const counts = business.reviews_per_rating
  return {
    5: Math.round(((counts['5'] || 0) / total) * 100),
    4: Math.round(((counts['4'] || 0) / total) * 100),
    3: Math.round(((counts['3'] || 0) / total) * 100),
    2: Math.round(((counts['2'] || 0) / total) * 100),
    1: Math.round(((counts['1'] || 0) / total) * 100)
  }
})

const galleryImages = computed(() => {
  const list: { url: string; alt: string }[] = []
  if (business.thumbnail) {
    list.push({ url: business.thumbnail, alt: `${business.title} – Event Management` })
  }
  business.user_reviews.forEach((r) => {
    if (r.Images) {
      r.Images.forEach((imgUrl) => {
        list.push({ url: imgUrl, alt: `Photo shared by ${r.Name} in a Google review` })
      })
    }
  })
  return list
})

const validReviews = computed(() => {
  return business.user_reviews.filter((r) => r.Description && r.Description.trim().length > 0)
})

function formatReviewDate(iso: string) {
  try {
    const d = new Date(iso)
    return new Intl.DateTimeFormat('en-US', { month: 'long', year: 'numeric' }).format(d)
  } catch {
    return ''
  }
}

function handleImageError() {
  imageLoaded.value = false
}

const navLinks = [
  { name: 'About', href: '#about' },
  { name: 'Services', href: '#services' },
  { name: 'Reviews', href: '#reviews' },
  { name: 'Hours', href: '#hours' },
  { name: 'Visit Us', href: '#contact' }
]

useSchemaOrg([
  defineLocalBusiness({
    name: business.title,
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
  <div :style="themeStyles" class="min-h-screen bg-white text-zinc-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-zinc-900">
      Skip to main content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-200">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-bold tracking-tight text-zinc-900 flex items-center gap-2">
          <span class="w-3 h-3 rounded-full bg-(--brand)" aria-hidden="true"></span>
          {{ business.title }}
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a v-for="link in navLinks" :key="link.href" :href="link.href" class="hover:text-zinc-900 transition-colors">
            {{ link.name }}
          </a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a :href="telLink" class="inline-flex items-center justify-center px-4 py-2 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg transition-colors shadow-xs">
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" aria-hidden="true" />
            Call Now
          </a>
        </div>

        <button
          type="button"
          class="md:hidden p-2 rounded-lg text-zinc-600 hover:text-zinc-900 hover:bg-zinc-100"
          aria-label="Toggle menu"
          :aria-expanded="mobileMenuOpen"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="w-6 h-6" />
        </button>
      </div>

      <!-- Mobile Menu -->
      <div v-if="mobileMenuOpen" class="md:hidden border-b border-zinc-200 bg-white px-4 pt-2 pb-6 space-y-3">
        <a
          v-for="link in navLinks"
          :key="link.href"
          :href="link.href"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-(--brand)"
          @click="mobileMenuOpen = false"
        >
          {{ link.name }}
        </a>
        <div class="pt-2">
          <a
            :href="telLink"
            class="w-full inline-flex items-center justify-center px-4 py-3 text-sm font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-lg shadow-xs"
          >
            <UIcon name="i-lucide-phone" class="w-4 h-4 mr-2" aria-hidden="true" />
            Call Now
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative overflow-hidden pt-16 pb-20 lg:pt-24 lg:pb-32 bg-zinc-50 border-b border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold tracking-wide uppercase">
                <UIcon name="i-lucide-star" class="w-3.5 h-3.5 fill-current" aria-hidden="true" />
                {{ business.review_rating }} Rating · {{ business.review_count }} Google Reviews
              </div>

              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold tracking-tight text-zinc-900 text-balance">
                {{ business.title }}
              </h1>

              <p class="text-lg text-zinc-600 max-w-2xl text-pretty leading-relaxed">
                Professional event planning, catering, interior decoration, and lighting consulting based in {{ business.complete_address.borough || 'Islamabad' }}. Delivering exceptional experiences with passion, honesty, and dedication.
              </p>

              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center px-6 py-3 text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl transition-colors shadow-sm"
                >
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" aria-hidden="true" />
                  Call {{ business.phone }}
                </a>

                <a
                  :href="directionsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3 text-base font-medium text-zinc-700 bg-white hover:bg-zinc-100 border border-zinc-300 rounded-xl transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-zinc-500" aria-hidden="true" />
                  Get Directions
                </a>
              </div>

              <div class="flex items-center gap-6 pt-4 text-sm text-zinc-500">
                <div class="flex items-center gap-2">
                  <UIcon name="i-lucide-map-pin" class="w-4 h-4 text-zinc-400" aria-hidden="true" />
                  <span>{{ cleanAddress }}</span>
                </div>
              </div>
            </div>

            <div class="lg:col-span-5">
              <div v-if="imageLoaded && business.thumbnail" class="relative rounded-2xl overflow-hidden shadow-xl bg-white border border-zinc-200 aspect-4/3">
                <img
                  :src="business.thumbnail"
                  :alt="`${business.title} – ${business.category}`"
                  class="w-full h-full object-cover"
                  loading="eager"
                  fetchpriority="high"
                  decoding="async"
                  referrerpolicy="no-referrer"
                  @error="handleImageError"
                />
              </div>
              <div v-else class="rounded-2xl p-8 bg-white border border-zinc-200 shadow-sm text-center space-y-4">
                <div class="w-16 h-16 mx-auto rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center">
                  <UIcon name="i-lucide-sparkles" class="w-8 h-8" aria-hidden="true" />
                </div>
                <h3 class="text-xl font-semibold text-zinc-900">Event Excellence</h3>
                <p class="text-sm text-zinc-600">Specialized event management, decoration, and lighting services tailored to your occasion.</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-b border-zinc-200 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center md:text-left">
            <div class="space-y-1">
              <span class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Google Rating</span>
              <div class="flex items-center justify-center md:justify-start gap-1 text-lg font-bold text-zinc-900">
                <UIcon name="i-lucide-star" class="w-5 h-5 text-amber-500 fill-current" aria-hidden="true" />
                <span>{{ business.review_rating }} / 5.0</span>
                <span class="text-xs font-normal text-zinc-500">({{ business.review_count }} reviews)</span>
              </div>
            </div>

            <div class="space-y-1">
              <span class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Primary Specialty</span>
              <p class="text-lg font-bold text-zinc-900 truncate">{{ business.category }}</p>
            </div>

            <div class="space-y-1">
              <span class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Location</span>
              <p class="text-lg font-bold text-zinc-900 truncate">{{ business.complete_address.borough || 'Islamabad' }}</p>
            </div>

            <div class="space-y-1">
              <span class="text-xs font-semibold uppercase tracking-wider text-zinc-400">Hours Status</span>
              <p class="text-lg font-bold text-zinc-900">Open 24 Hours Daily</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-3xl mx-auto text-center space-y-4">
            <h2 class="text-3xl font-bold tracking-tight text-zinc-900 sm:text-4xl">About Jilliani Light & Decor</h2>
            <p class="text-lg text-zinc-600 leading-relaxed text-pretty">
              Based near Korang Road in Barakahu, Islamabad, Jilliani Light & Decor provides comprehensive event management, catering, event planning, interior decoration, and professional lighting consulting. Customers appreciate our dedication, passion, and consistent improvement in every project we undertake.
            </p>
          </div>
        </div>
      </section>

      <!-- Services & Offerings -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 border-y border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <h2 class="text-3xl font-bold tracking-tight text-zinc-900 sm:text-4xl">Our Services & Expertise</h2>
            <p class="text-zinc-600">Covering all aspects of high-end event execution and decoration in Islamabad.</p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(cat, idx) in business.categories" :key="idx" class="p-8 rounded-2xl bg-white border border-zinc-200 shadow-xs space-y-3">
              <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold">
                {{ idx + 1 }}
              </div>
              <h3 class="text-xl font-semibold text-zinc-900">{{ cat }}</h3>
              <p class="text-sm text-zinc-600 leading-relaxed">
                Professional {{ cat.toLowerCase() }} services tailored to your personal or corporate celebration requirements.
              </p>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length > 0" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center max-w-2xl mx-auto mb-16 space-y-3">
            <h2 class="text-3xl font-bold tracking-tight text-zinc-900 sm:text-4xl">Photos Shared by Guests</h2>
            <p class="text-zinc-600">A glimpse of our work and venue setup shared by recent clients and visitors.</p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div v-for="(img, idx) in galleryImages" :key="idx" class="rounded-2xl overflow-hidden shadow-sm border border-zinc-200 aspect-4/3 bg-zinc-100">
              <img
                :src="img.url"
                :alt="img.alt"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
                loading="lazy"
                decoding="async"
                referrerpolicy="no-referrer"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            <div class="lg:col-span-5 space-y-6">
              <h2 class="text-3xl font-bold tracking-tight text-zinc-900 sm:text-4xl">Client Reviews</h2>
              <p class="text-zinc-600">Read what our clients say about our catering, decoration, and event services.</p>

              <div class="p-6 rounded-2xl bg-white border border-zinc-200 shadow-sm space-y-4">
                <div class="flex items-center gap-4">
                  <span class="text-4xl font-extrabold text-zinc-900">{{ business.review_rating }}</span>
                  <div>
                    <div class="flex items-center text-amber-500">
                      <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="w-5 h-5 fill-current" aria-hidden="true" />
                    </div>
                    <span class="text-sm text-zinc-500">Based on {{ business.review_count }} Google reviews</span>
                  </div>
                </div>

                <div class="space-y-2 pt-2 border-t border-zinc-100">
                  <div v-for="(pct, stars) in ratingPercentages" :key="stars" class="flex items-center gap-3 text-sm">
                    <span class="w-8 font-medium text-zinc-600">{{ stars }} star</span>
                    <div class="flex-1 h-2 bg-zinc-100 rounded-full overflow-hidden">
                      <div class="h-full bg-amber-500 rounded-full" :style="{ width: `${pct}%` }"></div>
                    </div>
                    <span class="w-10 text-right text-zinc-400 text-xs">{{ pct }}%</span>
                  </div>
                </div>
              </div>
            </div>

            <div class="lg:col-span-7 space-y-6">
              <div v-for="(review, idx) in validReviews" :key="idx" class="p-6 rounded-2xl bg-white border border-zinc-200 shadow-xs space-y-4">
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <UAvatar :src="review.ProfilePicture" :alt="review.Name" size="md" />
                    <div>
                      <h4 class="font-semibold text-zinc-900">{{ review.Name }}</h4>
                      <span class="text-xs text-zinc-400">{{ formatReviewDate(review.published_at) }}</span>
                    </div>
                  </div>
                  <div class="flex items-center text-amber-500">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="w-4 h-4 fill-current" aria-hidden="true" />
                  </div>
                </div>

                <p class="text-zinc-700 whitespace-pre-line leading-relaxed text-sm">
                  {{ review.Description }}
                </p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 lg:py-28 bg-white border-t border-zinc-200">
        <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="text-center mb-12 space-y-3">
            <h2 class="text-3xl font-bold tracking-tight text-zinc-900 sm:text-4xl">Opening Hours</h2>
            <p class="text-zinc-600">We are available around the clock to serve your event needs.</p>
          </div>

          <div class="rounded-2xl border border-zinc-200 bg-white shadow-sm overflow-hidden">
            <div
              v-for="(hoursList, dayName) in business.open_hours"
              :key="dayName"
              class="flex items-center justify-between px-6 py-4 border-b border-zinc-100 last:border-none text-sm"
              :class="{ 'bg-(--brand-soft)/50 font-semibold': todayDayName === dayName }"
            >
              <span class="text-zinc-900 flex items-center gap-2">
                {{ dayName }}
                <span v-if="todayDayName === dayName" class="text-xs px-2 py-0.5 rounded-full bg-(--brand) text-white font-normal">Today</span>
              </span>
              <span class="text-zinc-600">{{ hoursList.join(', ') }}</span>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us & Contact -->
      <section id="contact" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-200">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-6 space-y-6">
              <h2 class="text-3xl font-bold tracking-tight text-zinc-900 sm:text-4xl">Visit & Contact Us</h2>
              <p class="text-zinc-600 leading-relaxed">
                Reach out to discuss your upcoming event, wedding stage decoration, catering, or lighting consultation.
              </p>

              <div class="space-y-4">
                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-map-pin" class="w-5 h-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Address</h3>
                    <p class="text-sm text-zinc-600">{{ cleanAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-4">
                  <div class="w-10 h-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0">
                    <UIcon name="i-lucide-phone" class="w-5 h-5" aria-hidden="true" />
                  </div>
                  <div>
                    <h3 class="font-semibold text-zinc-900">Phone</h3>
                    <a :href="telLink" class="text-sm text-(--brand-ink) hover:underline font-medium">{{ business.phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4 flex flex-wrap gap-4">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center px-6 py-3 text-base font-medium text-white bg-(--brand) hover:bg-(--brand-dark) rounded-xl transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-phone" class="w-5 h-5 mr-2" aria-hidden="true" />
                  Call Now
                </a>
                <a
                  :href="directionsLink"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center px-6 py-3 text-base font-medium text-zinc-700 bg-white hover:bg-zinc-100 border border-zinc-300 rounded-xl transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-map-pin" class="w-5 h-5 mr-2 text-zinc-500" aria-hidden="true" />
                  Get Directions
                </a>
              </div>
            </div>

            <div class="lg:col-span-6">
              <div class="rounded-2xl overflow-hidden shadow-xl border border-zinc-200 bg-white aspect-4/3">
                <iframe
                  :src="mapEmbedSrc"
                  class="w-full h-full border-0"
                  loading="lazy"
                  title="Map showing Jilliani Light & Decor"
                  referrerpolicy="no-referrer-when-downgrade"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-white border-t border-zinc-200 py-12">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 space-y-8">
        <div class="flex flex-col md:flex-row items-center justify-between gap-6">
          <div class="text-center md:text-left space-y-1">
            <span class="text-lg font-bold text-zinc-900">{{ business.title }}</span>
            <p class="text-sm text-zinc-500">Event management company in {{ business.complete_address.borough || 'Islamabad' }}</p>
          </div>

          <div class="flex flex-wrap items-center justify-center gap-6 text-sm font-medium text-zinc-600">
            <a v-for="link in navLinks" :key="link.href" :href="link.href" class="hover:text-zinc-900 transition-colors">
              {{ link.name }}
            </a>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-100 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-zinc-400">
          <p>&copy; {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <a :href="business.link" target="_blank" rel="noopener noreferrer" class="hover:text-zinc-600 transition-colors">
            View on Google Maps
          </a>
        </div>
      </div>
    </footer>
  </div>
</template>
