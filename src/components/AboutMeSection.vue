<script setup>
import aboutMe from "../data/aboutMe.json";
</script>

<template>
  <div>
    <h2 class="title-text">About me</h2>
    <ul class="flex flex-col">
      <li v-for="item in aboutMe" class="flex items-center gap-1">
        <span class="sub-title-text">{{ item.key }}:</span>
        <span>{{ item.value }} </span>
      </li>
    </ul>
  </div>
</template>
