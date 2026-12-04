<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'

definePageMeta({ colorMode: 'light' })

useHead({
  htmlAttrs: {
    lang: 'en',
    class: 'scroll-smooth'
  },
  title: 'Zee J Events | Event management company in Islamabad',
  meta: [
    { name: 'description', content: 'Top-rated event management, wedding planning, and party planning company in Islamabad, Pakistan. 4.8-star rating across 467+ client reviews.' }
  ]
})

useSeoMeta({
  title: 'Zee J Events | Event management company in Islamabad',
  description: 'Top-rated event management, wedding planning, and party planning company in Islamabad, Pakistan. 4.8-star rating across 467+ client reviews.',
  ogTitle: 'Zee J Events | Event management company in Islamabad',
  ogDescription: 'Top-rated event management, wedding planning, and party planning company in Islamabad, Pakistan.',
  ogType: 'website',
  twitterCard: 'summary_large_image',
  twitterTitle: 'Zee J Events | Event management company in Islamabad',
  twitterDescription: 'Top-rated event management, wedding planning, and party planning company in Islamabad, Pakistan.'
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
  title: "Zee J Events",
  categories: [
    "Event management company",
    "Event planner",
    "Party planner",
    "Wedding planner"
  ],
  category: "Event management company",
  address: "Street 85, D-12/2 D 12/1 D-12, Islamabad, 46000, Pakistan",
  complete_address: {
    borough: "D-12/2 D 12/1 D-12",
    street: "Street 85",
    city: "Islamabad",
    postal_code: "46000",
    state: "",
    country: "PK"
  },
  open_hours: {
    Friday: ["Open 24 hours"],
    Monday: ["Open 24 hours"],
    Saturday: ["Open 24 hours"],
    Sunday: ["Open 24 hours"],
    Thursday: ["Open 24 hours"],
    Tuesday: ["Open 24 hours"],
    Wednesday: ["Open 24 hours"]
  },
  timezone: "Asia/Karachi",
  phone: "+92 304 9198575",
  review_count: 467,
  review_rating: 4.8,
  reviews_per_rating: {
    "1": 24,
    "2": 0,
    "3": 1,
    "4": 5,
    "5": 437
  },
  latitude: 33.6942711,
  longitude: 72.94496389999999,
  thumbnail: "https://lh3.googleusercontent.com/grass-cs/AABkmLczlaYyHAxHRZl6yATl899KgzIx6Ef6mj2eaK2uHbL0PYSaC17SLDVmCTn363G0Dlbq0IqrnaLoX1gr6lUjrMMggVMmhzrMWCC1becaEbnCZbdvRinseKZH0s0nAxe2vFj4Xp1WRQ7aNLAd=w408-h544-k-no",
  link: "https://www.google.com/maps/place/Zee+J+Events/data=!4m7!3m6!1s0x38dfbda4a33b4db3:0x4b3944c868a856cc!8m2!3d33.6942711!4d72.9449639!16s%2Fg%2F11h1dsj3f9!19sChIJs007o6S93zgRzFaoaMhEOUs?authuser=0&hl=en&g_ep=EgoyMDI2MTIwMS4wIJJjKgBIAVAD&rclk=1",
  user_reviews: [
    {
      Name: "farheen rashid",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjW4sBYPM6MXHydrPk1s-mFBjVLus3lVJCVu7Bq_VdB3xV2mMbw=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Hi Zeeshan. The event has been great. Everyone just loved the ambiance the food and the arrangements. (Already gave ZJ's numbers as people have asked 😇).\n\nThanks for putting your efforts in making my sister's nikkah event successful.",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLf3sdh2EU2TSOyAHLV33qvK6j-Zcl09KH2NGhSqiLg59Bb_hDw6wbHkgRMRGYmeRP2o-kzoE6WK75Qw2CMu5YCMUVnyoz4PSpLPhJ-iqzsG7ZFCZStIi66FpVlSJiScy6OrLJav=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLeisSXPn3VVzFLNRY5FVzWBFMkz4UQQJW8r3WHPBShKGeqe98vDrey0laoFAfcsioWEkmRNgPsAOveIqf82i-tvCJha_3cnPkei2FfHPQl3dE3HHFGi8bRF0z6o7XDYzeAX1z5QyA=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLexISfChqKdWKrXD7uUAMxANFBBkDxqQ9LOX7h_SojfFGRN6g4vAzYfJx6qKSZ8JDA8xRhuj7TwOUxnEkNW1mJAXAdVme7ICWfJWIqawJQKzXMPq_DGhD2wMUp0O7cvYpN9OdIW=k-no"
      ],
      published_at: "2024-04-17T15:27:20.725207Z"
    },
    {
      Name: "Afrah Khan",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjUmJIAnsht1qYECLXD0FCGCVKM6cDsKLTM1bpoQ49TE4PGu7OutWA=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Choosing Zee J Events was the best decision. From concept to execution, they orchestrated every detail flawlessly. Their creativity, professionalism, and dedication turned our vision into a spectacular reality. Grateful for a stress-free and magical event.",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLddvV8Q1_cvTuxQS4DtVtAWiYZ3UrAqsG_K4xmy4fNldhzL9fotzxQuM6v2O1eYHi-D3dAIwTDC3OaLV-HMI6ozejmSfMnKkZEKGYevABgeqlOrVtgMR2xC25iM9xZCPR--gZBRdQ=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLe9F8LlnSq7eRyv3T0WDL7Qx9rkpASWdWDrktiUzVCNFSkvwS-eLje2bEGJbF_MbAMakY-ZRQXcw04PmG8Rd5wmRUU9GZdWxzBae4MUTstTuy0DZi5WaGmaSPXNL4bS5jn4MnY=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLcx97pPqUsMb_Vhd5ZpsU9udgePHxoQkPP4tWPhgD-1Pgz7JXqvfF0dy5pCN3Xv0Xg6IR0Q_2cbMSBTBe4fDS7Mb7cg0PC3V5LceekAQyBkSmk1i8gqlhvU-1xvL1Mjx2Kt_ReI0A=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfAyOQVqBqdQB6QbWCZYaccjveTVaUqYMNr1tPi06LZVOT2FX5U3D6_AmGW0-MRcE0vXrO61XAfGdkAKPK-_mvu4kLS_On7LgGrmApePRnEFiP1NxIaQxmRm5d1qP8brKGsBLI=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLeIqFaNbLmAGtgwHlqK4eFAml8ZVSy4y9qAlQ2oPpHpFtyMsoQ5gA7YC0PIDG2wDuxlYmm3otfmykzU10BnMD_I4iEUOMiLzeeRlMOa84IFVeAOegupsq55F7zTlko5ynHdleWIaQ=k-no"
      ],
      published_at: "2024-01-22T00:18:23.150983Z"
    },
    {
      Name: "Sidra Mann",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocJJIi_EDXUVS7g6plKnjbSHuOf2agdRSe8KUjQ6cvCJV_iG9w=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Thank you so much for the wonderful decoration for my baby's first birthday. You guys did an amazing job. Everything was perfect and this cocomelon themed decor could not be done any better than this. MR. Shani communicated, coordinated and implemented the theme very professionally as he shared everything with us and the setup was ready before time.The attention to detail is highly commendable and I highly recommend zee j events for people who want a flawless decor for their events.",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLex3H_PbO8Sy0GfLmwcDJqxOzS_nkAqmPueFWMc8NjhWbR1Y7pxUW0eQxNHo7xl--WzT--msurGCOC5lIElYlMBPI0f0b-PiCn5UEmv3ZtqN3OKq_E8OHv0qaL2X_HcgAPV1y0U=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfGOLg9CiGo2bIh_YryARAl9orhVg-kNAhpke4pF6gvmkB4uTXl9o5KoxLpzqcMTiJQjRMF4_irniSYz5ZgVgEoLdx5bCG5v9ZM6N4t4d3d--iGLVm4zOqLtbdu-dl2CWlrZ1CffQ=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLd5PPabmtdMy4aZVGZLCPr020oGDMJVkg90lEVPrMhtOqH3yZhQZ3x6RinDXZG7Qdrce5X998RY66vWiyVbETOFh4Zu7x2xq1Ie-aV7lHMGZ-NCDC-Jqrv77WoazC5YpujAkxI=k-no"
      ],
      published_at: "2023-07-10T06:12:11.161388Z"
    },
    {
      Name: "summaiya shah",
      ProfilePicture: "https://lh3.googleusercontent.com/a/ACg8ocL4NonDir_bZGk9t93NSjzSQryt80uDQomwrrcv9CC9yITDJm4=s120-c-rp-mo-br100",
      Rating: 5,
      Description: "Thankyou zee J events for the the amazing decor of my son’s first birthday. You made our day memorable. I liked the finishing of their work. It was slightly expensive though but everything worked out great",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLfJCuH9lS43KJ8CPtQr9QrJtZcxej7TrrgwFDSxJlatYkNdm3Tvpw9Ctyrz9_VCn_LrqHn5t_VxT1pML-Wp88Irb7KyD5NnqM_I3Tp1ucuJkO2c3Uxhh619TM3uPR0l63QO9F0=k-no",
        "https://lh3.googleusercontent.com/grass-cs/AABkmLc5WvKppXsa_VuzzR6nYimw7kRRBG0oKvgQrtCcE8edZzSsqAGXoA_GVBjUQQ4CFMNnMqzva3y4sYmRsrtuyuABxeXSuFZMe0tIu19ciYJwnPaQCeMI65opCyCdww_B3Avm5UUdmA=k-no"
      ],
      published_at: "2023-12-25T12:00:19.418501Z"
    },
    {
      Name: "Aman karim",
      ProfilePicture: "https://lh3.googleusercontent.com/a-/ALV-UjU9bpHPrKQcbo2Uy3gIDW2BPav9hK7MBxNjK_hPYyP3PCvcvKac=s120-c-rp-mo-ba12-br100",
      Rating: 5,
      Description: "I chose zeejevents for my Nikkah event and they did an amazing job. ❤️ Everyone in my family and my guests, they all loved the event. From food, decor and management everything was so good. The location was just mesmerizing 💕 I still cannot get over my wedding day. It was dreamy. The staff was so helpful and the food was yummy. Thank you to them for making my day memorable. 💕",
      Images: [
        "https://lh3.googleusercontent.com/grass-cs/AABkmLddDbBSd4NaIaCAgkb97oMeJ1-akrFDQQz9mLzk57NRxECB9sRCE9aZ6kwKaewj1yvyU6JHo16HAlcbuRjqIR08qwo3ckf11o7yK9MHonAmoJ6lG8RV_A-1yoPxo_GeiITkKm26A=k-no"
      ],
      published_at: "2024-04-16T19:46:46.333449Z"
    }
  ]
}

