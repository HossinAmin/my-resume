<script setup>
const activitiesHonors = [
  "Qualified for the semifinal stage in  Dell ETF 2022",
  "Recommended for the Students' Union",
];
</script>

<template>
  <div>
    <h2 class="title-text">Activities & Honors:</h2>
    <ul class="list-disc">
      <li v-for="item in activitiesHonors">{{ item }}</li>
    </ul>
  </div>
</template>
