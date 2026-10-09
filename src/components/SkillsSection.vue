<script setup lang="ts">
import skills from "../data/skills.json";
const { frontendSkills, backendSkills, testingSkills, collaborationSkills } =
  skills;
</script>

<template>
  <section class="resume-section">
    <h2 class="title-text">Skills</h2>
    <div class="content-stack">
      <div>
        <p class="sub-title-text">Frontend:</p>
        <p class="w-full">
          <span class="skills-list text-sm" v-for="skill in frontendSkills">
            {{ skill }}
          </span>
        </p>
      </div>
      <div>
        <p class="sub-title-text">Backend:</p>
        <p class="w-full">
          <span class="skills-list text-sm" v-for="skill in backendSkills">
            {{ skill }}
          </span>
        </p>
      </div>
      <div>
        <p class="sub-title-text">Testing:</p>
        <p class="w-full">
          <span class="skills-list text-sm" v-for="skill in testingSkills">
            {{ skill }}
          </span>
        </p>
      </div>
      <div>
        <p class="sub-title-text">Version Control & Collaboration:</p>
        <p class="w-full">
          <span
            class="skills-list text-sm"
            v-for="skill in collaborationSkills"
          >
            {{ skill }}
          </span>
        </p>
      </div>
    </div>
  </section>
</template>

<style scoped>
.skills-list::after {
  content: ",";
}
.skills-list::before {
  content: " ";
}
.skills-list:last-child::before {
  content: "and ";
}
.skills-list:last-child::after {
  content: ".";
}
</style>
