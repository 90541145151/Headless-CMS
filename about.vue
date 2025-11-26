<template>
  <div>
    <Header />
    <main class="p-4 max-w-3xl mx-auto">
      <h1 class="text-3xl font-bold mb-4">About This Site</h1>
      <p>
        Welcome to our Movie Review Site! This site lists reviews of movies with ratings, 
        short descriptions, and full reviews. It was built using Nuxt 3 (Vue 3) and a 
        Headless CMS backend or json-server fallback. Search functionality and responsive 
        design are included.
      </p>
      <p class="mt-2">
        Team Leader: <strong>Harleen Kaur</strong><br />
        Team Members: Harmandeep Singh, Prathamveer Singh, Ramandeep Kaur
      </p>
    </main>
  </div>
</template>

<script setup>
import Header from '~/components/Header.vue'
</script>
