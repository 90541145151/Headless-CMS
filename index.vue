<template>
  <div>
    <Header />
    <main class="p-4">
      <input v-model="query" placeholder="Search reviews..." class="border p-2 w-full mb-4" />
      <div v-for="review in filtered" :key="review.id">
        <ReviewCard :review="review" />
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import Fuse from 'fuse.js'
import Header from '~/components/Header.vue'
import ReviewCard from '~/components/ReviewCard.vue'

const BASE_URL = 'http://localhost:3001' // Replace with Strapi URL if hosted
const reviews = ref([])
const query = ref('')

onMounted(async () => {
  const res = await fetch(`${BASE_URL}/reviews`) // json-server endpoint
  const data = await res.json()
  reviews.value = data
})

const fuse = computed(() => new Fuse(reviews.value, { keys: ['title', 'short_description'], threshold: 0.3 }))
const filtered = computed(() => query.value ? fuse.value.search(query.value).map(r => r.item) : reviews.value)
</script>

<style scoped>
</style>
