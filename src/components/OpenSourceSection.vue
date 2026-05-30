<script setup>
import openSource from "../data/openSource.json";
</script>

<template>
  <div>
    <h2 class="title-text">Open Source</h2>
    <div class="flex flex-col gap-2">
      <div v-for="item in openSource">
        <div class="flex items-baseline gap-2">
          <a
            v-if="item.link"
            :href="item.link"
            target="_blank"
            rel="noopener"
            class="sub-title-text underline"
          >
            {{ item.title }}
          </a>
          <p v-else class="sub-title-text">{{ item.title }}</p>
          <span class="meta-text">{{ item.status }}</span>
        </div>
        <p class="text-justify">{{ item.details }}</p>
        <ul v-if="item.highlights" class="list-disc pl-5">
          <li v-for="highlight in item.highlights">
            {{ highlight }}
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>
