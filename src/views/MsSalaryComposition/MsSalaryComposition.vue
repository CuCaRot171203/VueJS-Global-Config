<template>
  <div class="salary-composition-container display-flex flex-column flex-1">
    <!-- Title Page -->
    <div class="sc-title display-flex items-center justify-between">
      <!-- Title Page -->
      <div class="fs-20 sc-title-text font-bold">Thành phần lương</div>

      <!-- List button -->
      <div class="display-flex items-center justify-end gap-8">
        <MsButton
          width="auto"
          height="36px"
          padding-x="16px"
          background-color="#FFFFFF"
          border-color="transparent"
          border-hover-color="#02b936"
          text-color="#212121"
          text-hover-color="#02b936"
          font-size="14px"
          letter-spacing="0.5px"
        >
          <template #icon>
            <div class="icon icon-sc-edit"></div>
          </template>

          Danh mục của hệ thống
        </MsButton>

        <MsButton
          width="auto"
          height="36px"
          padding-x="16px"
          background-color="#02b936"
          border-color="transparent"
          border-hover-color="#02b936"
          text-color="#FFFFFF"
          text-hover-color="#02b936"
          font-size="14px"
          letter-spacing="0.5px"
          :options-button="true"
        >
          <template #icon>
            <div class="icon icon-sc-plus"></div>
          </template>

          <!-- Label -->
          Thêm mới

          <!-- OPTIONS -->
          <template #options>
            <div class="option-item">Chọn từ danh mục hệ thống</div>
          </template>
        </MsButton>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import MsButton from "../../components/base/MsButton.vue";
</script>

<style scoped>
.salary-composition-container {
  width: 100%;
  height: 100px;
}

/* #region: TITLE PAGE */
.sc-title {
  width: 100%;
  height: 36px;
}

.sc-title-text {
  color: #212121;
  line-height: 1.5;
  letter-spacing: 0.6px !important;
}
/* #endregion */
</style>
