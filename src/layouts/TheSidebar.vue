<template>
  <!-- SIDEBAR ROOT -->
  <div
    class="sidebar display-flex flex-column gap-8"
    :class="{ collapsed: isCollapsed }"
  >
    <!-- MENU LIST -->
    <div v-for="item in menuItems" :key="item.key" class="menu-wrapper">
      <!-- #REGION: MENU ITEM -->
      <div
        class="menu-item display-flex items-center"
        :class="[
          isCollapsed ? 'menu-item-collapsed' : 'menu-item',
          {
            'is-expanded': !isCollapsed,
            active: isActive(item),
            'no-letter-spacing': item.noLetterSpacing,
          },
        ]"
        @click="toggleSub(item.key)"
      >
        <!-- #REGION: MENU LEFT -->
        <div class="menu-left display-flex items-center">
          <!-- #REGION: COLLAPSED-VIEW -->
          <MsTooltip v-if="isCollapsed" variant="sidebar">
            <template #trigger>
              <div class="menu-icon-collapsed">
                <div :class="item.icon"></div>
              </div>
            </template>
            {{ item.label }}
          </MsTooltip>
          <!-- #ENDREGION -->

          <!-- #REGION: EXPANDED VIEW -->
          <template v-else>
            <div class="menu-icon">
              <div :class="item.icon"></div>
            </div>

            <span class="menu-label">
              {{ item.label }}
            </span>
          </template>
          <!-- ENDREGION -->
        </div>

        <!-- #REGION: ARROW RIGHT -->
        <span v-if="item.children && !isCollapsed" class="menu-arrow">
          <div class="menu-more-icon icon icon-sb-dropdown"></div>
        </span>
        <!-- #ENDREGION -->
      </div>

      <!-- #REGION: SUBMENU -->
      <MsSubSidebar
        v-if="item.children && openKeys.includes(item.key) && !isCollapsed"
      >
        <div
          v-for="child in item.children"
          :key="child.key"
          class="sub-menu-item"
        >
          <RouterLink v-if="child.to" :to="child.to" class="sub-menu-link">
            {{ child.label }}
          </RouterLink>

          <div v-else>
            {{ child.label }}
          </div>
        </div>
      </MsSubSidebar>
      <!-- #ENDREGION -->
    </div>

    <!-- #REGION: SPACER -->
    <div class="flex-1"></div>
    <!-- #ENDREGION -->

    <!-- #REGION: TOGGLE BUTTON -->
    <div
      class="toggle-wrapper"
      :class="isCollapsed ? 'toggle-collapsed' : 'toggle-expanded'"
    >
      <!-- COLLAPSED -->
      <MsTooltip v-if="isCollapsed" variant="sidebar">
        <template #trigger>
          <div class="menu-item-collapsed toggle-item" @click="toggleSidebar">
            <div class="menu-icon-collapsed">
              <div class="icon icon-sb-toggle"></div>
            </div>
          </div>
        </template>
        Mở rộng
      </MsTooltip>

      <!-- EXPANDED -->
      <div v-else class="toggle-btn toggle-item" @click="toggleSidebar">
        <div
          class="toggle-wrapper-button display-flex items-center justify-center"
        >
          <div class="icon icon-sb-toggle mr-8"></div>
          <span class="fs-14">Thu gọn</span>
        </div>
      </div>
    </div>
    <!-- #ENDREGION -->
  </div>
</template>

<script setup lang="ts">
/* #REGION: SCRIPT SETUP */
import { ref } from "vue";
import { RouterLink } from "vue-router";
import MsSubSidebar from "../components/base/MsSubSidebar.vue";
import MsTooltip from "../components/base/MsTooltip.vue";
/* #ENDREGION */

/* #REGION: STATE */
const isCollapsed = ref(false);
const openKeys = ref<string[]>([]);
const activeKey = ref("dashboard");
/* #ENDREGION */

/* #region: HELPER FUNCTIONS */
const isActive = (item: any) => {
  return item.key === activeKey.value;
};
/* #endregion */

