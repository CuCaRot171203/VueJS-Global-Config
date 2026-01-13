<script setup lang="ts">
import TheHeader from "./layouts/TheHeader.vue";
import TheSidebar from "./layouts/TheSidebar.vue";
import TheMain from "./layouts/TheMain.vue";
import MsSalaryComposition from "./views/MsSalaryComposition/MsSalaryComposition.vue";
</script>

<template>
  <div class="app display-flex flex-column flex-1">
    <!-- Header Area -->
    <TheHeader />

    <!-- Body Area -->
    <div class="display-flex flex-row flex-1">
      <!-- Sidebar Area -->
      <TheSidebar />

      <!-- Main Area -->
      <TheMain>
        <MsSalaryComposition />
      </TheMain>
    </div>
  </div>
</template>

<style scoped>
.app {
  height: 100%;
}
</style>
