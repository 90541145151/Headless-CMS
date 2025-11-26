<template>
  <div>
    <Header />
    <main class="p-4">
      <div v-if="review">
        <h1 class="text-2xl font-bold mb-2">{{ review.title }}</h1>
        <p class="mb-2">By {{ review.author }} | Rating: {{ review.rating }}/10</p>
        <div v-html="review.full_review" class="prose"></div>
      </div>
      <div v-else>
        <p>Loading review...</p>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import Header from '~/components/Header.vue'

const route = useRoute()
const slug = route.params.slug
const BASE_URL = 'http://localhost:3001' // Replace with Strapi URL if hosted
const review = ref(null)

onMounted(async () => {
  const res = await fetch(`${BASE_URL}/reviews`)
  const data = await res.json()
  review.value = data.find(r => r.slug === slug)
})
</script>

<style scoped>
</style>
