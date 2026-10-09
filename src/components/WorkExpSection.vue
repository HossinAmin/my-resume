<script setup>
import workExp from "../data/workExperience.json";
</script>
<template>
  <section class="resume-section">
    <h2 class="title-text">Work Experience:</h2>
    <div class="content-stack">
      <div
        v-for="item in workExp"
        class="flex justify-between gap-2 items-center"
      >
        <div class="grow">
          <div class="w-full flex justify-between items-baseline gap-2">
            <h3 class="sub-title-text">{{ item.title }}</h3>
            <p class="meta-text whitespace-nowrap">
              {{ item.start_date }} – {{ item.end_date }}
            </p>
          </div>
          <!-- detail can be an array or a string -->
          <ul v-if="Array.isArray(item.details)" class="list-disc pl-5">
            <li v-for="detail in item.details" class="text-justify">
              {{ detail }}
            </li>
          </ul>
          <p v-else class="text-justify">{{ item.details }}</p>
        </div>
        <img v-if="item.logo" class="w-14" :src="item.logo" alt="company logo" />
      </div>
    </div>
  </section>
</template>
