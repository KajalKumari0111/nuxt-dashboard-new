<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  variant?: 'solid' | 'subtle' | 'outline'
  ui?: {
    root?: string
    header?: string
    body?: string
    footer?: string
  }
}>()

const baseClasses = 'rounded-lg border bg-white dark:bg-gray-900 shadow-sm'

const variantClasses = computed(() => {
  if (props.variant === 'subtle') {
    return 'bg-gray-50 dark:bg-gray-800/50 border-transparent shadow-none'
  }
  if (props.variant === 'outline') {
    return 'border-gray-200 dark:border-gray-800 shadow-none'
  }
  return 'border-gray-200 dark:border-gray-800'
})
</script>

<template>
  <div :class="[baseClasses, variantClasses, ui?.root]">
    <div v-if="$slots.header" :class="['px-4 py-4 sm:px-6 border-b border-gray-200 dark:border-gray-800', ui?.header]">
      <slot name="header" />
    </div>

    <div :class="['px-4 py-4 sm:px-6', ui?.body]">
      <slot />
    </div>

    <div v-if="$slots.footer" :class="['px-4 py-4 sm:px-6 border-t border-gray-200 dark:border-gray-800', ui?.footer]">
      <slot name="footer" />
    </div>
  </div>
</template>
