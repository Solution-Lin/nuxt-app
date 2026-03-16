<script setup lang="ts">
import { ref, watch } from "vue";
import { useRoute } from "vue-router";

const linkData = [
  { name: "Performance", href: "/performance" },
  { name: "Reliability", href: "/reliability" },
  { name: "Scale", href: "/scale" },
];

const route = useRoute();
const pathname = ref("");

watch(
  () => route.path,
  (newPath) => {
    if (newPath) {
      pathname.value = newPath;
    }
  },
  { immediate: true }
);
</script>

<template>
  <div class="absolute w-full z-10">
    <div
      class="flex justify-between container mx-auto text-white p-8 items-center"
    >
      <NuxtLink class="text-3xl font-bold" to="/">Home</NuxtLink>
      <div class="text-xl space-x-4">
        <NuxtLink
          v-for="link in linkData"
          :key="link.name"
          :class="pathname === link.href ? 'text-purple-500' : ''"
          :to="link.href"
          >{{ link.name }}</NuxtLink
        >
      </div>
    </div>
  </div>
</template>
