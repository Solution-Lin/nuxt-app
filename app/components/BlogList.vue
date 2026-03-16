<script setup lang="ts">
import Avatar from "primevue/avatar";
import { data } from "#server/data/index";
</script>

<template>
  <div>
    <div
      v-for="(item, index) in data"
      :key="item.id"
      class="flex items-center border-b border-gray-200 last:border-0"
    >
      <div class="w-12 h-12 flex justify-center items-center">
        <Avatar
          shape="circle"
          :image="`https://api.dicebear.com/7.x/miniavs/svg?seed=${index}`"
        />
      </div>
      <div>
        <NuxtLink :to="`/blog/${item.id}`">{{ item.title }}</NuxtLink>
      </div>
    </div>
  </div>
</template>
