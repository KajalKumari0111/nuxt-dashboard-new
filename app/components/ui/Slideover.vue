<script setup lang="ts">
import {
  DialogRoot,
  DialogPortal,
  DialogOverlay,
  DialogContent,
  DialogTitle,
  DialogClose
} from 'reka-ui'

const open = defineModel<boolean>('open', { default: false })

defineProps<{
  title?: string
}>()
</script>

<template>
  <DialogRoot v-model:open="open">
    <DialogPortal>
      <DialogOverlay class="fixed inset-0 z-50 bg-gray-900/50 backdrop-blur-sm transition-opacity" />
      <DialogContent
        class="fixed inset-y-0 right-0 z-50 w-full max-w-md bg-white dark:bg-gray-900 shadow-xl sm:rounded-l-2xl border-l border-gray-200 dark:border-gray-800 focus:outline-none transition-transform duration-300 data-[state=open]:translate-x-0 data-[state=closed]:translate-x-full flex flex-col"
      >
        <div class="flex items-center justify-between px-6 py-4 border-b border-gray-200 dark:border-gray-800">
          <DialogTitle class="text-lg font-semibold text-gray-900 dark:text-white">
            <slot name="title">
              {{ title }}
            </slot>
          </DialogTitle>
          <DialogClose as-child>
            <button class="text-gray-400 hover:text-gray-500 focus:outline-none focus:ring-2 focus:ring-primary-500 rounded-full p-1 transition-colors">
              <span class="sr-only">Close</span>
              <UIcon name="i-lucide-x" class="w-5 h-5" />
            </button>
          </DialogClose>
        </div>

        <div class="flex-1 overflow-y-auto px-6 py-4">
          <slot />
        </div>
      </DialogContent>
    </DialogPortal>
  </DialogRoot>
</template>
