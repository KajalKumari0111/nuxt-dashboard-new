<script setup lang="ts">
defineProps<{
  src?: string
  alt?: string
  size?: '2xs' | 'xs' | 'sm' | 'md' | 'lg' | 'xl' | '2xl' | '3xl'
}>()
</script>

<template>
  <div
    class="relative inline-flex items-center justify-center overflow-hidden bg-gray-100 rounded-full dark:bg-gray-800"
    :class="{
      'w-5 h-5 text-[10px]': size === '2xs',
      'w-6 h-6 text-xs': size === 'xs',
      'w-8 h-8 text-sm': size === 'sm',
      'w-10 h-10 text-base': size === 'md' || !size,
      'w-12 h-12 text-lg': size === 'lg',
      'w-14 h-14 text-xl': size === 'xl',
      'w-16 h-16 text-2xl': size === '2xl',
      'w-20 h-20 text-3xl': size === '3xl'
    }"
  >
    <img
      v-if="src"
      :src="src"
      :alt="alt"
      class="object-cover w-full h-full"
    >
    <span v-else class="font-medium text-gray-600 dark:text-gray-300">
      {{ alt ? alt.charAt(0).toUpperCase() : '' }}
    </span>
  </div>
</template>
