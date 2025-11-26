<template>
  <div class="border p-4 rounded shadow mb-4">
    <a :href="`/review/${review.slug}`" class="text-lg font-semibold hover:underline">{{ review.title }}</a>
    <p>{{ review.short_description }}</p>
    <small>By {{ review.author }} | Rating: {{ review.rating }}/10</small>
  </div>
</template>

<script setup>
defineProps({
  review: Object
})
</script>

<style scoped>
</style>
