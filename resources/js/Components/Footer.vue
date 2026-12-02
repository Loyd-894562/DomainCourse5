<template>
  <!-- Quote above the footer -->
  <div class="bg-gradient-to-r from-blue-900 via-blue-800 to-blue-900 text-white py-10 px-4 text-center">
    <p class="text-2xl md:text-3xl font-semibold italic tracking-wide drop-shadow-sm">
      "Where Only the Best is Good Enough"
    </p>
  </div>

  <footer class="bg-gradient-to-r from-blue-950 via-blue-900 to-blue-950 text-white mt-4 relative overflow-hidden min-h-[400px]">
    <!-- Background Image (animated subtle zoom) with lower opacity -->
    <div
      class="absolute inset-0 bg-cover bg-center bg-no-repeat z-0 footer-bg-animate opacity-40"
      style="background-image: url('/images/SHS.jpg');"
    ></div>

    <!-- Blue gradient overlay on top of image (darker) -->
    <div class="absolute inset-0 bg-gradient-to-br from-blue-950/80 via-blue-900/70 to-indigo-950/80 z-10"></div>

    <!-- Secondary overlay gradient for depth -->
    <div class="absolute inset-0 bg-gradient-to-tr from-blue-900/30 via-transparent to-indigo-900/30 z-10"></div>

    <!-- Animated Particles -->
    <div class="absolute inset-0 z-10 pointer-events-none">
      <span class="particle particle-1"></span>
      <span class="particle particle-2"></span>
      <span class="particle particle-3"></span>
      <span class="particle particle-4"></span>
      <span class="particle particle-5"></span>
      <span class="particle particle-6"></span>
    </div>

    <div class="max-w-7xl mx-auto px-6 py-12 relative z-10">
      <div class="footer-columns grid grid-cols-1 gap-8 md:grid-cols-2 lg:grid-cols-5">
        <!-- Logo & Tagline -->
        <div class="min-w-0 flex flex-col items-center pt-2 text-center sm:pt-3 md:pt-4">
          <div
            class="w-16 h-16 sm:w-20 sm:h-20 md:w-24 md:h-24 lg:w-28 lg:h-28 rounded-full overflow-hidden shadow-2xl mb-3 sm:mb-3 md:mb-4 ring-4 ring-white/20 hover:ring-white/40 transition-all duration-300 hover:scale-105"
          >
            <a href="/">
<img src="/images/MDC Logo.png" alt="Logo" class="w-full h-full object-cover filter brightness(0) invert(1)" loading="lazy" />
            </a>
          </div>

          <div class="flex max-w-full flex-col items-center justify-center gap-3">
            <!-- ✅ BIGGER TEXT HERE -->
            <h3 class="old-english max-w-full break-words text-base font-extrabold tracking-wide sm:text-lg md:text-xl lg:text-2xl">
              Mater Dei College
            </h3>

            <p class="max-w-full break-words text-[11px] text-white/90 sm:text-sm md:text-xs lg:text-sm">
              "Home of the Excellent Achievers"
            </p>
          </div>
        </div>

        <!-- Primary site navigation: always visible, without JavaScript menus. -->
        <nav class="min-w-0" aria-label="Explore Mater Dei College">
          <h4 class="text-lg font-bold mb-5">Explore MDC</h4>
          <ul class="space-y-3 text-sm">
            <li><a href="/" class="footer-nav-link group"><span class="footer-nav-indicator"></span>Home</a></li>
            <li><a href="/about" class="footer-nav-link group"><span class="footer-nav-indicator"></span>About MDC</a></li>
            <li><a href="/admission" class="footer-nav-link group"><span class="footer-nav-indicator"></span>Enrollment and Admissions</a></li>
            <li><a href="/admission/programs-offered" class="footer-nav-link group"><span class="footer-nav-indicator"></span>Programs Offered</a></li>
            <li><a href="/academics" class="footer-nav-link group"><span class="footer-nav-indicator"></span>Academics</a></li>
            <li><a href="/studentservices" class="footer-nav-link group"><span class="footer-nav-indicator"></span>Student Services</a></li>
            <li><a href="/about/calendar-of-activities" class="footer-nav-link group"><span class="footer-nav-indicator"></span>Calendar of Activities</a></li>
            <li><a href="/news-list" class="footer-nav-link group"><span class="footer-nav-indicator"></span>News and Events</a></li>
            <li><a href="/careers-list" class="footer-nav-link group"><span class="footer-nav-indicator"></span>Career Openings</a></li>
          </ul>
        </nav>

        <!-- Contact Info -->
        <div id="footer-contact" class="min-w-0">
          <h4 class="text-lg font-bold mb-5 flex items-center">
            <!-- ✅ REMOVED YELLOW BAR -->
            Contact Us
          </h4>
          <ul class="space-y-4 text-sm">
            <li class="group flex min-w-0 items-start space-x-3">
              <div
