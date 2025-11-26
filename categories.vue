<template>
  <div>
    <Header />
    <main class="p-4 max-w-4xl mx-auto">
      <h1 class="text-3xl font-bold mb-4">Categories</h1>
      <div v-for="tag in uniqueTags" :key="tag" class="mb-2">
        <a :href="`/category/${tag}`" class="text-blue-600 hover:underline">{{ tag }}</a>
      </div>
    </main>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import Header from '~/components/Header.vue'

const BASE_URL = 'http://localhost:3001'
const reviews = ref([])
const uniqueTags = ref([])

onMounted(async () => {
  const res = await fetch(`${BASE_URL}/reviews`)
  const data = await res.json()
  reviews.value = data
  // Collect unique tags
  const tagsSet = new Set()
  reviews.value.forEach(r => { if (r.tags) r.tags.forEach(t => tagsSet.add(t)) })
  uniqueTags.value = Array.from(tagsSet)
})
</script>
