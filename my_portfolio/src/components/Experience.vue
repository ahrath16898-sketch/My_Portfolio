<template>
    <section id="experience" class="bg-gray-100 px-6 py-24 dark:bg-gray-900">
      <div class="mx-auto max-w-4xl">
        <h2 class="text-center text-4xl font-bold">
          My <span class="text-blue-600">Experience</span>
        </h2>
  
        <div class="mt-12 space-y-6">
          <div
            v-for="exp in experiences"
            :key="exp.company"
            class="rounded-2xl bg-white p-6 shadow-lg dark:bg-gray-800"
          >
            <div class="flex flex-wrap items-start justify-between">
              <div>
                <h3 class="text-xl font-bold">{{ exp.position }}</h3>
                <p class="text-blue-600">{{ exp.company }}</p>
              </div>
              <span class="text-sm text-gray-500 dark:text-gray-400">
                {{ exp.period }}
              </span>
            </div>
            <p class="mt-3 text-gray-600 dark:text-gray-400">
              {{ exp.description }}
            </p>
          </div>
        </div>
      </div>
    </section>
  </template>
  
  <script setup>
  const experiences = [
    {
      position: 'Junior Web Developer (Intern)',
      company: 'Tech Company',
      period: '2025 - 2026',
      description: 'Built websites using Vue.js and Tailwind CSS. Worked on frontend development and collaborated with the design team.'
    },
    {
      position: 'IT Support (Part-time)',
      company: 'University IT Department',
      period: '2024 - 2025',
      description: 'Provided technical support to students and staff. Helped with troubleshooting hardware and software issues.'
    }
  ]
  </script>