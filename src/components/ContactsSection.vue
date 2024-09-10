<script setup>
import { Icon } from "@iconify/vue";
import contacts from "../data/contacts.json";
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
