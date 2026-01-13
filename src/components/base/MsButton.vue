<template>
  <div class="ms-button-wrapper" :style="wrapperStyle">
    <!-- Main button -->
    <div class="ms-button display-flex items-center gap-8" :style="buttonStyle">
      <div class="display-flex items-center">
        <!-- Icon -->
        <div v-if="hasIcon" class="ms-button-icon">
          <!-- Icon slot -->
          <slot name="icon">
            <!-- Icon class/ image -->
            <div v-if="iconClass" :class="['icon', iconClass]"></div>

            <!-- Image -->
            <img v-else-if="iconSrc" :src="iconSrc" alt="" class="icon-image" />
          </slot>
        </div>

        <!-- Label slot -->
        <slot />
      </div>
    </div>

    <!-- Divider -->
    <div v-if="optionsButton" class="ms-button-divider"></div>

    <!-- Option button -->
    <div
      v-if="optionsButton"
      class="ms-button-option display-flex items-center justify-center"
    >
      <div class="ms-button-option-icon">
        <div class="icon icon-sc-caret-down"></div>
      </div>

      <!-- Dropdown -->
      <div class="option-dropdown">
        <slot name="options"></slot>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, useSlots } from "vue";

/* #region: PROPS */

/**
 * MsButton props definition
 * CreatedBy: TungNT - 13/01/2026
 */
const props = defineProps<{
  typeButton?: string;
  iconClass?: string;
  iconSrc?: string;
  width?: string;
  height?: string;
  backgroundColor?: string;
  borderColor?: string;
  borderHoverColor?: string;
  textColor?: string;
  textHoverColor?: string;
  fontSize?: string;
  letterSpacing?: string;
  paddingX?: string;
  optionsButton?: boolean;
}>();
/* #endregion */

/* #REGION: SLOTS */
const slots = useSlots();
/* #ENDREGION */

/* #REGION: COMPUTED */
/**
 * Check icon existence
 * CreatedBy: TungNT - 13/01/2026
 */
const hasIcon = computed(() =>
  Boolean(props.iconClass || props.iconSrc || slots.icon)
);

/**
 * Button inline style
 * CreatedBy: TungNT - 13/01/2026
 */
const buttonStyle = computed(() => ({
  width: props.width,
  height: props.height,
  backgroundColor: props.backgroundColor,

  /* border */
  border: "1px solid",
  borderColor: props.borderColor,

  /* spacing */
  paddingLeft: props.paddingX || "12px",
  paddingRight: props.paddingX || "12px",

  /* typography */
  fontSize: props.fontSize || "14px",
  letterSpacing: props.letterSpacing || "0.3px",

  /* text */
  "--ms-text-color": props.textColor || "#212121",
  "--ms-text-hover-color": props.textHoverColor || props.textColor,

  /* icon */
  "--ms-icon-color": props.textColor || "#6e737a",
  "--ms-icon-hover-color": props.textHoverColor || "#02b936",

  /* border hover */
  "--ms-border-hover-color": props.borderHoverColor || props.borderColor,
}));

const wrapperStyle = computed(() => ({
  height: props.height,
  backgroundColor: props.backgroundColor,
  border: "1px solid",
  borderColor: props.borderColor,
  borderRadius: "4px",
}));
/* #ENDREGION */
</script>

<style scoped>
/* #REGION: WRAPPER */
.ms-button-wrapper {
  display: flex;
  align-items: center;
}
/* #ENDREGION */

/* #REGION: MAIN BUTTON */
.ms-button {
  color: var(--ms-text-color);
  font-weight: 500;
  border-radius: 4px;
  cursor: pointer;
  user-select: none;
  background-clip: padding-box;
  box-sizing: border-box;
  transition: color 0.15s ease, border-color 0.15s ease,
    background-color 0.15s ease;
}

.ms-button:hover {
  color: var(--ms-text-hover-color);
  border-color: var(--ms-border-hover-color);
  box-shadow: 0 0 0 0.1px var(--ms-border-hover-color);
}

.ms-button:hover .icon {
  filter: brightness(0) saturate(100%) invert(42%) sepia(96%) saturate(389%)
    hue-rotate(82deg) brightness(95%) contrast(92%);
}

.ms-button,
.ms-button-option {
  background-color: transparent;
  height: 100%;
}
/* #ENDREGION */

/* #region: Button-divider */
.ms-button-divider {
  width: 1px;
  height: 100%;
  background-color: rgba(255, 255, 255, 0.35);
}

.ms-button-option:hover {
  background-color: rgba(255, 255, 255, 0.15);
}
/* #endregion */

/* #REGION: ICON */
.ms-button-icon {
  display: flex;
  align-items: center;
  margin-right: 4px;
}

.icon {
  width: 20px;
  height: 20px;
  min-width: 20px;
  mask-image: url("../icon/Icon.svg");
  mask-repeat: no-repeat;

  background-color: var(--ms-icon-color);
}

.ms-button:hover ::v-deep(.icon) {
  background-color: var(--ms-icon-hover-color);
}

.icon-image {
  width: 16px;
  height: 16px;
}
/* #ENDREGION */

/* #REGION: OPTION BUTTON */
.ms-button-option {
  width: 36px;
  height: 36px;
  cursor: pointer;
  position: relative;
  border-radius: 0 4px 4px 0;
}

.ms-button-option-icon {
  display: flex;
  align-items: center;
}
/* #ENDREGION */

/* #REGION: DROPDOWN */
.option-dropdown {
  display: none;
  position: absolute;
  top: 36px;
  right: 0;
  min-width: 160px;
  background-color: #ffffff;
  border: 1px solid #e0e0e0;
  z-index: 10;
}

.ms-button-option:hover .option-dropdown {
  display: block;
}

.option-item {
  padding: 8px 12px;
  cursor: pointer;
}

.option-item:hover {
  background-color: #f4f5f8;
}
/* #ENDREGION */

/* #REGION: DIVIDER */
.ms-button-divider {
  width: 1px;
  height: 60%;
  background-color: rgba(255, 255, 255, 0.4);
}

/* Main button */
.ms-button {
  border-radius: 4px 0 0 4px;
}

/* Option button (right) */
.ms-button-option {
  width: 36px;
  height: 100%;
  cursor: pointer;
  position: relative;
  border-radius: 0 4px 4px 0;
}

/* #ENDREGION */
</style>
