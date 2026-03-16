<script setup lang="ts">
import Card from "primevue/card";
import { data } from "#server/data/index";

const route = useRoute();
const { id } = route.params;
const item = data.find((item) => item.id === +id!)!;

useHead({
  title: `博客详情 - ${id}`,
});
</script>

<template>
  <Card>
    <template #title>{{ item.title }}</template>
    <template #content>
      <p class="m-0">
        {{ item.body }}
      </p>
    </template>
  </Card>
</template>
