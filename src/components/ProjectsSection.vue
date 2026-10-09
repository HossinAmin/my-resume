<script setup>
import projects from "../data/projects.json";
</script>

<template>
  <section class="resume-section">
    <h2 class="title-text">Projects</h2>
    <div class="content-stack">
      <div v-for="project in projects">
        <p class="sub-title-text">{{ project.title }}</p>
        <p>{{ project.details }}</p>
      </div>
    </div>
  </section>
</template>
