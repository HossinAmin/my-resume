<script setup>
const aboutMe = [
  {
    key: "Current Position",
    value: "Frontend Developer at Diverse Team",
  },
  {
    key: "Education",
    value: "Batchelors of Electronics & Communication Engineering",
  },
  {
    key: "Graduation Project Grade",
    value: "A",
  },
  {
    key: "Military Service",
    value: "Final exemption",
  },
];
</script>

<template>
  <div>
    <h2 class="title-text">About me</h2>
    <ul class="flex flex-col">
      <li v-for="item in aboutMe" class="flex items-center gap-1">
        <span class="sub-title-text">{{ item.key }}:</span>
        <span>{{ item.value }} </span>
      </li>
    </ul>
  </div>
</template>
