<template>
  <div class="sub-menu">
    <slot />
  </div>
</template>

<script setup lang="ts"></script>

<style scoped>
.sub-menu {
  margin-left: 32px;
  margin-top: 4px;
  background: #020617;
  border-radius: 8px;
  padding: 4px 0;
}
</style>
