<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  label?: string | number
  color?: 'primary' | 'success' | 'error' | 'warning' | 'neutral'
  variant?: 'solid' | 'subtle' | 'outline'
}>()

const baseClasses = 'inline-flex items-center px-2 py-0.5 rounded text-xs font-medium'

const colorVariantClasses = computed(() => {
  const c = props.color || 'primary'
  const v = props.variant || 'solid'

  if (v === 'solid') {
    if (c === 'primary') return 'bg-primary-500 text-white'
    if (c === 'success') return 'bg-green-500 text-white'
    if (c === 'error') return 'bg-red-500 text-white'
    if (c === 'warning') return 'bg-yellow-500 text-white'
    if (c === 'neutral') return 'bg-gray-500 text-white'
  }

  if (v === 'subtle') {
    if (c === 'primary') return 'bg-primary-50 text-primary-700 ring-1 ring-inset ring-primary-600/20'
    if (c === 'success') return 'bg-green-50 text-green-700 ring-1 ring-inset ring-green-600/20'
    if (c === 'error') return 'bg-red-50 text-red-700 ring-1 ring-inset ring-red-600/10'
    if (c === 'warning') return 'bg-yellow-50 text-yellow-800 ring-1 ring-inset ring-yellow-600/20'
    if (c === 'neutral') return 'bg-gray-50 text-gray-600 ring-1 ring-inset ring-gray-500/10'
  }

  if (v === 'outline') {
    if (c === 'primary') return 'text-primary-700 ring-1 ring-inset ring-primary-600'
    if (c === 'success') return 'text-green-700 ring-1 ring-inset ring-green-600'
    if (c === 'error') return 'text-red-700 ring-1 ring-inset ring-red-600'
    if (c === 'warning') return 'text-yellow-800 ring-1 ring-inset ring-yellow-600'
    if (c === 'neutral') return 'text-gray-600 ring-1 ring-inset ring-gray-500'
  }

  return 'bg-primary-100 text-primary-800'
})
</script>

<template>
  <span :class="[baseClasses, colorVariantClasses]">
    <slot>
      <span v-if="label !== undefined">{{ label }}</span>
    </slot>
  </span>
</template>