/* #REGION: MENU DATA */
const menuItems = [
  {
    key: "dashboard",
    label: "Tổng quan",
    icon: "icon icon-sb-dashboard",
  },
  {
    key: "salary",
    label: "Thành phần lương",
    icon: "icon icon-sb-salary",
  },
  {
    key: "template",
    label: "Mẫu bảng lương",
    icon: "icon icon-sb-salary-template",
  },
  {
    key: "data",
    label: "Dữ liệu tính lương",
    icon: "icon icon-sb-salary-data-set",
    noLetterSpacing: true,
    children: [
      {
        key: "calc",
        label: "Tính lương",
        to: "/payroll/calc",
      },
      {
        key: "pay",
        label: "Chi trả",
        to: "/payroll/pay",
      },
    ],
  },
  {
    key: "salary-table",
    label: "Tính lương",
    icon: "icon icon-sb-salary-table",
    children: [
      {
        key: "calc",
        label: "Tính lương",
        to: "/payroll/calc",
      },
      {
        key: "pay",
        label: "Chi trả",
        to: "/payroll/pay",
      },
    ],
  },
  {
    key: "payment",
    label: "Chi trả",
    icon: "icon icon-sb-salary-payment",
    children: [
      {
        key: "calc",
        label: "Tính lương",
        to: "/payroll/calc",
      },
      {
        key: "pay",
        label: "Chi trả",
        to: "/payroll/pay",
      },
    ],
  },
  {
    key: "report",
    label: "Báo cáo",
    icon: "icon icon-sb-salary-report",
    children: [
      {
        key: "r1",
        label: "Tổng hợp thu nhập nhân viên",
        to: "/report/income-summary",
      },
      {
        key: "r2",
        label: "Thống kê lương theo thời gian",
        to: "/report/salary-by-time",
      },
      {
        key: "r3",
        label: "Phân tích cơ cấu thu nhập",
        to: "/report/structure",
      },
    ],
  },
  {
    key: "setting",
    label: "Thiết lập",
    icon: "icon icon-sb-salary-setup",
    children: [
      {
        key: "calc",
        label: "Tính lương",
        to: "/payroll/calc",
      },
      {
        key: "pay",
        label: "Chi trả",
        to: "/payroll/pay",
      },
    ],
  },
];
/* #ENDREGION */

/* #REGION: ACTIONS */
const toggleSidebar = () => {
  isCollapsed.value = !isCollapsed.value;
  if (isCollapsed.value) {
    openKeys.value = [];
  }
};

const toggleSub = (key: string) => {
  if (openKeys.value.includes(key)) {
    openKeys.value = openKeys.value.filter((k) => k !== key);
  } else {
    openKeys.value.push(key);
  }
};
/* #ENDREGION */
</script>

<style scoped>
/* #REGION: SIDEBAR */
.sidebar {
  padding-top: 24px !important;
  background: #161a17;
  color: #fff;
  display: inline-flex;
  flex-direction: column;
  align-items: flex-start;
  inline-size: fit-content;
  transition: width 0.25s ease;
}

/* #REGION: MENU WRAPPER */
.sidebar:not(.collapsed) .menu-wrapper {
  padding: 0 12px;
}

/* #REGION: MENU ITEM */

/* EXPANDED */
.menu-item {
  height: 36px;
  width: 196px;
  padding: 0 12px;
  display: flex;
  align-items: center;
  box-sizing: border-box;
  gap: 8px;
  border-radius: 8px;
  cursor: pointer;
}

.menu-item.is-expanded {
  justify-content: space-between;
}
.menu-item:hover {
  background: rgba(52, 176, 87, 0.25);
}
/* #ENDREGION */

/* REGION: MENU ITEM COLLAPSED */
.menu-item-collapsed {
  height: 36px;
  width: auto;
  padding: 8px;
  margin-left: 12px;
  margin-right: 12px;
  display: flex;
  align-items: center;
  justify-content: center;
  box-sizing: border-box;
  gap: 0;
  border-radius: 8px;
  cursor: pointer;
  background: transparent;
}

.menu-item-collapsed:hover {
  background: rgba(52, 176, 87, 0.25);
}
/* #ENDREGION */

/* #region: ICON/ MENUITEM HOVER */
.menu-icon,
.menu-icon-collapsed {
  width: 20px;
  height: 20px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: 6px;
  transition: background-color 0.15s ease;
}

