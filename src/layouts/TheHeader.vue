<template>
  <div class="header display-flex items-center justify-between">
    <!-- #region: HEADER LEFT - START -->
    <div class="header-left display-flex items-center">
      <!-- Wrapper button nine dot and logo -->
      <div class="header-left-main display-flex items-center">
        <!-- Nine dot icon with tooltip -->
        <div class="display-flex items-center justify-center">
          <MsTooltip
            class="header-nine-dot-tooltip display-flex items-center justify-center"
          >
            <template #trigger>
              <!-- ICON WRAPPER -->
              <div
                class="nine-dot-wrapper display-flex items-center justify-center hover-pointer"
              >
                <div class="icon ms-icon-nine-dot"></div>
              </div>
            </template>

            Tất cả ứng dụng
          </MsTooltip>
        </div>

        <div class="display-flex items-center">
          <div
            class="payroll-wrapper display-flex items-center justify-between gap-12"
          >
            <!-- Payroll icon logo area -->
            <div class="icon-payroll-area">
              <img
                src="../assets/images/header/icon-payroll-logo.svg"
                alt=""
                class="icon-payroll-logo-area hover-pointer"
              />
            </div>
            <span class="payroll-text fs-18 font-bold">Tiền lương</span>
          </div>
        </div>
      </div>

      <!-- Header left - Search wrapper -->
      <div class="header-left-search-wrapper">
        <MsSearch
          v-model="keyword"
          placeholder="Tìm kiếm"
          width="300px"
          height="32px"
          icon-size="20px"
          padding-x="12px"
          :bordered="false"
        ></MsSearch>
      </div>
    </div>
    <!-- #endregion: HEADER LEFT - END -->

    <!-- #region: HEADER RIGHT - START -->
    <div class="header-right display-flex justify-content-right items-center">
      <!-- Header icon notifications -->
      <MsTooltip>
        <template #trigger>
          <div
            class="header-button-circle display-flex justify-content-center align-items-center"
          >
            <img
              src="../assets/images/header/icon-notification-version.svg"
              alt=""
              class="icon-header-left icon-header-notification"
            />
          </div>
        </template>

        Tính năng mới
      </MsTooltip>

      <!-- Header icon store -->
      <img
        src="../assets/images/header/icon-store.svg"
        alt=""
        class="icon-header-left icon-header-store"
      />

      <!-- Header icon add new user -->
      <div
        class="header-button-circle display-flex justify-content-center align-items-center"
      >
        <img
          src="../assets/images/header/icon-add-new-user.svg"
          alt=""
          class="icon-header-left icon-header-add-new-icon"
        />
      </div>

      <!-- Header icon message -->
      <div
        class="header-button-circle display-flex justify-content-center align-items-center"
      >
        <img
          src="../assets/images/header/icon-message.svg"
          alt=""
          class="icon-header-add-new-icon"
        />
      </div>

      <!-- Header icon notifications bell -->
      <div
        class="header-button-circle display-flex justify-content-center align-items-center"
      >
        <img
          src="../assets/images/header/icon-header-notification-bell.svg"
          alt=""
          class="icon-header-notification-bell"
        />
      </div>

      <!-- Header icon guide -->
      <div
        class="header-button-circle display-flex justify-content-center align-items-center"
      >
        <img
          src="../assets/images/header/icon-header-guide-icon.svg"
          alt=""
          class="icon-header-notification-bell"
        />
      </div>

      <!-- Header icon more -->
      <div
        class="header-button-circle display-flex justify-content-center align-items-center"
      >
        <img
          src="../assets/images/header/icon-header-left-more.svg"
          alt=""
          class="icon-header-notification-bell"
        />
      </div>

      <!-- Header icon tips -->
      <div
        class="header-button-circle display-flex justify-content-center align-items-center"
      >
        <img
          src="../assets/images/header/icon-header-ebook.svg"
          alt=""
          class="icon-header-notification-bell"
        />
      </div>

      <!-- Header avatar side -->
      <div
        class="header-circle-avatar display-flex justify-content-center align-items-center"
      >
        <img
          src="https://amisplatform.misacdn.net/APIS/PlatformAPI/api/Avatar/77b8feac-dfe5-4b47-b1ff-ac9a2eaced5a/LT0YJBOP.jpg?avatarID=03762a31-c8c5-45ae-887b-17bcdc47043b&width=64&height=64"
          alt=""
          class="header-avatar-image"
        />
      </div>
    </div>
    <!-- #endregion: HEADER RIGHT - END -->
  </div>
