<script setup lang="ts">
import { computed, ref, watch } from 'vue'
import { breakpointsTailwind } from '@vueuse/core'
import type { Mail } from '~/types'

const tabItems = [{
  label: 'All',
  value: 'all'
}, {
  label: 'Unread',
  value: 'unread'
}]
const selectedTab = ref('all')

const { data: mails } = await useFetch<Mail[]>('/api/mails', { default: () => [] })

// Filter mails based on the selected tab
const filteredMails = computed(() => {
  if (selectedTab.value === 'unread') {
    return mails.value.filter(mail => !!mail.unread)
  }

  return mails.value
})

const selectedMail = ref<Mail | null>()

const isMailPanelOpen = computed({
  get() {
    return !!selectedMail.value
  },
  set(value: boolean) {
    if (!value) {
      selectedMail.value = null
    }
  }
})

// Reset selected mail if it's not in the filtered mails
watch(filteredMails, () => {
  if (!filteredMails.value.find(mail => mail.id === selectedMail.value?.id)) {
    selectedMail.value = null
  }
})

const breakpoints = useBreakpoints(breakpointsTailwind)
const isMobile = breakpoints.smaller('lg')
</script>

<template>
  <div class="flex flex-1 h-full min-h-0 w-full overflow-hidden">
    <div
      class="flex flex-col border-r border-gray-200 dark:border-gray-800 transition-all duration-200"
      :class="selectedMail ? 'hidden lg:flex lg:w-80 xl:w-96 shrink-0' : 'flex-1'"
    >
      <UiNavbar title="Inbox">
        <template #right>
          <UiBadge :label="filteredMails.length" variant="subtle" />

          <div class="flex bg-gray-100 dark:bg-gray-800 p-0.5 rounded-md text-xs">
            <button
              v-for="tab in tabItems"
              :key="tab.value"
              class="px-2.5 py-1 rounded-sm font-medium transition-colors"
              :class="selectedTab === tab.value ? 'bg-white dark:bg-gray-900 shadow-sm text-gray-900 dark:text-white' : 'text-gray-500 hover:text-gray-700 dark:hover:text-gray-300'"
              @click="selectedTab = tab.value"
            >
              {{ tab.label }}
            </button>
          </div>
        </template>
      </UiNavbar>
      <div class="flex-1 overflow-y-auto">
        <InboxList v-model="selectedMail" :mails="filteredMails" />
      </div>
    </div>

    <div class="flex-1 flex flex-col min-w-0 bg-white dark:bg-gray-950" :class="selectedMail ? 'flex' : 'hidden lg:flex'">
      <InboxMail
        v-if="selectedMail"
        :mail="selectedMail"
        class="flex-1"
        @close="selectedMail = null"
      />
      <div v-else class="flex-1 flex items-center justify-center">
        <UIcon name="i-lucide-inbox" class="w-32 h-32 text-gray-200 dark:text-gray-800" />
      </div>
    </div>
  </div>

  <ClientOnly>
    <UiSlideover v-if="isMobile" v-model:open="isMailPanelOpen" title="Message">
      <InboxMail v-if="selectedMail" :mail="selectedMail" @close="selectedMail = null" />
    </UiSlideover>
  </ClientOnly>
</template>
