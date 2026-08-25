```vue
<template>
  <button
    @click="toggleTheme"
    type="button"
    class="relative flex h-10 w-20 items-center
           rounded-full bg-gray-200 p-1
           transition-colors duration-300
           dark:bg-gray-700"
  >
    <span
      class="flex h-8 w-8 items-center justify-center
             rounded-full bg-white shadow-md
             transition-transform duration-300
             dark:bg-gray-900"
      :class="darkMode ? 'translate-x-10' : 'translate-x-0'"
    >
      <span v-if="!darkMode">☀️</span>
      <span v-else>🌙</span>
    </span>
  </button>
</template>

<script setup>
import { ref, onMounted } from 'vue'

const darkMode = ref(false)

const toggleTheme = () => {
  darkMode.value = !darkMode.value

  if (darkMode.value) {
    document.documentElement.classList.add('dark')
    localStorage.setItem('theme', 'dark')
  } else {
    document.documentElement.classList.remove('dark')
    localStorage.setItem('theme', 'light')
  }
}

onMounted(() => {
  const savedTheme = localStorage.getItem('theme')

  if (savedTheme === 'dark') {
    darkMode.value = true
    document.documentElement.classList.add('dark')
  } else {
    darkMode.value = false
    document.documentElement.classList.remove('dark')
  }
})
</script>
```