</template>

<script setup lang="ts">
import MsTooltip from "../components/base/MsTooltip.vue";
import MsSearch from "../components/base/MsSearch.vue";
import { ref } from "vue";

const keyword = ref("");
</script>

<style scoped>
.header {
  height: 48px;
  background-color: #fff !important;
  flex-shrink: 0;
  box-shadow: 0 1px 3px 0 rgba(0, 0, 0, 0.16);
  z-index: 10;
}

.nav-item {
  cursor: pointer;
}

.header-left-main {
  padding-right: 24px;
}

.nine-dot-wrapper {
  margin-left: 16px;
  margin-right: 16px;
}

/* #region: HEADER NINEDOT TOOLTIP CONTENT */
.header-nine-dot-tooltip :deep(.tooltip-content) {
  left: 60px;
  transform: translateX(-50%);

  font-size: 12px;
  padding: 6px 8px;
}

.header-nine-dot-tooltip :deep(.tooltip-content) .tooltip-arrow {
  left: 0px;
  transform: translateX(16px);
}

/* #endregion: HEADER NINEDOT TOOLTIP CONTENT */

/* #region: HEADER LEFT PAYROLL ICON */
.icon-payroll-area {
  height: 32px;
}

.icon-payroll-logo-area {
  width: 32px;
  height: 32px;
}

.payroll-text {
  margin-left: 12px;
  color: #000;
  line-height: 1.5;
  letter-spacing: 0.5px;
}

/* #endregion: HEADER LEFT PAYROLL ICON */

/* #region: HEADER RIGHT */

/* Header right */
.header .header-right {
  height: 48px;
  margin-right: 5px;
}

.header-website-recruitment-module {
  padding-right: 12px;
}

.header-website-recruitment-module:hover,
.header-website-recruitment-module:hover .text-website-recruitment {
  color: #1a73e8;
  cursor: pointer;
}

.header-button-circle {
  padding: 4px;
  border-radius: 100%;
  margin-left: 12px;
}

.header-button-circle:hover {
  background-color: #ccc;
  cursor: pointer;
}

.header-circle-avatar {
  width: 32px;
  height: 32px;
  border-radius: 100%;
  margin-left: 16px;
  margin-right: 12px;
}

.header-avatar-image {
  width: 100%;
  height: 100%;
  border-radius: 100%;
}

.header-circle-avatar:hover {
  cursor: pointer;
}

.text-website-recruitment {
  font-weight: 400;
  font-size: 14px;
  color: #202934;
  margin-left: 8px;
  margin-bottom: 1px;
}

.icon-header-store {
  width: 24px;
  height: 24px;
  margin-left: 16px;
}

.icon-header-add-new-icon {
  width: 24px;
  height: 24px;
}

.icon-header-notification-bell {
  width: 24px;
  height: 24px;
}

.icon-add-candidate {
  width: 20px;
  height: 20px;
  mask-position: -20px -656px;
  background-color: #fff;
  margin-bottom: 1px;
}

.icon-add-candidate:hover {
  cursor: pointer;
}

.text-add-candidate {
  padding-left: 8px;
  font-weight: 500;
  font-size: 14px !important;
  color: #ffffff !important;
}

.icon-ac-dropdown {
  width: 16px;
  height: 16px;
  min-width: 16px;
  mask-position: -32px -48px;
  background-color: #fff;
}
/* #endregion: HEADER RIGHT */
</style>
