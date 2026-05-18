<script setup>
import AboutMeSection from "./components/AboutMeSection.vue";
import ContactsSection from "./components/ContactsSection.vue";
import WorkExpSection from "./components/WorkExpSection.vue";
import SkillsSection from "./components/SkillsSection.vue";
import ActivitiesHonors from "./components/ActivitiesHonors.vue";
import ProjectsSection from "./components/ProjectsSection.vue";
import OpenSourceSection from "./components/OpenSourceSection.vue";
</script>

<template>
  <div class="flex flex-col justify-start gap-4 py-10 px-5 w-screen">
    <!-- Name top section -->
    <div class="w-full">
      <h1 class="text-6xl font-extrabold tracking-tight text-center text-gray-900">
        Alhossin Amin
      </h1>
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
    <!-- Open Source -->
    <open-source-section />
    <!-- Honories and Activities -->
    <activitiesHonors />
  </div>
</template>
