<script setup>
import workExp from "../data/workExperience.json";
</script>
<template>
  <div>
    <h2 class="title-text">Work Experience:</h2>
    <div class="flex flex-col gap-5">
      <div
        v-for="item in workExp"
        class="flex justify-between gap-2 items-center"
      >
        <div>
          <h3 class="sub-title-text">{{ item.title }}</h3>
          <!-- detail can be an array or a string -->
          <ul v-if="Array.isArray(item.details)" class="list-disc">
            <li v-for="detail in item.details" class="text-justify">
              {{ detail }}
            </li>
          </ul>
          <p v-else class="text-justify">{{ item.details }}</p>
        </div>
        <img class="w-14" :src="item.logo" alt="company logo" />
      </div>
    </div>
  </div>
</template>
