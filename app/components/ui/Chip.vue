<script setup lang="ts">
defineProps<{
  show?: boolean
  color?: 'error' | 'success' | 'warning' | 'primary'
  inset?: boolean
}>()
</script>

<template>
  <div class="relative inline-flex">
    <slot />
    <span
      v-if="show"
      class="absolute w-2.5 h-2.5 rounded-full border-2 border-white dark:border-gray-900"
      :class="[
        color === 'error' ? 'bg-red-500'
        : color === 'success' ? 'bg-green-500'
          : color === 'warning' ? 'bg-yellow-500' : 'bg-primary-500',
        inset ? 'right-0 top-0 translate-x-1/4 -translate-y-1/4' : 'right-0 top-0 translate-x-1/2 -translate-y-1/2'
      ]"
    />
  </div>
</template>
