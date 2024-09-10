<script setup>
import skills from "../data/skills.json";
const { frontendSkills, databaseSkills, collaborationSkills } = skills;
</script>

<template>
  <div>
    <h2 class="title-text">Skills</h2>
    <div class="flex flex-col gap-2">
      <div>
        <p class="sub-title-text">Frontend:</p>
        <p class="w-full">
          <span class="skills-list text-sm" v-for="skill in frontendSkills">
            {{ skill }}
          </span>
        </p>
      </div>
      <div>
        <p class="sub-title-text">Database:</p>
        <p class="w-full">
          <span class="skills-list text-sm" v-for="skill in databaseSkills">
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
  </div>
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
