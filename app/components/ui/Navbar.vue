<script setup lang="ts">
import { PanelLeft } from 'lucide-vue-next'

defineProps<{
  title?: string
  badge?: string | number
}>()

const { isSidebarCollapsed } = useDashboard()
</script>

<template>
  <div class="h-16 flex items-center justify-between px-4 sm:px-6 border-b border-gray-200 dark:border-gray-800 shrink-0">
    <div class="flex items-center gap-3">
      <UiButton
        color="neutral"
        variant="ghost"
        class="!p-1.5 text-gray-500 hover:text-gray-950 dark:text-gray-400 dark:hover:text-white"
        @click="isSidebarCollapsed = !isSidebarCollapsed"
      >
        <PanelLeft class="w-5 h-5" />
      </UiButton>

      <slot name="left" />
      <h1 v-if="title" class="text-xl font-semibold text-gray-900 dark:text-white truncate">
        {{ title }}
      </h1>
      <UiBadge v-if="badge" :label="badge" variant="subtle" />
    </div>

    <div class="flex items-center gap-3">
      <slot name="right" />
    </div>
  </div>
</template>