class="w-10 h-10 bg-white/20 border-2 border-white/40 backdrop-blur-sm flex items-center justify-center rounded-lg shadow-lg group-hover:shadow-white/50 transition-all duration-300 group-hover:scale-110"
              >
                <svg class="w-5 h-5 text-white" fill="currentColor" viewBox="0 0 24 24">
                  <path
                    d="M6.62 10.79c1.44 2.83 3.76 5.15 6.59 6.59l2.2-2.2c.27-.27.67-.36 1.02-.24 1.12.37 2.33.57 3.57.57.55 0 1 .45 1 1V20c0 .55-.45 1-1 1-9.39 0-17-7.61-17-17 0-.55.45-1 1-1h3.5c.55 0 1 .45 1 1 0 1.25.2 2.45.57 3.57.11.35.03.74-.25 1.02l-2.2 2.2z"
                  />
                </svg>
              </div>
              <span class="min-w-0 text-white/90 transition group-hover:text-white"> (038) 512-2200 </span>
            </li>

            <li>
              <a
                href="mailto:mdc1983tub@gmail.com"
                class="group flex min-w-0 items-start space-x-3 text-white/90 transition-all duration-300 hover:text-yellow-400"
              >
                <div
class="w-10 h-10 bg-white/20 border-2 border-white/40 backdrop-blur-sm flex items-center justify-center rounded-lg shadow-lg group-hover:shadow-white/50 transition-all duration-300 group-hover:scale-110"
                >
                  <svg class="w-5 h-5 text-white" fill="currentColor" viewBox="0 0 24 24">
                    <path d="M20 4H4c-1.1 0-1.99.9-1.99 2L2 18c0 1.1.9 2 2 2h16c1.1 0 2-.9 2-2V6c0-1.1-.9-2-2-2zm0 4l-8 5-8-5V6l8 5 8-5v2z" />
                  </svg>
                </div>
                <span class="min-w-0 break-words group-hover:underline">mdc1983tub@gmail.com</span>
              </a>
            </li>

            <li>
              <a
                href="https://maps.app.goo.gl/X429pwWuckmof9Mb8"
                target="_blank"
                class="group flex min-w-0 items-start space-x-3 text-white/90 transition-all duration-300 hover:text-blue-300"
              >
                <div
class="w-10 h-10 bg-white/20 border-2 border-white/40 backdrop-blur-sm flex items-center justify-center rounded-lg shadow-lg flex-shrink-0 group-hover:shadow-white/50 transition-all duration-300 group-hover:scale-110"
                >
                  <svg class="w-5 h-5 text-white" fill="currentColor" viewBox="0 0 24 24">
                    <path
                      d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5S10.62 6.5 12 6.5s2.5 1.12 2.5 2.5S13.38 11.5 12 11.5z"
                    />
                  </svg>
                </div>
                <span class="min-w-0 break-words group-hover:underline">
                  Central Nautical Highway, Cabulijan, Tubigon, Bohol<br />
                  Philippines, 6329
                </span>
              </a>
            </li>
          </ul>
        </div>

        <!-- Quick Links -->
        <div class="min-w-0">
          <h4 class="text-lg font-bold mb-5 flex items-center">
            <!-- ✅ REMOVED YELLOW BAR -->
