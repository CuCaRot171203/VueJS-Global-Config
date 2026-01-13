<template>
  <!-- Root wrapper -->
  <div
    class="ms-search display-flex items-center"
    :class="[{ 'ms-search__no-border': !isBordered }]"
    :style="computedStyleVariables"
  >
    <!-- Left icon - slot -->
    <div
      class="ms-search__icon-wrapper display-flex items-center justify-center"
    >
      <slot name="icon">
        <!-- Default icon -->
        <img
          src="../../assets/images/header/icon-search.svg"
          alt="search"
          class="ms-search__icon"
        />
      </slot>
    </div>

    <!-- Input search -->
    <input
      class="ms-search__input flex-1 fs-144 font-regular lh-20"
      :placeholder="placeholderText"
      :disabled="isDisabled"
      v-model="searchValue"
    />
  </div>
</template>

<script setup lang="ts">
import { computed, ref, watch } from "vue";

/* #region: PROPS */

/**
 * Props - props for MsSearch component
 * CreatedBy: TungNT - 13/01/2026
 */
const props = defineProps<{
  modelValue?: string;
  placeholder?: string;
  width?: string;
  height?: string;
  borderColor?: string;
  bordered?: boolean;
  disabled?: boolean;
}>();

/* #endregion */

/* #REGION: COMPUTED */
/**
 * Computed - computed style variables for MsSearch component
 * CreatedBy: TungNT - 13/01/2026
 */
const emit = defineEmits<{
  (e: "update:modelValue", value: string): void;
}>();

/* #ENDREGION */

/* #REGION: REF AND METHODS */

/**
 * Value search - ref value inner sync with modelValue outter
 * CreatedBy: TungNT - 13/01/2026
 */
const searchValue = ref(props.modelValue || "");

/**
 * Placeholder text - computed placeholder text for input
 * @returns string - placeholder text
 * CreatedBy: TungNT - 13/01/2026
 */
const placeholderText = computed(() => {
  return props.placeholder || "Tìm kiếm";
});

/**
 * Flag check border state - computed isBordered flag
 * @returns boolean - is bordered
 * CreatedBy: TungNT - 13/01/2026
 */
const isBordered = computed(() => {
  return props.bordered !== false;
});

/**
 * isDisabled - computed isDisabled flag
 * @returns boolean - is disabled
 * CreatedBy: TungNT - 13/01/2026
 */
const isDisabled = computed(() => {
  return props.disabled === true;
});

/**
 * CSS variables dùng để style động - avoid hardcord trong css
 * CreatedBy: TungNT - 13/01/2026
 */
const computedStyleVariables = computed(() => ({
  "--ms-search-width": props.width || "240px",
  "--ms-search-height": props.height || "32px",
  "--ms-search-border-color": props.borderColor || "#d1d5db",
}));

/* #ENDREGION */

/* #REGION: WATCH */

/**
 * Watch - watch modelValue prop to update searchValue ref
 * CreatedBy: TungNT - 13/01/2026
 */
watch(searchValue, (newValue) => {
  emit("update:modelValue", newValue);
});

/* #ENDREGION */
</script>

<style scoped>
/**Root statee */
.ms-search {
  width: var(--ms-search-width);
  height: var(--ms-search-height);
  background: #f6f6f6;
  border-radius: 4px;
  border: 1px solid var(--ms-search-border-color);
  box-sizing: border-box;
}

/** No border state */
.ms-search__no-border {
  border-color: transparent;
}

/* Icon wrapper */
.ms-search__icon-wrapper {
  width: 24px;
  height: 24px;
  padding-left: 8px;
  box-sizing: border-box;
}

/* Icon Search */
.ms-search__icon,
.ms-search__icon-wrapper i {
  font-size: 16px;
  width: 16px;
  height: 24px;
  min-width: 20px;
  min-height: 20px;
  color: #afb3c1;
}

/* Icon SVG / icon-font */
.ms-search__input {
  height: 100%;
  width: 100%;
  padding: 0 12px;
  border: none;
  outline: none;
  background: transparent;
  font-size: 13px;
}
</style>
