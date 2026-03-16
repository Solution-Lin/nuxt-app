<script setup lang="ts">
const props = defineProps({
  imgUrl: String,
  altTxt: String,
  content: String,
});
</script>

<template>
  <div class="h-screen relative">
    <div class="absolute inset-0 -z-10">
      <NuxtImg :src="imgUrl" class="w-full h-full object-cover" :alt="altTxt" />
      <div class="absolute inset-0 bg-gradient-to-r from-gray-950"></div>
    </div>
    <div class="flex justify-center pt-48">
      <h1 class="text-white text-6xl">{{ content }}</h1>
    </div>
  </div>
</template>
