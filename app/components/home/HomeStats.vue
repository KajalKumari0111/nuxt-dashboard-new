<script setup lang="ts">
import type { Period, Range, Stat } from '~/types'

const props = defineProps<{
  period: Period
  range: Range
}>()

function formatCurrency(value: number): string {
  return value.toLocaleString('en-US', {
    style: 'currency',
    currency: 'USD',
    maximumFractionDigits: 0
  })
}

const baseStats = [{
  title: 'Customers',
  icon: 'i-lucide-users',
  minValue: 400,
  maxValue: 1000,
  minVariation: -15,
  maxVariation: 25
}, {
  title: 'Conversions',
  icon: 'i-lucide-chart-pie',
  minValue: 1000,
  maxValue: 2000,
  minVariation: -10,
  maxVariation: 20
}, {
  title: 'Revenue',
  icon: 'i-lucide-circle-dollar-sign',
  minValue: 200000,
  maxValue: 500000,
  minVariation: -20,
  maxVariation: 30,
  formatter: formatCurrency
}, {
  title: 'Orders',
  icon: 'i-lucide-shopping-cart',
  minValue: 100,
  maxValue: 300,
  minVariation: -5,
  maxVariation: 15
}]

const { data: stats } = await useAsyncData<Stat[]>('stats', async () => {
  return baseStats.map((stat) => {
    const value = randomInt(stat.minValue, stat.maxValue)
    const variation = randomInt(stat.minVariation, stat.maxVariation)

    return {
      title: stat.title,
      icon: stat.icon,
      value: stat.formatter ? stat.formatter(value) : value,
      variation
    }
  })
}, {
  watch: [() => props.period, () => props.range],
  default: () => []
})
</script>

<template>
  <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-6 lg:gap-px">
    <div
      v-for="(stat, index) in stats"
      :key="index"
      data-orientation="vertical"
      data-slot="root"
      class="relative flex rounded-lg bg-elevated/50 ring ring-default outline-primary/25 has-[>a:focus-visible]:outline-3 transition hover:bg-elevated hover:ring-accented has-[>a:focus-visible]:ring-primary lg:rounded-none first:rounded-l-lg last:rounded-r-lg hover:z-1"
    >
      <!-- Content Container -->
      <div data-slot="container" class="relative flex flex-col flex-1 lg:grid gap-x-8 p-4 sm:p-6 gap-y-1.5">
        <div data-slot="wrapper" class="flex flex-col flex-1 items-start">
          <!-- Icon -->
          <div data-slot="leading" class="inline-flex items-center mb-2.5 p-2.5 rounded-full bg-primary/10 ring ring-inset ring-primary/25 flex-col">
            <UIcon
              :name="stat.icon"
              class="size-5 shrink-0 text-primary"
              aria-hidden="true"
              data-slot="leadingIcon"
            />
          </div>

          <!-- Body -->
          <div data-slot="body" class="flex-1">
            <div data-slot="title" class="text-pretty font-normal text-muted text-xs uppercase">
              {{ stat.title }}
            </div>
          </div>
        </div>

        <!-- Value & Variation -->
        <div class="flex items-center gap-2">
          <span class="text-2xl font-semibold text-highlighted">
            {{ stat.value }}
          </span>

          <span
            data-slot="base"
            class="font-medium inline-flex items-center px-2 py-1 gap-1 rounded-md text-xs ring ring-inset"
            :class="stat.variation > 0
              ? 'bg-success/10 text-success ring-success/25'
              : 'bg-error/10 text-error ring-error/25'"
          >
            {{ stat.variation > 0 ? '+' : '' }}{{ stat.variation }}%
          </span>
        </div>
      </div>

      <!-- Overlay Link -->
      <NuxtLink to="/customers" :aria-label="stat.title" class="focus:outline-none peer">
        <span class="absolute inset-0" aria-hidden="true" />
      </NuxtLink>
    </div>
  </div>
</template>