const brandStyles = {
  '--brand': '#be123c',
  '--brand-dark': '#9f1239',
  '--brand-soft': '#fff1f2',
  '--brand-ink': '#9f1239'
}

const mobileMenuOpen = ref(false)
const todayDayName = ref<string | null>(null)

onMounted(() => {
  try {
    const formatter = new Intl.DateTimeFormat('en-US', {
      weekday: 'long',
      timeZone: business.timezone
    })
    todayDayName.value = formatter.format(new Date())
  } catch {
    todayDayName.value = null
  }
})

const cleanAddress = computed(() => {
  const parts = [
    business.complete_address.street,
    business.complete_address.borough,
    business.complete_address.city,
    business.complete_address.postal_code
  ].filter(Boolean)
  return parts.join(', ') || business.address
})

const telLink = computed(() => {
  const digits = business.phone.replace(/[^\d+]/g, '')
  return `tel:${digits}`
})

const directionsUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps/dir/?api=1&destination=${business.latitude},${business.longitude}`
  }
  return `https://www.google.com/maps/search/?api=1&query=${encodeURIComponent(cleanAddress.value)}`
})

const mapEmbedUrl = computed(() => {
  if (business.latitude && business.longitude) {
    return `https://www.google.com/maps?q=${business.latitude},${business.longitude}&output=embed`
  }
  return `https://www.google.com/maps?q=${encodeURIComponent(cleanAddress.value)}&output=embed`
})

