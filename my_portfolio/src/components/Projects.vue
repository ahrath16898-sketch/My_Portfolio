<template>
  <section id="projects" class="bg-gray-100 px-6 py-24 dark:bg-gray-900">
    <div class="mx-auto max-w-6xl">
      <h2 class="text-center text-4xl font-bold">
        My <span class="text-blue-600">Projects</span>
      </h2>

      <div class="mt-12 grid gap-8 md:grid-cols-2 lg:grid-cols-3">
        <div v-for="project in projects" :key="project.title" class="overflow-hidden rounded-2xl bg-white shadow-lg
                   transition duration-300 hover:-translate-y-2
                   hover:shadow-2xl dark:bg-gray-800">
          <img :src="project.image" :alt="project.title" class="h-48 w-full object-cover" />

          <div class="p-6">
            <h3 class="text-xl font-bold">
              {{ project.title }}
            </h3>

            <p class="mt-3 text-gray-600 dark:text-gray-400">
              {{ project.description }}
            </p>

            <div class="mt-4 flex flex-wrap gap-2">
              <span v-for="tech in project.technologies" :key="tech" class="rounded-full bg-blue-100 px-3 py-1
                         text-sm text-blue-700 dark:bg-blue-900
                         dark:text-blue-200">
                {{ tech }}
              </span>
            </div>

            <div class="mt-6 flex gap-3">
              <a :href="project.github" target="_blank" class="rounded-lg bg-gray-900 px-4 py-2
                         text-sm font-semibold text-white">
                GitHub
              </a>

              <a :href="project.demo" target="_blank" class="rounded-lg bg-blue-600 px-4 py-2
                         text-sm font-semibold text-white">
                Live Demo
              </a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup>
const projects = [
  {
    title: 'E-Commerce Website',
    description: 'A modern online shopping website.',
    technologies: ['Vue', 'Tailwind', 'JavaScript'],
    image: 'https://images.unsplash.com/photo-1556742049-0cfed4f6a45d?q=80&w=800',
    github: '#',
    demo: '#'
  },
  {
    title: 'Coffee Shop Website',
    description: 'A responsive coffee shop website.',
    technologies: ['Vue', 'Tailwind'],
    image: 'https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?q=80&w=800',
    github: '#',
    demo: '#'
  },
  {
    title: 'Tourism Quiz',
    description: 'An interactive Khmer tourism quiz.',
    technologies: ['HTML', 'CSS', 'JavaScript'],
    image: 'https://images.unsplash.com/photo-1564507592333-c60657eea523?q=80&w=800',
    github: '#',
    demo: '#'
  }
]
</script>