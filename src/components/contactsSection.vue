<script setup>
import { Icon } from "@iconify/vue";
const contacts = [
  { name: "alhossinamin.office@gmail.com", icon: "mdi:email" },
  { name: "01024372095", icon: "mdi:phone" },
  {
    name: "HossinAmin",
    icon: "mdi:github",
    link: "https://github.com/HossinAmin",
  },
  {
    name: "HossinAmin",
    icon: "mdi:linkedin",
    link: "https://www.linkedin.com/in/hossin-amin-932b7b1b6/",
  },
];
</script>

<template>
  <nav class="flex flex-row justify-between w-full">
    <div v-for="item in contacts" class="flex flex-row items-center">
      <Icon class="text-xl" :icon="item.icon" />
      <a v-if="item?.link" :href="item.link">{{ item.name }}</a>
      <span v-else>{{ item.name }}</span>
    </div>
  </nav>
</template>
