<template>
  <div class="tooltip-wrapper" :class="variant ? `tooltip--${variant}` : ''">
    <!-- trigger -->
    <slot name="trigger" />

    <!-- Tooltip content -->
    <div
      class="tooltip-content display-flex items-center justify-center fs-12 font-regular font-inter"
    >
      <!-- Arrow -->
      <span class="tooltip-arrow"></span>

      <slot />
    </div>
  </div>
</template>

<script setup lang="ts">
defineProps<{
  variant?: "sidebar";
}>();
</script>

<style scoped>
/* Tooltip wrapper */
.tooltip-wrapper {
  position: relative;
}

/* Tooltip content */
.tooltip-content {
  position: absolute;
  bottom: -36px;
  left: 0px;
  transform: translateX(-50%);
  padding: 6px 10px;
  background-color: #4e4e4e;
  color: #ffffff;
  border-radius: 4px;
  white-space: nowrap;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.15s ease;
  z-index: 1000;
}

/* Arrow */
.tooltip-arrow {
  position: absolute;
  top: -4px;
  left: 50%;
  transform: translateX(-50%);
  width: 0;
  height: 0;
  border-left: 5px solid transparent;
  border-right: 5px solid transparent;
  border-bottom: 5px solid #4e4e4e;
}

/* Hover */
.tooltip-wrapper:hover .tooltip-content {
  opacity: 1;
}

/* SIDEBAR VARIANT */
.tooltip--sidebar .tooltip-content {
  bottom: auto;
  top: -40px;
  left: -6px;
  transform: none;
}

.tooltip--sidebar .tooltip-arrow {
  top: auto;
  bottom: -5px;
  left: 12px;
  transform: none;
  border-bottom: none;
  border-left: 5px solid transparent;
  border-right: 5px solid transparent;
  border-top: 5px solid #4e4e4e;
}
</style>
