<template>
  <div class="main display-flex flex-column flex-1">
    <!-- slot -->
    <slot />
  </div>
</template>

<script setup lang="ts"></script>

<style scoped>
.main {
  padding: 16px 24px;
  background-color: #f1f2f1;
}
</style>
