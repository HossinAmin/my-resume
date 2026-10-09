<script setup>
const activitiesHonors = [
  "One of my open source libraries gained enough traction in the Vue ecosystem to attract sponsorship offers from official Vue.js partners (BitterBrains — Certificates.dev, VueSchool).",
  "Attended a leadership course with Dr. Moustafa El-Gendy from ForwardCD.",
  "Helped organize and coordinate a sports event for special needs children with ASCC student activities.",
  "Qualified for the semifinal stage in Dell ETF 2022.",
  "Recommended for the Students' Union.",
];
</script>

<template>
  <section class="resume-section">
    <h2 class="title-text">Activities & Honors:</h2>
    <ul class="content-stack list-disc pl-5">
      <li v-for="item in activitiesHonors">{{ item }}</li>
    </ul>
  </section>
</template>
