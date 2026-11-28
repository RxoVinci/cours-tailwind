<script setup>
defineProps({
  title: String,
  tags: Array,
  more: Number,
  date: String,
  products: Number,
})
</script>

<template>
  <div class="bg-white border border-gray-200 rounded-md p-4">
    <div class="flex justify-between gap-4">
      <h2 class="font-semibold">{{ title }}</h2>
      <button class="text-gray-500 leading-none">...</button>
    </div>

    <div class="flex flex-wrap gap-1 mt-3">
      <span v-for="tag in tags" :key="tag" class="border border-gray-300 rounded px-1.5 text-xs">
        {{ tag }}
      </span>
      <span v-if="more" class="border border-gray-300 rounded px-1.5 text-xs">+{{ more }}</span>
    </div>

    <p class="text-xs text-gray-400 mt-3">Created on {{ date }}</p>
    <p class="text-xs font-medium mt-1">{{ products }} products</p>
  </div>
</template>
