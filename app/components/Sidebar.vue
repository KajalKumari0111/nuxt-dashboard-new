<script setup lang="ts">
import { ref, computed, watch } from 'vue'
import {
  SearchIcon,
  HomeIcon,
  InboxIcon,
  UsersIcon,
  SettingsIcon,
  MessageCircleIcon,
  InfoIcon,
  ChevronDownIcon,
  ChevronRightIcon,
  GithubIcon,
  MonitorIcon,
  SunIcon,
  MoonIcon,
  XIcon
} from 'lucide-vue-next'
import { UiDialog } from '#components'
import { useRoute, useRouter } from 'vue-router'

const route = useRoute()
const router = useRouter()
const colorMode = useColorMode()

const { isSidebarCollapsed } = useDashboard()

const isSearchOpen = ref(false)
const searchQuery = ref('')
const activeIndex = ref(0)

const navigation = [
  { name: 'Home', to: '/', icon: HomeIcon },
  { name: 'Inbox', to: '/inbox', icon: InboxIcon, count: '4' },
  { name: 'Customers', to: '/customers', icon: UsersIcon }
]

const settingsNavigation = [
  { name: 'General', to: '/settings' },
  { name: 'Members', to: '/settings/members' },
  { name: 'Notifications', to: '/settings/notifications' },
  { name: 'Security', to: '/settings/security' }
]

const bottomNavigation = [
  { name: 'Feedback', to: '#', icon: MessageCircleIcon },
  { name: 'Help & Support', to: '#', icon: InfoIcon }
]

const isSettingsOpen = ref(true)

interface CommandItem {
  label: string
  icon?: unknown
  to?: string
  hasSubmenu?: boolean
  external?: boolean
  theme?: string
}

interface CommandGroup {
  id: string
  label: string
  items: CommandItem[]
}

// Command Palette Groups
const commandGroups: CommandGroup[] = [
  {
    id: 'goto',
    label: 'Go to',
    items: [
      { label: 'Home', icon: HomeIcon, to: '/' },
      { label: 'Inbox', icon: InboxIcon, to: '/inbox' },
      { label: 'Customers', icon: UsersIcon, to: '/customers' },
      { label: 'Settings', icon: SettingsIcon, to: '/settings', hasSubmenu: true }
    ]
  },
  {
    id: 'code',
    label: 'Code',
    items: [
      { label: 'View page source', icon: GithubIcon, to: 'https://github.com/KajalKumari0111/nuxt-dashboard', external: true }
    ]
  },
  {
    id: 'theme',
    label: 'Theme',
    items: [
      { label: 'System', icon: MonitorIcon, theme: 'system' },
      { label: 'Light', icon: SunIcon, theme: 'light' },
      { label: 'Dark', icon: MoonIcon, theme: 'dark' }
    ]
  }
]

const filteredGroups = computed(() => {
  const query = searchQuery.value.trim().toLowerCase()
  if (!query) return commandGroups

  return commandGroups.map((group) => {
    return {
      ...group,
      items: group.items.filter(item => item.label.toLowerCase().includes(query))
    }
  }).filter(group => group.items.length > 0)
})

const flatItems = computed(() => {
  return filteredGroups.value.flatMap(group => group.items)
})

watch(searchQuery, () => {
  activeIndex.value = 0
})

const handleKeyDown = (e: KeyboardEvent) => {
  if (e.key === 'ArrowDown') {
    e.preventDefault()
    if (flatItems.value.length > 0) {
      activeIndex.value = (activeIndex.value + 1) % flatItems.value.length
    }
  } else if (e.key === 'ArrowUp') {
    e.preventDefault()
    if (flatItems.value.length > 0) {
      activeIndex.value = (activeIndex.value - 1 + flatItems.value.length) % flatItems.value.length
    }
  } else if (e.key === 'Enter') {
    e.preventDefault()
    const activeItem = flatItems.value[activeIndex.value]
    if (activeItem) {
      executeItem(activeItem)
    }
  }
}

const executeItem = (item: CommandItem) => {
  if (item.to) {
    if (item.external) {
      window.open(item.to, '_blank')
    } else {
      router.push(item.to)
    }
  } else if (item.theme) {
    colorMode.preference = item.theme
  }
  isSearchOpen.value = false
  searchQuery.value = ''
}
</script>