Quick Links
        
          </h4>
          <ul class="space-y-3 text-sm">
            <li>
              <a href="/" class="text-white/90 transition duration-300 flex items-center hover:text-yellow-400 hover:translate-x-1 group">
                <span class="w-0 h-0.5 bg-yellow-400 group-hover:w-4 transition-all duration-300 mr-0 group-hover:mr-2"></span>Home
              </a>
            </li>
            <li>
              <a href="/alumni" class="text-white/90 transition duration-300 flex items-center hover:text-yellow-400 hover:translate-x-1 group">
                <span class="w-0 h-0.5 bg-yellow-400 group-hover:w-4 transition-all duration-300 mr-0 group-hover:mr-2"></span>Alumni
              </a>
            </li>
            <li>
              <a
                href="/about/calendar-of-activities"
                class="text-white/90 transition duration-300 flex items-center hover:text-yellow-400 hover:translate-x-1 group"
              >
                <span class="w-0 h-0.5 bg-yellow-400 group-hover:w-4 transition-all duration-300 mr-0 group-hover:mr-2"></span>Calendar of Activities
              </a>
            </li>
            <li>
              <a href="/admission/enrollment" class="text-white/90 transition duration-300 flex items-center hover:text-yellow-400 hover:translate-x-1 group">
                <span class="w-0 h-0.5 bg-yellow-400 group-hover:w-4 transition-all duration-300 mr-0 group-hover:mr-2"></span>Enrollment
              </a>
            </li>
            <li>
              <a
                href="/admission/programs-offered"
                class="text-white/90 transition duration-300 flex items-center hover:text-yellow-400 hover:translate-x-1 group"
              >
                <span class="w-0 h-0.5 bg-yellow-400 group-hover:w-4 transition-all duration-300 mr-0 group-hover:mr-2"></span>Programs Offered
              </a>
            </li>
            <li>
              <a
                href="/admission/college-registrar"
                class="text-white/90 transition duration-300 flex items-center hover:text-yellow-400 hover:translate-x-1 group"
              >
                <span class="w-0 h-0.5 bg-yellow-400 group-hover:w-4 transition-all duration-300 mr-0 group-hover:mr-2"></span>College Registrar
              </a>
            </li>
            <li>
              <a
                href="/admission/payment-options"
                class="text-white/90 transition duration-300 flex items-center hover:text-yellow-400 hover:translate-x-1 group"
              >
                <span class="w-0 h-0.5 bg-yellow-400 group-hover:w-4 transition-all duration-300 mr-0 group-hover:mr-2"></span>Payment Options
              </a>
            </li>
            <li>
              <a href="/news-list" class="text-white/90 transition duration-300 flex items-center hover:text-yellow-400 hover:translate-x-1 group">
                <span class="w-0 h-0.5 bg-yellow-400 group-hover:w-4 transition-all duration-300 mr-0 group-hover:mr-2"></span>News and Events
              </a>
            </li>
            
          </ul>
        </div>

        <!-- Portal Access & Job Opportunities -->
        <div class="min-w-0">
       

          <h4 class="text-lg font-bold mb-5 flex items-center">
            <!-- ✅ REMOVED YELLOW BAR -->
            Job Opportunities
          </h4>
          <ul class="space-y-3 text-sm">
            <li>
              <a href="/careers-list" class="text-white/90 transition duration-300 flex items-center hover:text-yellow-400 hover:translate-x-1 group">
                <span class="w-0 h-0.5 bg-yellow-400 group-hover:w-4 transition-all duration-300 mr-0 group-hover:mr-2"></span>Career Openings
              </a>
            </li>
            <li class="pt-2">
              <h4 class="mb-5 mt-3 flex items-center text-lg font-bold">Get in Touch</h4>
              <button type="button" class="w-full text-left text-sm text-white/90 transition duration-300 flex items-center hover:text-yellow-400 hover:translate-x-1 group focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-yellow-400">
                <span class="w-0 h-0.5 bg-yellow-400 group-hover:w-4 transition-all duration-300 mr-0 group-hover:mr-2"></span>Contact Us
              </button>
            </li>
          </ul>
        </div>
      </div>

      

      <!-- Footer Bottom -->
      <div class="mt-12 pt-8 border-t border-white/20 flex flex-col md:flex-row justify-between items-center text-sm text-white/80 space-y-4 md:space-y-0">
        <p class="flex items-center space-x-2">
        &copy; {{ new Date().getFullYear() }} Mater Dei College. All rights reserved.
        </p>
        <div class="flex items-center space-x-4">
          <a href="#" @click.prevent="showPrivacy = true" class="hover:text-yellow-400 transition-colors duration-300 hover:underline">Privacy Policy</a>
          <span class="text-white/40">|</span>
          <a href="#" @click.prevent="showTerms = true" class="hover:text-yellow-400 transition-colors duration-300 hover:underline">Terms of Service</a>
        </div>
      </div>

    </div>
