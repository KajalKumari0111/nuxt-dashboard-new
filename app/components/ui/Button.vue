<script setup lang="ts">
import { computed } from 'vue'

const props = defineProps<{
  label?: string
  icon?: string
  trailingIcon?: string
  type?: 'button' | 'submit' | 'reset'
  color?: 'primary' | 'white' | 'gray' | 'neutral' | 'error' | 'black'
  variant?: 'solid' | 'outline' | 'ghost' | 'soft' | 'link'
  size?: 'xs' | 'sm' | 'md' | 'lg' | 'xl'
  block?: boolean
  disabled?: boolean
  avatar?: { src: string, alt?: string, size?: '2xs' | 'xs' | 'sm' | 'md' | 'lg' | 'xl' | '2xl' | '3xl', [key: string]: unknown }
}>()

const baseClasses = 'inline-flex items-center justify-center font-medium transition-colors focus:outline-none focus:ring-2 focus:ring-offset-2 disabled:opacity-50 disabled:cursor-not-allowed'

const sizeClasses = computed(() => {
  switch (props.size) {
    case 'xs': return 'px-2 py-1 text-xs gap-1 rounded'
    case 'sm': return 'px-2.5 py-1.5 text-sm gap-1.5 rounded-md'
    case 'lg': return 'px-4 py-2.5 text-base gap-2 rounded-lg'
    case 'xl': return 'px-5 py-3 text-lg gap-2.5 rounded-lg'
    case 'md':
    default:
      return 'px-3 py-2 text-sm gap-2 rounded-md'
  }
})

const colorVariantClasses = computed(() => {
  const c = props.color || 'primary'
  const v = props.variant || 'solid'

  if (v === 'solid') {
    if (c === 'primary') return 'bg-primary-500 hover:bg-primary-600 text-white focus:ring-primary-500 border border-transparent'
    if (c === 'white') return 'bg-white hover:bg-gray-50 text-gray-900 border border-gray-200 focus:ring-gray-200'
    if (c === 'gray' || c === 'neutral') return 'bg-gray-100 hover:bg-gray-200 text-gray-900 border border-transparent focus:ring-gray-200'
    if (c === 'error') return 'bg-red-500 hover:bg-red-600 text-white border border-transparent focus:ring-red-500'
    if (c === 'black') return 'bg-gray-900 hover:bg-gray-800 text-white border border-transparent focus:ring-gray-900'
  }

  if (v === 'outline') {
    if (c === 'primary') return 'bg-transparent text-primary-600 border border-primary-600 hover:bg-primary-50 focus:ring-primary-500'
    if (c === 'gray' || c === 'neutral') return 'bg-transparent text-gray-700 border border-gray-300 hover:bg-gray-50 focus:ring-gray-200'
    if (c === 'error') return 'bg-transparent text-red-600 border border-red-600 hover:bg-red-50 focus:ring-red-500'
  }

  if (v === 'ghost') {
    if (c === 'primary') return 'bg-transparent text-primary-600 hover:bg-primary-50 focus:ring-primary-500 border border-transparent'
    if (c === 'gray' || c === 'neutral') return 'bg-transparent text-gray-600 hover:text-gray-900 hover:bg-gray-100 focus:ring-gray-200 border border-transparent'
    if (c === 'error') return 'bg-transparent text-red-600 hover:bg-red-50 focus:ring-red-500 border border-transparent'
  }

  if (v === 'soft') {
    if (c === 'primary') return 'bg-primary-50 text-primary-600 hover:bg-primary-100 focus:ring-primary-500 border border-transparent'
    if (c === 'gray' || c === 'neutral') return 'bg-gray-50 text-gray-600 hover:bg-gray-100 focus:ring-gray-200 border border-transparent'
    if (c === 'error') return 'bg-red-50 text-red-600 hover:bg-red-100 focus:ring-red-500 border border-transparent'
  }

  if (v === 'link') {
    if (c === 'primary') return 'bg-transparent text-primary-600 hover:underline focus:ring-primary-500 border border-transparent px-0 py-0'
    if (c === 'gray' || c === 'neutral') return 'bg-transparent text-gray-500 hover:text-gray-900 hover:underline focus:ring-gray-200 border border-transparent px-0 py-0'
  }

  return 'bg-primary-500 hover:bg-primary-600 text-white'
})

const iconSizeClasses = computed(() => {
  switch (props.size) {
    case 'xs': return 'w-3 h-3'
    case 'sm': return 'w-4 h-4'
    case 'lg': return 'w-6 h-6'
    case 'xl': return 'w-7 h-7'
    case 'md':
    default: return 'w-5 h-5'
  }
})
</script>

<template>
  <button
    :type="type || 'button'"
    :disabled="disabled"
    :class="[
      baseClasses,
      sizeClasses,
      colorVariantClasses,
      block ? 'w-full' : ''
    ]"
  >
    <UIcon
      v-if="icon"
      :name="icon"
      :class="iconSizeClasses"
      class="shrink-0"
    />
    <UiAvatar
      v-else-if="avatar"
      v-bind="avatar"
      :size="avatar.size || (size === 'xs' || size === 'sm' ? 'sm' : 'md')"
      class="shrink-0"
    />
    <slot>
      <span v-if="label" class="flex-1 text-left truncate">{{ label }}</span>
    </slot>
    <UIcon
      v-if="trailingIcon"
      :name="trailingIcon"
      :class="iconSizeClasses"
      class="shrink-0"
    />
  </button>
</template>
