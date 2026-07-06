<script setup lang="ts">
import { sub } from 'date-fns'
import type { DropdownMenuItem } from '@nuxt/ui'
import type { Period, Range } from '~/types'

const { isNotificationsSlideoverOpen } = useDashboard()

const items = [[{
  label: 'New mail',
  icon: 'i-lucide-send',
  to: '/inbox'
}, {
  label: 'New customer',
  icon: 'i-lucide-user-plus',
  to: '/customers'
}]] satisfies DropdownMenuItem[][]

const range = shallowRef<Range>({
  start: sub(new Date(), { days: 14 }),
  end: new Date()
})
const period = ref<Period>('daily')
</script>

<template>
  <div class="flex flex-col flex-1 h-full w-full">
    <UiNavbar title="Home">
      <template #right>
        <UiButton
          color="neutral"
          variant="ghost"
          class="relative !p-2"
          @click="isNotificationsSlideoverOpen = true"
        >
          <UiChip color="error" inset :show="true">
            <UIcon name="i-lucide-bell" class="w-5 h-5" />
          </UiChip>
        </UiButton>

        <UiDropdownMenu :items="items" :content="{ align: 'end' }">
          <UiButton icon="i-lucide-plus" size="md" class="rounded-full !p-2 w-9 h-9 flex items-center justify-center" />
        </UiDropdownMenu>
      </template>
    </UiNavbar>

    <div class="flex items-center gap-3 px-4 sm:px-6 py-3 border-b border-gray-200 dark:border-gray-800 shrink-0">
      <HomeDateRangePicker v-model="range" class="-ms-1" />
      <HomePeriodSelect v-model="period" :range="range" />
    </div>

    <div class="flex-1 overflow-y-auto px-4 sm:px-6 py-6 flex flex-col gap-6">
      <HomeStats :period="period" :range="range" />
      <HomeChart :period="period" :range="range" />
      <HomeSales :period="period" :range="range" />
    </div>
  </div>
</template>