<template>
  <aside
    class="flex flex-col border-r border-slate-200 dark:border-slate-800 bg-slate-50/50 dark:bg-slate-900/50 h-screen sticky top-0 transition-all duration-300 ease-in-out shrink-0"
    :class="isSidebarCollapsed ? 'w-[64px]' : 'w-64'"
  >
    <div class="h-16 flex items-center px-4 shrink-0 justify-center">
      <TeamsMenu class="w-full" :collapsed="isSidebarCollapsed" />
    </div>

    <div class="flex-1 flex flex-col overflow-y-auto py-2 px-4 space-y-4 no-scrollbar">
      <button
        class="flex items-center gap-2 text-slate-500 bg-transparent hover:bg-slate-200 dark:hover:bg-slate-800 rounded-md border border-slate-200 dark:border-slate-700 transition-colors"
        :class="isSidebarCollapsed ? 'w-8 h-8 p-0 justify-center mx-auto border-none' : 'w-full px-2.5 py-1.5 text-sm'"
        @click="isSearchOpen = true"
      >
        <SearchIcon class="w-4 h-4 shrink-0" />
        <span v-if="!isSidebarCollapsed">Search...</span>
        <span v-if="!isSidebarCollapsed" class="ml-auto flex items-center gap-0.5">
          <kbd class="px-1 text-[10px] font-sans rounded-sm border border-slate-200 dark:border-slate-700 bg-slate-100 dark:bg-slate-800">⌘</kbd>
          <kbd class="px-1 text-[10px] font-sans rounded-sm border border-slate-200 dark:border-slate-700 bg-slate-100 dark:bg-slate-800">K</kbd>
        </span>
      </button>

      <nav class="space-y-0.5">
        <NuxtLink
          v-for="item in navigation"
          :key="item.name"
          :to="item.to"
          class="flex items-center gap-2.5 rounded-md transition-colors text-sm font-medium"
          :class="[
            route.path === item.to || (route.path === '/customers' && item.name === 'Customers')
              ? 'text-primary-600 dark:text-primary-400 bg-slate-100 dark:bg-slate-800'
              : 'text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-slate-50 hover:bg-slate-100 dark:hover:bg-slate-800',
            isSidebarCollapsed ? 'w-8 h-8 p-0 justify-center mx-auto' : 'px-2.5 py-1.5'
          ]"
        >
          <component :is="item.icon" class="w-5 h-5 flex-shrink-0" :class="route.path === item.to || (route.path === '/customers' && item.name === 'Customers') ? 'text-primary-600 dark:text-primary-400' : 'text-slate-400'" />
          <span v-if="!isSidebarCollapsed" class="flex-1">{{ item.name }}</span>
          <span v-if="item.count && !isSidebarCollapsed" class="bg-slate-200 dark:bg-slate-800 text-slate-700 dark:text-slate-300 py-0.5 px-1.5 rounded-md border border-slate-300 dark:border-slate-700 text-[10px] leading-3 font-semibold">
            {{ item.count }}
          </span>
        </NuxtLink>

        <div v-if="!isSidebarCollapsed">
          <button
            class="w-full flex items-center gap-2.5 px-2.5 py-1.5 rounded-md transition-colors text-sm font-medium text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-slate-50 hover:bg-slate-100 dark:hover:bg-slate-800"
            @click="isSettingsOpen = !isSettingsOpen"
          >
            <SettingsIcon class="w-5 h-5 flex-shrink-0 text-slate-400" />
            <span class="flex-1 text-left">Settings</span>
            <ChevronDownIcon
              class="w-4 h-4 transition-transform duration-200"
              :class="isSettingsOpen ? 'rotate-180' : ''"
            />
          </button>

          <div v-show="isSettingsOpen" class="pl-9 mt-0.5 space-y-0.5 border-l border-slate-200 dark:border-slate-800 ml-[18px]">
            <NuxtLink
              v-for="item in settingsNavigation"
              :key="item.name"
              :to="item.to"
              class="block px-2.5 py-1.5 rounded-md transition-colors text-sm font-medium"
              :class="[
                route.path === item.to
                  ? 'text-slate-900 dark:text-slate-50 bg-slate-200 dark:bg-slate-800'
                  : 'text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-slate-50 hover:bg-slate-100 dark:hover:bg-slate-800'
              ]"
            >
              {{ item.name }}
            </NuxtLink>
          </div>
        </div>
        <NuxtLink
          v-else
          to="/settings"
          class="flex items-center gap-2.5 rounded-md transition-colors text-sm font-medium w-8 h-8 p-0 justify-center mx-auto"
          :class="[
            route.path.startsWith('/settings')
              ? 'text-primary-600 dark:text-primary-400 bg-slate-100 dark:bg-slate-800'
              : 'text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-slate-50 hover:bg-slate-100 dark:hover:bg-slate-800'
          ]"
        >
          <SettingsIcon class="w-5 h-5 flex-shrink-0 text-slate-400" />
        </NuxtLink>
      </nav>
    </div>

    <div class="px-4 pb-2">
      <nav class="space-y-0.5">
        <NuxtLink
          v-for="item in bottomNavigation"
          :key="item.name"
          :to="item.to"
          class="flex items-center gap-2.5 rounded-md transition-colors text-sm font-medium text-slate-600 dark:text-slate-400 hover:text-slate-900 dark:hover:text-slate-50 hover:bg-slate-100 dark:hover:bg-slate-800"
          :class="isSidebarCollapsed ? 'w-8 h-8 p-0 justify-center mx-auto' : 'px-2.5 py-1.5'"
        >
          <component :is="item.icon" class="w-5 h-5 flex-shrink-0 text-slate-400" />
          <span v-if="!isSidebarCollapsed" class="flex-1">{{ item.name }}</span>
        </NuxtLink>
      </nav>
    </div>

    <div class="p-2 border-t border-slate-200 dark:border-slate-800 shrink-0">
      <UserMenu class="w-full" :collapsed="isSidebarCollapsed" />
    </div>

    <UiDialog v-model:open="isSearchOpen">
      <template #title>
        <span class="sr-only">Command Palette</span>
      </template>

      <div class="flex flex-col max-h-[500px]" @keydown="handleKeyDown">
        <!-- Input section -->
        <div class="relative flex items-center border-b border-gray-100 dark:border-gray-800 px-4 py-3">
          <SearchIcon class="w-5 h-5 text-gray-400 dark:text-gray-500 mr-3 shrink-0" />
          <input
            ref="inputRef"
            v-model="searchQuery"
            type="text"
            placeholder="Type a command or search..."
            class="w-full bg-transparent border-none outline-none text-gray-900 dark:text-gray-50 placeholder-gray-400 dark:placeholder-gray-500 text-sm focus:ring-0 focus:outline-none focus:border-none p-0"
            autofocus
          >
          <button
            class="text-gray-400 hover:text-gray-600 dark:hover:text-gray-300 transition-colors ml-2"
            @click="isSearchOpen = false"
          >
            <XIcon class="w-4 h-4" />
          </button>
        </div>

        <!-- Scrollable content -->
        <div class="flex-1 overflow-y-auto p-2 space-y-4">
          <template v-if="flatItems.length > 0">
            <div
              v-for="group in filteredGroups"
              :key="group.id"
              class="space-y-1"
            >
              <!-- Group Label -->
              <div class="px-3 py-1 text-xs font-semibold text-gray-400 dark:text-gray-500 tracking-wider">
                {{ group.label }}
              </div>

              <!-- Group Items -->
              <div
                v-for="item in group.items"
                :key="item.label"
                class="flex items-center gap-3 px-3 py-2 text-sm rounded-md cursor-pointer transition-colors outline-none"
                :class="activeIndex === flatItems.indexOf(item)
                  ? 'bg-slate-100 dark:bg-slate-800 text-gray-950 dark:text-white'
                  : 'text-gray-700 dark:text-gray-300 hover:bg-slate-50 dark:hover:bg-slate-800/40'"
                @click="executeItem(item)"
                @mouseenter="activeIndex = flatItems.indexOf(item)"
              >
                <component
                  :is="item.icon"
                  class="w-4 h-4 shrink-0"
                  :class="activeIndex === flatItems.indexOf(item)
                    ? 'text-gray-950 dark:text-white'
                    : 'text-gray-400 dark:text-gray-500'"
                />

                <span class="flex-1 truncate">{{ item.label }}</span>

                <ChevronRightIcon
                  v-if="item.hasSubmenu"
                  class="w-4 h-4 text-gray-400 dark:text-gray-500 shrink-0 ml-auto"
                />
              </div>
            </div>
          </template>

          <div v-else class="text-sm text-gray-500 dark:text-gray-400 text-center py-8">
            No results found
          </div>
        </div>
      </div>
    </UiDialog>
  </aside>
</template>