const galleryImages = computed(() => {
  const imgs: { url: string; alt: string }[] = []
  if (business.thumbnail) {
    imgs.push({ url: business.thumbnail, alt: `${business.title} – Event management setup` })
  }
  business.user_reviews.forEach((review) => {
    if (review.Images) {
      review.Images.forEach((img) => {
        imgs.push({
          url: img,
          alt: `Event photo shared by ${review.Name} in a Google review`
        })
      })
    }
  })
  // Deduplicate and limit to 9
  const unique = Array.from(new Set(imgs.map(i => i.url)))
    .map(url => imgs.find(i => i.url === url)!)
  return unique.slice(0, 9)
})

const ratingPercentages = computed(() => {
  const total = business.review_count || 1
  const per = business.reviews_per_rating
  return {
    5: Math.round(((per['5'] || 0) / total) * 100),
    4: Math.round(((per['4'] || 0) / total) * 100),
    3: Math.round(((per['3'] || 0) / total) * 100),
    2: Math.round(((per['2'] || 0) / total) * 100),
    1: Math.round(((per['1'] || 0) / total) * 100)
  }
})

const expandedReviews = ref<Record<number, boolean>>({})
function toggleReview(index: number) {
  expandedReviews.value[index] = !expandedReviews.value[index]
}

function formatDate(iso: string) {
  try {
    const d = new Date(iso)
    return d.toLocaleDateString('en-US', { month: 'long', year: 'numeric' })
  } catch {
    return ''
  }
}

const handleImageError = (e: Event) => {
  const target = e.target as HTMLElement
  const container = target.closest('.image-container') || target.parentElement
  if (container) {
    container.style.display = 'none'
  } else {
    target.style.display = 'none'
  }
}
</script>

