<template>
  <div
    class="min-h-screen bg-gray-50 text-gray-900
           dark:bg-gray-950 dark:text-white"
  >

    <!-- Navigation -->
    <nav
      class="fixed top-0 z-50 w-full border-b
             border-gray-200/50 bg-white/80
             backdrop-blur-lg
             dark:border-gray-800/50
             dark:bg-gray-950/80"
    >
      <div
        class="mx-auto flex max-w-6xl items-center
               justify-between px-6 py-4"
      >

        <!-- Logo -->
        <a
          href="#home"
          class="text-2xl font-bold"
        >
          My<span class="text-blue-600">Portfolio</span>
        </a>

        <!-- Navigation Links -->
        <div class="hidden items-center gap-6 md:flex">
          <a href="#home" class="hover:text-blue-600">
            Home
          </a>

          <a href="#about" class="hover:text-blue-600">
            About
          </a>

          <a href="#skills" class="hover:text-blue-600">
            Skills
          </a>

          <a href="#projects" class="hover:text-blue-600">
            Projects
          </a>

          <a href="#education" class="hover:text-blue-600">
            Education
          </a>

          <a href="#experience" class="hover:text-blue-600">
            Experience
          </a>

          <a href="#contact" class="hover:text-blue-600">
            Contact
          </a>

          <!-- Theme Toggle -->
          <ThemeToggle />
        </div>

        <!-- Mobile Menu Button -->
        <button
          @click="toggleMobileMenu"
          class="block md:hidden p-2 rounded-lg hover:bg-gray-100 dark:hover:bg-gray-800"
        >
          <svg class="h-6 w-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path v-if="!mobileMenuOpen" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
            <path v-else stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/>
          </svg>
        </button>

      </div>

      <!-- Mobile Menu -->
      <div
        v-show="mobileMenuOpen"
        class="md:hidden border-t border-gray-200/50 bg-white/80 backdrop-blur-lg dark:border-gray-800/50 dark:bg-gray-950/80"
      >
        <div class="flex flex-col space-y-3 px-6 py-4">
          <a href="#home" class="hover:text-blue-600" @click="closeMobileMenu">Home</a>
          <a href="#about" class="hover:text-blue-600" @click="closeMobileMenu">About</a>
          <a href="#skills" class="hover:text-blue-600" @click="closeMobileMenu">Skills</a>
          <a href="#projects" class="hover:text-blue-600" @click="closeMobileMenu">Projects</a>
          <a href="#education" class="hover:text-blue-600" @click="closeMobileMenu">Education</a>
          <a href="#experience" class="hover:text-blue-600" @click="closeMobileMenu">Experience</a>
          <a href="#contact" class="hover:text-blue-600" @click="closeMobileMenu">Contact</a>

          <div class="pt-2 border-t border-gray-200/50 dark:border-gray-800/50">
            <ThemeToggle />
          </div>
        </div>
      </div>

    </nav>

    <!-- Sections -->
    <main>
      <Hero />
      <About />
      <Skills />
      <Projects />
      <Education />
      <Experience />
      <Contact />
    </main>

  </div>
</template>

<script setup>
import { ref } from 'vue'
import Hero from './components/Hero.vue'
import About from './components/About.vue'
import Skills from './components/Skills.vue'
import Projects from './components/Projects.vue'
import Education from './components/Education.vue'
import Experience from './components/Experience.vue'
import Contact from './components/Contact.vue'
import ThemeToggle from './components/ThemeToggle.vue'

// Mobile menu state
const mobileMenuOpen = ref(false)

// Mobile menu toggle
const toggleMobileMenu = () => {
  mobileMenuOpen.value = !mobileMenuOpen.value
}

const closeMobileMenu = () => {
  mobileMenuOpen.value = false
}
</script>