<script setup>
import { ref } from "vue"

import {
  Home,
  CalendarDays,
  ChevronDown,
  Bell,
  Plus,
  PanelLeftClose
} from "lucide-vue-next"

const showDatePicker = ref(false)
const showView = ref(false)
</script>

<template>
  <header class="w-full bg-[#111827] border-b border-slate-800">

    <!-- Top Header -->
    <div class="flex items-center justify-between h-14 px-6">

      <!-- Left -->
      <div class="flex items-center gap-4">

        <!-- Sidebar Toggle -->
        <button
          class="flex h-9 w-9 items-center justify-center rounded-lg border border-slate-700 hover:bg-slate-800 transition"
        >
          <PanelLeftClose class="w-5 h-5 text-slate-300" />
        </button>

        <!-- Home -->
        <div class="flex items-center gap-2 text-white">
          <Home class="w-5 h-5 text-slate-300" />
          <span class="text-xl font-semibold">Home</span>
        </div>

      </div>

      <!-- Right -->
      <div class="flex items-center gap-4">

        <button
          class="rounded-full p-2 hover:bg-slate-800 transition"
        >
          <Bell class="w-5 h-5 text-slate-300" />
        </button>

        <button
          class="flex h-10 w-10 items-center justify-center rounded-full bg-lime-500 hover:bg-lime-400 transition"
        >
          <Plus class="w-5 h-5 text-black" />
        </button>

      </div>

    </div>

    <!-- Divider -->
    <div class="border-t border-slate-800"></div>

    <!-- Filters -->
    <div class="flex items-center gap-3 h-10 px-6">
              <!-- Date Picker -->
      <div class="relative">
        <button
          @click="showDatePicker = !showDatePicker"
          class="flex items-center gap-2 rounded-lg border border-slate-700 bg-[#1a1b23] px-2 py-1 text-white hover:bg-slate-800 transition"
        >
          <CalendarDays class="w-5 h-5 text-slate-400" />
          <span>Jun 23, 2026 - Jul 7, 2026</span>
          <ChevronDown class="w-4 h-4 text-slate-400" />
        </button>

        <!-- Date Dropdown -->
        <div
          v-if="showDatePicker"
          class="absolute left-0 top-14 z-50 w-[320px] rounded-xl border border-slate-700 bg-[#111827] p-4 shadow-xl"
        >
          <div class="space-y-2 text-sm text-slate-300">
            <div class="cursor-pointer rounded-md px-3 py-2 hover:bg-slate-800">
              Last 7 days
            </div>

            <div class="cursor-pointer rounded-md px-3 py-2 hover:bg-slate-800">
              Last 14 days
            </div>

            <div class="cursor-pointer rounded-md px-3 py-2 hover:bg-slate-800">
              Last 30 days
            </div>

            <div class="cursor-pointer rounded-md px-3 py-2 hover:bg-slate-800">
              Last 3 months
            </div>

            <div class="cursor-pointer rounded-md px-3 py-2 hover:bg-slate-800">
              Last 6 months
            </div>

            <div class="cursor-pointer rounded-md px-3 py-2 hover:bg-slate-800">
              Last year
            </div>
          </div>
        </div>
      </div>

      <!-- View Dropdown -->
      <div class="relative">
        <button
          @click="showView = !showView"
          class="flex items-center gap-2 rounded-lg border border-slate-700 bg-[#1a1b23] px-2 py-1 text-white hover:bg-slate-800 transition"
        >
          <span>Daily</span>
          <ChevronDown class="w-4 h-4 text-slate-400" />
        </button>

        <div
          v-if="showView"
          class="absolute left-0 top-14 z-50 w-40 rounded-xl border border-slate-700 bg-[#111827] p-2 shadow-xl"
        >
          <div class="cursor-pointer rounded-md px-3 py-2 text-white hover:bg-slate-800">
            Daily
          </div>

          <div class="cursor-pointer rounded-md px-3 py-2 text-white hover:bg-slate-800">
            Weekly
          </div>
        </div>
      </div>

    </div>
        <!-- End Filters -->


  </header>
</template>