<template>
  <div :style="brandStyles" class="min-h-screen bg-white text-zinc-900 font-sans antialiased selection:bg-(--brand-soft) selection:text-(--brand-ink)">
    <a href="#main-content" class="sr-only focus:not-sr-only focus:absolute focus:z-50 focus:p-4 focus:bg-white focus:text-zinc-900">
      Skip to content
    </a>

    <!-- Header -->
    <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-zinc-100">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-20 flex items-center justify-between">
        <a href="#" class="text-xl font-serif font-bold tracking-tight text-zinc-900 hover:text-(--brand) transition-colors">
          {{ business.title }}
        </a>

        <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-zinc-600">
          <a href="#about" class="hover:text-zinc-900 transition-colors">About</a>
          <a href="#services" class="hover:text-zinc-900 transition-colors">Services</a>
          <a href="#gallery" class="hover:text-zinc-900 transition-colors">Gallery</a>
          <a href="#reviews" class="hover:text-zinc-900 transition-colors">Reviews</a>
          <a href="#hours" class="hover:text-zinc-900 transition-colors">Hours</a>
          <a href="#contact" class="hover:text-zinc-900 transition-colors">Contact</a>
        </nav>

        <div class="hidden md:flex items-center gap-4">
          <a
            :href="telLink"
            class="inline-flex items-center gap-2 px-4 py-2 text-sm font-medium rounded-full bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand) outline-hidden"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call Now</span>
          </a>
        </div>

        <button
          type="button"
          class="md:hidden p-2 text-zinc-600 hover:text-zinc-900 focus-visible:ring-2 focus-visible:ring-(--brand) outline-hidden rounded-lg"
          aria-label="Toggle mobile menu"
          :aria-expanded="mobileMenuOpen"
          aria-controls="mobile-menu"
          @click="mobileMenuOpen = !mobileMenuOpen"
        >
          <UIcon :name="mobileMenuOpen ? 'i-lucide-x' : 'i-lucide-menu'" class="size-6" />
        </button>
      </div>

      <!-- Mobile menu -->
      <div
        v-if="mobileMenuOpen"
        id="mobile-menu"
        class="md:hidden border-b border-zinc-100 bg-white px-4 pt-2 pb-6 space-y-3"
      >
        <a
          href="#about"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900"
          @click="mobileMenuOpen = false"
        >About</a>
        <a
          href="#services"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900"
          @click="mobileMenuOpen = false"
        >Services</a>
        <a
          href="#gallery"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900"
          @click="mobileMenuOpen = false"
        >Gallery</a>
        <a
          href="#reviews"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900"
          @click="mobileMenuOpen = false"
        >Reviews</a>
        <a
          href="#hours"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900"
          @click="mobileMenuOpen = false"
        >Hours</a>
        <a
          href="#contact"
          class="block py-2 text-base font-medium text-zinc-700 hover:text-zinc-900"
          @click="mobileMenuOpen = false"
        >Contact</a>
        <div class="pt-2">
          <a
            :href="telLink"
            class="w-full flex items-center justify-center gap-2 px-4 py-3 text-sm font-medium rounded-lg bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors"
            @click="mobileMenuOpen = false"
          >
            <UIcon name="i-lucide-phone" class="size-4" />
            <span>Call Now</span>
          </a>
        </div>
      </div>
    </header>

    <main id="main-content">
      <!-- Hero -->
      <section class="relative pt-16 pb-24 lg:pt-24 lg:pb-32 overflow-hidden bg-zinc-50 border-b border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-8 items-center">
            <div class="lg:col-span-7 space-y-6">
              <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-(--brand-soft) text-(--brand-ink) text-xs font-semibold uppercase tracking-wider">
                <UIcon name="i-lucide-star" class="size-3.5 fill-current" />
                <span>{{ business.review_rating }} rating across {{ business.review_count }} reviews</span>
              </div>
              <h1 class="text-4xl sm:text-5xl lg:text-6xl font-serif font-bold tracking-tight text-zinc-900 text-balance">
                {{ business.title }}
              </h1>
              <p class="text-lg text-zinc-600 max-w-xl text-pretty leading-relaxed">
                Premier {{ business.category.toLowerCase() }} in {{ business.complete_address.city }}, specializing in unforgettable weddings, parties, and bespoke celebrations crafted with meticulous care and flawless execution.
              </p>
              <div class="flex flex-wrap items-center gap-4 pt-2">
                <a
                  :href="telLink"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 text-sm font-medium rounded-xl bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-(--brand) outline-hidden"
                >
                  <UIcon name="i-lucide-phone" class="size-4" />
                  <span>Call {{ business.phone }}</span>
                </a>
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center justify-center gap-2 px-6 py-3.5 text-sm font-medium rounded-xl bg-white text-zinc-700 border border-zinc-200 hover:bg-zinc-50 hover:text-zinc-900 transition-colors focus-visible:ring-2 focus-visible:ring-offset-2 focus-visible:ring-zinc-900 outline-hidden"
                >
                  <UIcon name="i-lucide-map-pin" class="size-4 text-zinc-400" />
                  <span>Get Directions</span>
                </a>
              </div>
              <div class="pt-4 flex items-center gap-6 text-xs text-zinc-500">
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-clock" class="size-4 text-zinc-400" />
                  <span>Open 24 Hours</span>
                </div>
                <div class="flex items-center gap-1.5">
                  <UIcon name="i-lucide-map-pin" class="size-4 text-zinc-400" />
                  <span>{{ business.complete_address.borough }}, {{ business.complete_address.city }}</span>
                </div>
              </div>
            </div>

            <div v-if="business.thumbnail" class="lg:col-span-5 image-container">
              <div class="relative mx-auto max-w-md lg:max-w-none rounded-2xl overflow-hidden shadow-xl bg-white border border-zinc-200 aspect-[4/5]">
                <img
                  :src="business.thumbnail"
                  :alt="`${business.title} – ${business.category}`"
                  width="408"
                  height="544"
                  fetchpriority="high"
                  decoding="async"
                  class="w-full h-full object-cover"
                  @error="handleImageError"
                />
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Highlights Strip -->
      <section class="border-b border-zinc-100 bg-white py-6">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-2 md:grid-cols-4 gap-6 text-center">
            <div class="space-y-1 p-3">
              <p class="text-2xl lg:text-3xl font-serif font-bold text-zinc-900">{{ business.review_rating }} / 5.0</p>
              <p class="text-xs text-zinc-500 uppercase tracking-wider font-medium">Google Rating</p>
            </div>
            <div class="space-y-1 p-3">
              <p class="text-2xl lg:text-3xl font-serif font-bold text-zinc-900">{{ business.review_count }}+</p>
              <p class="text-xs text-zinc-500 uppercase tracking-wider font-medium">Verified Reviews</p>
            </div>
            <div class="space-y-1 p-3">
              <p class="text-2xl lg:text-3xl font-serif font-bold text-zinc-900">24/7</p>
              <p class="text-xs text-zinc-500 uppercase tracking-wider font-medium">Availability</p>
            </div>
            <div class="space-y-1 p-3">
              <p class="text-2xl lg:text-3xl font-serif font-bold text-zinc-900">{{ business.complete_address.city }}</p>
              <p class="text-xs text-zinc-500 uppercase tracking-wider font-medium">Islamabad Base</p>
            </div>
          </div>
        </div>
      </section>

      <!-- About -->
      <section id="about" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-6 space-y-6">
              <div class="inline-flex items-center gap-2 text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">
                About Our Company
              </div>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight text-zinc-900">
                Orchestrating every detail flawlessly for your most special occasions.
              </h2>
              <p class="text-zinc-600 leading-relaxed text-base">
                Based in {{ business.complete_address.borough }}, {{ business.complete_address.city }}, {{ business.title }} is a highly trusted {{ business.category.toLowerCase() }} dedicated to transforming your vision into spectacular reality. From concept to execution, clients praise our creative decor, meticulous attention to detail, and stress-free management.
              </p>
              <p class="text-zinc-600 leading-relaxed text-base">
                Whether you are planning an intimate Nikkah, a grand wedding celebration, or a bespoke themed birthday party, our experienced team ensures exceptional ambiance, exquisite arrangements, and unforgettable memories.
              </p>
              <div class="pt-2">
                <a
                  :href="telLink"
                  class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) hover:text-(--brand-dark)"
                >
                  <span>Discuss your upcoming event</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-6 grid grid-cols-2 gap-4">
              <div class="space-y-4 pt-8">
                <div class="bg-zinc-50 p-6 rounded-2xl border border-zinc-100">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-4">
                    <UIcon name="i-lucide-star" class="size-5" />
                  </div>
                  <h3 class="font-serif font-bold text-zinc-900 mb-1">Flawless Decor</h3>
                  <p class="text-sm text-zinc-600">Immaculate themes and immersive ambiance customized for every unique celebration.</p>
                </div>
              </div>
              <div class="space-y-4">
                <div class="bg-zinc-50 p-6 rounded-2xl border border-zinc-100">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-4">
                    <UIcon name="i-lucide-clock" class="size-5" />
                  </div>
                  <h3 class="font-serif font-bold text-zinc-900 mb-1">Stress-Free Mgmt</h3>
                  <p class="text-sm text-zinc-600">Punctual setups and dedicated coordination so you can enjoy your special day.</p>
                </div>
                <div class="bg-zinc-50 p-6 rounded-2xl border border-zinc-100">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-4">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <h3 class="font-serif font-bold text-zinc-900 mb-1">Reliable Support</h3>
                  <p class="text-sm text-zinc-600">Always accessible and responsive round-the-clock for all your planning needs.</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Services & Categories -->
      <section id="services" class="py-20 lg:py-28 bg-zinc-50 border-y border-zinc-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight text-zinc-900">
              Our Professional Specializations
            </h2>
            <p class="text-zinc-600">
              Comprehensive event planning services tailored to deliver spectacular results across Islamabad.
            </p>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div
              v-for="(cat, idx) in business.categories"
              :key="idx"
              class="bg-white p-8 rounded-2xl border border-zinc-200/80 shadow-xs hover:border-zinc-300 transition-all flex flex-col justify-between"
            >
              <div>
                <div class="size-12 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center mb-6 font-serif font-bold text-lg">
                  0{{ idx + 1 }}
                </div>
                <h3 class="text-xl font-serif font-bold text-zinc-900 mb-2">{{ cat }}</h3>
                <p class="text-sm text-zinc-600">
                  Expertly managed {{ cat.toLowerCase() }} services in {{ business.complete_address.city }} backed by top-tier client ratings.
                </p>
              </div>
              <div class="pt-6 mt-6 border-t border-zinc-100 flex items-center justify-between">
                <span class="text-xs font-medium text-zinc-500 uppercase">Verified Service</span>
                <a :href="telLink" class="text-sm font-semibold text-(--brand-ink) hover:underline inline-flex items-center gap-1">
                  Enquire <UIcon name="i-lucide-arrow-right" class="size-3.5" />
                </a>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Gallery -->
      <section v-if="galleryImages.length > 0" id="gallery" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight text-zinc-900">
              Event Gallery & Moments
            </h2>
            <p class="text-zinc-600">
              Real photos shared by guests and clients on Google from our recent events and setups.
            </p>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
            <div
              v-for="(img, idx) in galleryImages"
              :key="idx"
              class="image-container relative rounded-2xl overflow-hidden shadow-sm border border-zinc-200 aspect-[4/3] bg-zinc-100 group"
            >
              <img
                :src="img.url"
                :alt="img.alt"
                width="600"
                height="450"
                loading="lazy"
                decoding="async"
                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500"
                @error="handleImageError"
              />
            </div>
          </div>
        </div>
      </section>

      <!-- Why Choose Us -->
      <section class="py-20 lg:py-28 bg-zinc-900 text-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 lg:gap-16 items-center">
            <div class="lg:col-span-5 space-y-6">
              <span class="text-xs font-semibold uppercase tracking-wider text-rose-400">Client-Trusted Excellence</span>
              <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight text-white">
                Why families and couples choose Zee J Events
              </h2>
              <p class="text-zinc-400 leading-relaxed">
                Backed by 467+ glowing reviews, our commitment to transparent communication, timely setups, and stunning aesthetics makes us a leading choice in Islamabad.
              </p>
              <div>
                <a
                  :href="telLink"
                  class="inline-flex items-center gap-2 px-6 py-3.5 text-sm font-medium rounded-xl bg-white text-zinc-900 hover:bg-zinc-100 transition-colors"
                >
                  <UIcon name="i-lucide-phone" class="size-4 text-(--brand)" />
                  <span>Plan Your Event Today</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 sm:grid-cols-2 gap-6">
              <div class="bg-zinc-800/80 p-6 rounded-2xl border border-zinc-700/50">
                <div class="size-10 rounded-xl bg-rose-500/10 text-rose-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-star" class="size-5" />
                </div>
                <h3 class="font-serif font-bold text-white mb-2">Flawless Execution</h3>
                <p class="text-sm text-zinc-400 italic">"From concept to execution, they orchestrated every detail flawlessly." — Reviewer</p>
              </div>
              <div class="bg-zinc-800/80 p-6 rounded-2xl border border-zinc-700/50">
                <div class="size-10 rounded-xl bg-rose-500/10 text-rose-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-clock" class="size-5" />
                </div>
                <h3 class="font-serif font-bold text-white mb-2">Before-Time Setup</h3>
                <p class="text-sm text-zinc-400 italic">"The setup was ready before time. The attention to detail is highly commendable." — Reviewer</p>
              </div>
              <div class="bg-zinc-800/80 p-6 rounded-2xl border border-zinc-700/50">
                <div class="size-10 rounded-xl bg-rose-500/10 text-rose-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-map-pin" class="size-5" />
                </div>
                <h3 class="font-serif font-bold text-white mb-2">Mesmerizing Ambiance</h3>
                <p class="text-sm text-zinc-400 italic">"Everyone just loved the ambiance, the food, and the arrangements." — Reviewer</p>
              </div>
              <div class="bg-zinc-800/80 p-6 rounded-2xl border border-zinc-700/50">
                <div class="size-10 rounded-xl bg-rose-500/10 text-rose-400 flex items-center justify-center mb-4">
                  <UIcon name="i-lucide-phone" class="size-5" />
                </div>
                <h3 class="font-serif font-bold text-white mb-2">Professional Care</h3>
                <p class="text-sm text-zinc-400 italic">"Coordinated and implemented the theme very professionally." — Reviewer</p>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Reviews -->
      <section id="reviews" class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-start mb-16">
            <div class="lg:col-span-5 space-y-4">
              <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight text-zinc-900">
                Client Testimonials & Google Ratings
              </h2>
              <p class="text-zinc-600">
                Read genuine feedback from families and clients who trusted us with their special milestones.
              </p>
              <div class="pt-4 flex items-center gap-4">
                <div class="text-4xl font-serif font-bold text-zinc-900">{{ business.review_rating }}</div>
                <div>
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in 5" :key="i" name="i-lucide-star" class="size-4 fill-current" />
                  </div>
                  <p class="text-xs text-zinc-500 mt-1">Based on {{ business.review_count }} Google reviews</p>
                </div>
              </div>

              <!-- Rating breakdown bars -->
              <div class="space-y-2 pt-4 max-w-sm">
                <div v-for="(pct, stars) in ratingPercentages" :key="stars" class="flex items-center gap-3 text-xs text-zinc-600">
                  <span class="w-3">{{ stars }}</span>
                  <UIcon name="i-lucide-star" class="size-3 text-amber-500 fill-current" />
                  <div class="flex-1 h-2 bg-zinc-100 rounded-full overflow-hidden">
                    <div class="h-full bg-amber-500 rounded-full" :style="{ width: `${pct}%` }"></div>
                  </div>
                  <span class="w-9 text-right text-zinc-400">{{ pct }}%</span>
                </div>
              </div>

              <div class="pt-4">
                <a
                  :href="business.link"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 text-sm font-semibold text-(--brand-ink) hover:underline"
                >
                  <span>Read all reviews on Google</span>
                  <UIcon name="i-lucide-arrow-right" class="size-4" />
                </a>
              </div>
            </div>

            <div class="lg:col-span-7 grid grid-cols-1 gap-6">
              <div
                v-for="(review, index) in business.user_reviews"
                :key="index"
                class="bg-zinc-50 p-6 sm:p-8 rounded-2xl border border-zinc-200/80 space-y-4"
              >
                <div class="flex items-center justify-between">
                  <div class="flex items-center gap-3">
                    <img
                      v-if="review.ProfilePicture"
                      :src="review.ProfilePicture"
                      :alt="review.Name"
                      width="40"
                      height="40"
                      loading="lazy"
                      decoding="async"
                      class="size-10 rounded-full object-cover bg-zinc-200"
                      @error="handleImageError"
                    />
                    <div v-else class="size-10 rounded-full bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center font-bold text-sm">
                      {{ review.Name.charAt(0).toUpperCase() }}
                    </div>
                    <div>
                      <h3 class="font-serif font-bold text-zinc-900 text-sm sm:text-base">{{ review.Name }}</h3>
                      <p class="text-xs text-zinc-400">{{ formatDate(review.published_at) }}</p>
                    </div>
                  </div>
                  <div class="flex items-center gap-1 text-amber-500">
                    <UIcon v-for="i in review.Rating" :key="i" name="i-lucide-star" class="size-3.5 fill-current" />
                  </div>
                </div>

                <p
                  class="text-zinc-700 text-sm leading-relaxed whitespace-pre-line"
                  :class="{ 'line-clamp-3': !expandedReviews[index] }"
                >
                  "{{ review.Description }}"
                </p>

                <div v-if="review.Description.length > 200">
                  <button
                    type="button"
                    class="text-xs font-semibold text-(--brand-ink) hover:underline focus-visible:outline-hidden"
                    @click="toggleReview(index)"
                  >
                    {{ expandedReviews[index] ? 'Show less' : 'Read more' }}
                  </button>
                </div>

                <!-- Review thumbnails -->
                <div v-if="review.Images && review.Images.length > 0" class="flex flex-wrap gap-2 pt-2">
                  <div
                    v-for="(imgUrl, imgIdx) in review.Images"
                    :key="imgIdx"
                    class="image-container size-16 rounded-lg overflow-hidden bg-zinc-200 border border-zinc-200"
                  >
                    <img
                      :src="imgUrl"
                      :alt="`Review photo by ${review.Name}`"
                      width="64"
                      height="64"
                      loading="lazy"
                      decoding="async"
                      class="w-full h-full object-cover"
                      @error="handleImageError"
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Opening Hours -->
      <section id="hours" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="max-w-2xl mx-auto text-center space-y-4 mb-16">
            <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight text-zinc-900">
              Opening Hours
            </h2>
            <p class="text-zinc-600">
              We are available around the clock to support your event planning and execution.
            </p>
          </div>

          <div class="bg-white rounded-2xl border border-zinc-200 shadow-xs overflow-hidden divide-y divide-zinc-100">
            <div
              v-for="(ranges, day) in business.open_hours"
              :key="day"
              class="flex items-center justify-between px-6 py-4 text-sm"
              :class="{ 'bg-(--brand-soft)/50 font-semibold text-(--brand-ink)': todayDayName === day }"
            >
              <div class="flex items-center gap-2">
                <span class="font-medium text-zinc-900">{{ day }}</span>
                <span v-if="todayDayName === day" class="text-[10px] uppercase font-bold tracking-wider px-2 py-0.5 rounded-full bg-(--brand) text-white">Today</span>
              </div>
              <div class="text-zinc-600">
                <span v-for="(range, rIdx) in ranges" :key="rIdx">{{ range }}</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Visit Us -->
      <section class="py-20 lg:py-28 bg-white">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
          <div class="grid grid-cols-1 lg:grid-cols-12 gap-12 items-center">
            <div class="lg:col-span-5 space-y-6">
              <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight text-zinc-900">
                Visit Our Office
              </h2>
              <p class="text-zinc-600">
                Located conveniently in Islamabad. Drop by or get directions directly to our office location.
              </p>

              <div class="space-y-4 pt-2">
                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-map-pin" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-serif font-bold text-zinc-900 mb-0.5">Address</h3>
                    <p class="text-sm text-zinc-600">{{ cleanAddress }}</p>
                  </div>
                </div>

                <div class="flex items-start gap-3">
                  <div class="size-10 rounded-xl bg-(--brand-soft) text-(--brand-ink) flex items-center justify-center shrink-0 mt-0.5">
                    <UIcon name="i-lucide-phone" class="size-5" />
                  </div>
                  <div>
                    <h3 class="font-serif font-bold text-zinc-900 mb-0.5">Phone</h3>
                    <a :href="telLink" class="text-sm text-(--brand-ink) hover:underline">{{ business.phone }}</a>
                  </div>
                </div>
              </div>

              <div class="pt-4">
                <a
                  :href="directionsUrl"
                  target="_blank"
                  rel="noopener noreferrer"
                  class="inline-flex items-center gap-2 px-6 py-3.5 text-sm font-medium rounded-xl bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-xs"
                >
                  <UIcon name="i-lucide-map-pin" class="size-4" />
                  <span>Get Directions on Google Maps</span>
                </a>
              </div>
            </div>

            <div class="lg:col-span-7">
              <div class="rounded-2xl overflow-hidden border border-zinc-200 shadow-sm h-[400px] bg-zinc-100">
                <iframe
                  :src="mapEmbedUrl"
                  width="100%"
                  height="100%"
                  style="border:0;"
                  allowfullscreen
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade"
                  :title="`Map showing ${business.title}`"
                  class="w-full h-full"
                ></iframe>
              </div>
            </div>
          </div>
        </div>
      </section>

      <!-- Contact CTA -->
      <section id="contact" class="py-20 lg:py-28 bg-zinc-50 border-t border-zinc-100">
        <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 text-center space-y-6">
          <span class="text-xs font-semibold uppercase tracking-wider text-(--brand-ink)">Get in Touch</span>
          <h2 class="text-3xl sm:text-4xl font-serif font-bold tracking-tight text-zinc-900">
            Ready to plan your dream event?
          </h2>
          <p class="text-zinc-600 max-w-xl mx-auto">
            Contact us today to discuss your vision, check availability, and let our expert planners bring your celebration to life.
          </p>
          <div class="flex flex-wrap items-center justify-center gap-4 pt-4">
            <a
              :href="telLink"
              class="inline-flex items-center gap-2 px-8 py-4 text-base font-medium rounded-xl bg-(--brand) text-white hover:bg-(--brand-dark) transition-colors shadow-sm"
            >
              <UIcon name="i-lucide-phone" class="size-5" />
              <span>Call {{ business.phone }}</span>
            </a>
            <a
              :href="business.link"
              target="_blank"
              rel="noopener noreferrer"
              class="inline-flex items-center gap-2 px-8 py-4 text-base font-medium rounded-xl bg-white text-zinc-700 border border-zinc-200 hover:bg-zinc-50 transition-colors"
            >
              <UIcon name="i-lucide-globe" class="size-5 text-zinc-400" />
              <span>View Google Listing</span>
            </a>
          </div>
        </div>
      </section>
    </main>

    <!-- Footer -->
    <footer class="bg-zinc-900 text-zinc-400 py-16 border-t border-zinc-800">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 md:grid-cols-4 gap-10 mb-12">
          <div class="md:col-span-2 space-y-4">
            <h3 class="text-xl font-serif font-bold text-white">{{ business.title }}</h3>
            <p class="text-sm text-zinc-400 max-w-sm">
              Top-rated event management and wedding planning company in Islamabad, Pakistan. Delivering flawless decor, exquisite ambiance, and memorable celebrations.
            </p>
            <div class="pt-2 flex items-center gap-4 text-sm">
              <a :href="telLink" class="text-white hover:text-rose-400 transition-colors">{{ business.phone }}</a>
            </div>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-white">Quick Links</h4>
            <ul class="space-y-2 text-sm">
              <li><a href="#about" class="hover:text-white transition-colors">About</a></li>
              <li><a href="#services" class="hover:text-white transition-colors">Services</a></li>
              <li><a href="#gallery" class="hover:text-white transition-colors">Gallery</a></li>
              <li><a href="#reviews" class="hover:text-white transition-colors">Reviews</a></li>
              <li><a href="#hours" class="hover:text-white transition-colors">Hours</a></li>
              <li><a href="#contact" class="hover:text-white transition-colors">Contact</a></li>
            </ul>
          </div>

          <div class="space-y-3">
            <h4 class="text-xs font-semibold uppercase tracking-wider text-white">Location & Hours</h4>
            <p class="text-sm text-zinc-400">{{ cleanAddress }}</p>
            <p class="text-sm text-zinc-400">Open 24 Hours, 7 days a week.</p>
            <div class="pt-2">
              <a
                :href="business.link"
                target="_blank"
                rel="noopener noreferrer"
                class="text-xs font-semibold text-rose-400 hover:underline inline-flex items-center gap-1"
              >
                View on Google Maps <UIcon name="i-lucide-arrow-right" class="size-3" />
              </a>
            </div>
          </div>
        </div>

        <div class="pt-8 border-t border-zinc-800 flex flex-col sm:flex-row items-center justify-between text-xs text-zinc-500 gap-4">
          <p>© {{ new Date().getFullYear() }} {{ business.title }}. All rights reserved.</p>
          <p>Photos and reviews sourced from public Google Maps listings.</p>
        </div>
      </div>
    </footer>
  </div>
</template>