.menu-item:hover .menu-icon > .icon,
.menu-item.active .menu-icon > .icon,
.menu-item-collapsed:hover .menu-icon-collapsed > .icon,
.menu-item-collapsed.active .menu-icon-collapsed > .icon {
  background-color: #ffffff;
}

.menu-item:hover .menu-label,
.menu-item.active .menu-label {
  color: #ffffff;
}
/* #endregion */

/* #REGION: ICON */
.menu-icon {
  width: 20px;
  height: 20px;
  margin-right: 8px;
  display: flex;
  align-items: center;
  justify-content: center;
}

.menu-icon-collapsed {
  width: 20px;
  height: 20px;
}

/* #REGION: LABEL & ARROW */
.menu-label {
  color: #ffffffb2;
  font-size: 14px;
  letter-spacing: 0.22px;
}

.menu-arrow {
  font-size: 12px;
}

.menu-item.no-letter-spacing .menu-label {
  letter-spacing: normal;
}

/* #REGION: ACTIVE */
.menu-item.active {
  background: #34b057;
}
.menu-item.active .menu-label {
  color: #ffffff;
}
.menu-item.active .menu-icon {
  filter: brightness(1.2);
}

/* #REGION: COLLAPSED */
.sidebar.collapsed .menu-item {
  width: auto;
  justify-content: center;
  gap: 0;
}

.sidebar.collapsed .menu-item:not(.active),
.sidebar.collapsed .menu-item-collapsed:not(.active) {
  /* background: transparent; */
}

.sidebar.collapsed .menu-label,
.sidebar.collapsed .menu-arrow {
  display: none !important;
}
.sidebar.collapsed .menu-item:hover {
  background: rgba(52, 176, 87, 0.25);
}

.menu-item.active,
.menu-item-collapsed.active {
  background-color: #34b057;
}

/* #REGION: SUB MENU */
.sub-menu {
  margin-left: 32px;
  margin-top: 4px;
  background: #020617;
  border-radius: 8px;
}
.sub-menu-item {
  padding: 8px 12px;
  font-size: 14px;
}
.sub-menu-item:hover {
  background: #1e293b;
}

/* #REGION: TOGGLE */
.toggle-btn {
  text-align: center;
  cursor: pointer;
}

/* #REGION: MENU MORE ICON */
.menu-more-icon {
  width: 20px;
  height: 20px;
  border-radius: 6px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background-color 0.15s ease;
}

/* hover + active */
.menu-item:hover .menu-more-icon,
.menu-item.active .menu-more-icon {
  background-color: #ffffff;
}

.menu-item:hover .menu-more-icon.icon,
.menu-item.active .menu-more-icon.icon {
  color: #161a17;
}
/* #ENDREGION */

/* #REGION: TOGGLE ITEM */
.toggle-wrapper {
  width: 100%;
  display: flex;
  justify-content: center;
  padding-bottom: 12px;
}

.toggle-item {
  cursor: pointer;
  width: 100%;
  display: flex;
  justify-content: center;
  align-items: center;
}

.toggle-wrapper-button {
  width: calc(100% - 44px);
  height: 36px;
  background: #ffffff14;
  color: #fff;
  border-radius: 8px;
}

.toggle-wrapper-button .icon {
  background-color: #fff;
}

.toggle-wrapper-button:hover {
  background-color: #ffffff1f;
  color: #fff;
}

.toggle-wrapper-button:hover .icon {
  background-color: #fff;
}
/* #ENDREGION */

/* ===== TOGGLE STATES ===== */

/* collapsed */

.toggle-wrapper.toggle-collapsed {
}

.toggle-wrapper.toggle-collapsed .menu-item-collapsed {
  width: 36px;
  height: 36px;
  background-color: #ffffff14;
}

.toggle-wrapper.toggle-collapsed .menu-item-collapsed:hover {
  background: #ffffff1f;
}

.toggle-item .menu-icon-collapsed .icon {
  background-color: #fff;
  transform: rotate(180deg);
}

.toggle-wrapper.toggle-expanded .toggle-wrapper-button {
  background: #ffffff14;
}
</style>
