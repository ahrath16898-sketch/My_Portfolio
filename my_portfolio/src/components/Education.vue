<template>
    <section
      id="education"
      class="bg-gray-100 px-6 py-24 dark:bg-gray-900"
    >
      <div class="mx-auto max-w-4xl">
        <h2 class="text-center text-4xl font-bold">
          <span class="text-blue-600">Education</span>
        </h2>
  
        <div class="relative mt-12 border-l-2 border-blue-600 pl-8">
          <div
            v-for="item in education"
            :key="item.year"
            class="relative mb-10"
          >
            <div
              class="absolute -left-[41px] h-5 w-5
                     rounded-full bg-blue-600"
            ></div>
  
            <span class="text-blue-600">
              {{ item.year }}
            </span>
  
            <h3 class="mt-2 text-xl font-bold">
              {{ item.title }}
            </h3>
  
            <p class="mt-2 text-gray-600 dark:text-gray-400">
              {{ item.description }}
            </p>
          </div>
        </div>
      </div>
    </section>
  </template>
  
  <script setup>
  const education = [
    {
      year: '2026',
      title: 'Information Technology',
      description: 'Studying programming, web development, database, and computer technologies.'
    },
    {
      year: '2025',
      title: 'Web Development',
      description: 'Learning HTML, CSS, JavaScript, Vue.js and Tailwind CSS.'
    }
  ]
  </script>