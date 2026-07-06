<script setup lang="ts">
import { useRoute } from 'vue-router'

const route = useRoute()

interface SettingLink {
  label: string
  icon: string
  to: string
  exact?: boolean
  target?: string
}

const links: SettingLink[][] = [[{
  label: 'General',
  icon: 'i-lucide-user',
  to: '/settings',
  exact: true
}, {
  label: 'Members',
  icon: 'i-lucide-users',
  to: '/settings/members'
}, {
  label: 'Notifications',
  icon: 'i-lucide-bell',
  to: '/settings/notifications'
}, {
  label: 'Security',
  icon: 'i-lucide-shield',
  to: '/settings/security'
}], [{
  label: 'Documentation',
  icon: 'i-lucide-book-open',
  to: 'https://ui.nuxt.com/docs/getting-started/installation/nuxt',
  target: '_blank'
}]]
</script>

<template>
  <div class="flex flex-col flex-1 h-full w-full bg-white dark:bg-gray-950">
    <UiNavbar title="Settings" />

    <div class="flex items-center gap-6 px-4 sm:px-6 py-3 border-b border-gray-200 dark:border-gray-800 shrink-0 overflow-x-auto">
      <div class="flex items-center gap-1 flex-1">
        <NuxtLink
          v-for="item in links[0]"
          :key="item.label"
          :to="item.to"
          class="flex items-center gap-2 px-3 py-1.5 text-sm font-medium rounded-md transition-colors"
          :class="route.path === item.to ? 'bg-gray-100 dark:bg-gray-800 text-gray-900 dark:text-white' : 'text-gray-500 hover:text-gray-900 dark:hover:text-white hover:bg-gray-50 dark:hover:bg-gray-800/50'"
        >
          <UIcon v-if="item.icon" :name="item.icon" class="w-4 h-4 shrink-0" />
          {{ item.label }}
        </NuxtLink>
      </div>

      <div class="flex items-center gap-1">
        <NuxtLink
          v-for="item in links[1]"
          :key="item.label"
          :to="item.to"
          :target="item.target"
          class="flex items-center gap-2 px-3 py-1.5 text-sm font-medium rounded-md transition-colors text-gray-500 hover:text-gray-900 dark:hover:text-white hover:bg-gray-50 dark:hover:bg-gray-800/50"
        >
          <UIcon v-if="item.icon" :name="item.icon" class="w-4 h-4 shrink-0" />
          {{ item.label }}
        </NuxtLink>
      </div>
    </div>

    <div class="flex-1 overflow-y-auto p-4 sm:p-6 lg:py-12">
      <div class="flex flex-col gap-4 sm:gap-6 lg:gap-12 w-full lg:max-w-2xl mx-auto">
        <NuxtPage />
      </div>
    </div>
  </div>
</template>
