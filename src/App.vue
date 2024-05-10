<script setup>
import aboutMeSection from "./components/aboutmeSection.vue";
import contactsSection from "./components/contactsSection.vue";
import workExpSection from "./components/workExpSection.vue";
import skillsSection from "./components/skillsSection.vue";
import activitiesHonors from "./components/ActivitiesHonors.vue";
import projectsSection from "./components/projectsSection.vue";
</script>

<template>
  <div class="flex flex-col justify-start gap-5 py-10 px-5 w-screen">
    <!-- Name top section -->
    <div class="w-full">
      <h1 class="text-5xl text-center">Alhossin Amin</h1>
      <div class="border-solid border-black border-t-[1px]"></div>
    </div>
    <!-- contacts top bar -->
    <contacts-section />
    <!-- About me -->
    <about-me-section />
    <!-- Work Experience -->
    <work-exp-section />
    <!-- skills section -->
    <skills-section />
    <!-- Education -->
    <!-- Projects -->
    <projects-section />
    <!-- Honories and Activities -->
    <activitiesHonors />
  </div>
</template>
