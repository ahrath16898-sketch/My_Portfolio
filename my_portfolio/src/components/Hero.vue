
<template>
  <section
    id="home"
    class="flex min-h-screen items-center px-6 pt-20"
  >
    <div
      class="mx-auto grid max-w-6xl items-center gap-12
             md:grid-cols-2"
    >
      <!-- Text -->
      <div>
        <p class="mb-3 text-lg text-blue-600">
          Hello, I'm
        </p>

        <h1 class="text-5xl font-extrabold md:text-7xl">
          Rath
        </h1>

        <h2 class="mt-4 text-2xl font-bold md:text-4xl">
          I'm a
          <span class="gradient-text">
            Junior Web Developer
          </span>
        </h2>

        <p class="mt-6 max-w-xl text-gray-600 dark:text-gray-400">
          I'm an IT student passionate about web development,
          programming, and building modern user-friendly
          applications.
        </p>

        <div class="mt-8 flex gap-4">
          <a
            href="#projects"
            class="rounded-lg bg-blue-600 px-6 py-3
                   font-semibold text-white
                   transition hover:bg-blue-700"
          >
            View Projects
          </a>

          <a
            href="#contact"
            class="rounded-lg border border-gray-300
                   px-6 py-3 font-semibold
                   transition hover:bg-gray-100
                   dark:border-gray-700 dark:hover:bg-gray-800"
          >
            Contact Me
          </a>
        </div>

        <!-- Social -->
        <div class="mt-8 flex gap-5">
          <a
            href="https://github.com/ahrath16898-sketch"
            target="_blank"
            rel="noopener noreferrer"
            class="text-2xl hover:text-blue-600"
          >
            GitHub
          </a>

          <a
            href="https://www.linkedin.com/feed/"
            target="_blank"
            rel="noopener noreferrer"
            class="text-2xl hover:text-blue-600"
          >
            LinkedIn
          </a>
        </div>
      </div>

      <!-- Profile -->
      <div class="flex justify-center">
        <div
          class="h-72 w-72 overflow-hidden rounded-full
                 border-8 border-blue-600 shadow-2xl
                 md:h-96 md:w-96"
        >
          <img
            src="https://i.pinimg.com/1200x/76/08/bf/7608bfe61d770600b0dda782e14f2393.jpg"
            alt="Profile"
            class="h-full w-full object-cover"
          />
        </div>
      </div>
    </div>
  </section>
</template>