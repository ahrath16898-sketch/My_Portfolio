<template>
    <section id="skills" class="px-6 py-24">
      <div class="mx-auto max-w-6xl">
        <h2 class="text-center text-4xl font-bold">
          My <span class="text-blue-600">Skills</span>
        </h2>
  
        <div class="mt-12 grid gap-6 sm:grid-cols-2 lg:grid-cols-3">
          <div
            v-for="skill in skills"
            :key="skill.name"
            class="rounded-2xl bg-white p-6 shadow-lg
                   transition hover:-translate-y-2
                   dark:bg-gray-800"
          >
            <div class="flex justify-between">
              <h3 class="font-bold">
                {{ skill.name }}
              </h3>
  
              <span class="text-blue-600">
                {{ skill.level }}%
              </span>
            </div>
  
            <div class="mt-4 h-2 rounded-full bg-gray-200 dark:bg-gray-700">
              <div
                class="h-2 rounded-full bg-blue-600"
                :style="{ width: skill.level + '%' }"
              ></div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </template>
  
  <script setup>
  const skills = [
    { name: 'HTML / CSS', level: 90 },
    { name: 'JavaScript', level: 60 },
    { name: 'Vue.js', level: 80 },
    { name: 'Tailwind CSS', level: 65 },
    { name: 'PHP', level: 50 },
    { name: 'Python', level: 70 },
    { name: 'Java', level: 75 },
    { name: 'C / C++', level: 90 },
    { name: 'MySQL', level: 60 }
  ]
  </script>