</footer>
</template>

<script setup>
import { ref } from 'vue'

const showPrivacy = ref(false)
const showTerms = ref(false)

const openPrivacyFromTerms = () => {
  showTerms.value = false
  showPrivacy.value = true
}
</script>

<style scoped>
/* ✅ Background slow zoom/pan */
.footer-bg-animate {
  animation: footerKenBurns 22s ease-in-out infinite alternate;
  transform-origin: center;
}

.footer-nav-link {
  @apply flex min-w-0 items-center break-words text-white/90 transition duration-300 hover:translate-x-1 hover:text-yellow-400 focus:outline-none focus:ring-2 focus:ring-yellow-300 focus:ring-offset-2 focus:ring-offset-blue-950;
}

@media (min-width: 1024px) {
  .footer-columns {
    grid-template-columns: repeat(5, minmax(0, 1fr));
  }
}

.footer-nav-indicator {
  @apply mr-0 h-0.5 w-0 shrink-0 bg-yellow-400 transition-all duration-300;
}

.group:hover .footer-nav-indicator,
.group:focus-visible .footer-nav-indicator {
  @apply mr-2 w-4;
}

/* ✅ Particles */
.particle {
  position: absolute;
  display: block;
  border-radius: 9999px;
  background: rgba(255, 255, 255, 0.95);
  filter: drop-shadow(0 0 10px rgba(255, 255, 255, 0.35));
  opacity: 0.32;
}

.particle-1 { width: 6px; height: 6px; left: 12%; top: 25%; animation: floatA 6s ease-in-out infinite; }
.particle-2 { width: 3px; height: 3px; left: 78%; top: 18%; animation: floatB 7.5s ease-in-out infinite; }
.particle-3 { width: 4px; height: 4px; left: 62%; top: 65%; animation: floatC 8.2s ease-in-out infinite; }
.particle-4 { width: 2px; height: 2px; left: 35%; top: 70%; animation: floatB 6.8s ease-in-out infinite; }
.particle-5 { width: 5px; height: 5px; left: 88%; top: 58%; animation: floatA 9s ease-in-out infinite; }
.particle-6 { width: 2.5px; height: 2.5px; left: 18%; top: 78%; animation: floatC 7.2s ease-in-out infinite; }

@keyframes footerKenBurns {
  0%   { transform: scale(1) translate3d(0, 0, 0); }
  100% { transform: scale(1.08) translate3d(-1.5%, 1.5%, 0); }
}

@keyframes floatA {
  0%   { transform: translate3d(0, 0, 0); opacity: 0.25; }
  50%  { transform: translate3d(10px, -14px, 0); opacity: 0.5; }
  100% { transform: translate3d(-8px, 10px, 0); opacity: 0.3; }
}
@keyframes floatB {
  0%   { transform: translate3d(0, 0, 0); opacity: 0.22; }
  50%  { transform: translate3d(-14px, -10px, 0); opacity: 0.48; }
  100% { transform: translate3d(8px, 12px, 0); opacity: 0.28; }
}
@keyframes floatC {
  0%   { transform: translate3d(0, 0, 0); opacity: 0.25; }
  50%  { transform: translate3d(12px, 10px, 0); opacity: 0.52; }
  100% { transform: translate3d(-10px, -12px, 0); opacity: 0.3; }
}

/* ✅ Accessibility */
@media (prefers-reduced-motion: reduce) {
  .footer-bg-animate,
  .particle-1, .particle-2, .particle-3, .particle-4, .particle-5, .particle-6 {
    animation: none !important;
  }
}
</style>
