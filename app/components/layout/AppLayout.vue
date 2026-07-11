<template>
  <div class="flex h-screen bg-[#111827]">
    <AppSidebar />

    <div class="flex-1 flex flex-col overflow-hidden">
      <AppHeader />
      <DashboardContent />
    </div>
  </div>
</template>

<script setup>
import AppSidebar from "./AppSidebar.vue"
import AppHeader from "./AppHeader.vue"
import DashboardContent from "./DashboardContent.vue"
</script>