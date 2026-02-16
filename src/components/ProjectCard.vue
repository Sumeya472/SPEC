<template>
  <div class="card">
    <h3>{{ title }}</h3>
    <p>{{ description }}</p>
  </div>
</template>

<script setup>
defineProps({
  title: String,
  description: String,
});
</script>

<style>
.card {
  border: 1px solid #ccc;
  padding: 12px;
  margin: 10px 0;
  border-radius: 8px;
}
</style>
