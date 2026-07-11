<script setup>
import { ref } from "vue"

import {
  Search,
  CirclePlus,
  Cog,
  Home,
  Inbox,
  Users,
  ChevronsUpDown,
  ChevronDown,
  ChevronUp,
  User,
  CreditCard,
  Palette,
  Sun,
  LayoutTemplate,
  BookOpen,
  Github,
  LogOut,
  ChevronRight,
  MessageCircle,
  CircleHelp,
  ArrowUpRight
} from "lucide-vue-next"

const showTeams = ref(false)
const showSettings = ref(false)
const showProfile = ref(false)
</script>

<template>
  <aside class="w-64 h-screen bg-[#111827] border-r border-slate-800 p-4 flex flex-col">

    <!-- Team Switcher -->
    <div class="relative">
      <button
        @click="showTeams = !showTeams"
        class="w-full flex items-center justify-between rounded-xl border border-slate-800 bg-[#111827] px-3 py-2"
      >
        <div class="flex items-center gap-3">
          <img
            src="https://github.com/nuxt.png"
            alt="Nuxt"
            class="w-6 h-6 rounded-full"
          />

          <span class="font-semibold text-lg text-white">
            Nuxt
          </span>
        </div>

        <ChevronsUpDown
          :size="18"
          class="text-slate-400"
        />
      </button>

      <!-- Dropdown -->
      <div
        v-if="showTeams"
        class="absolute left-0 mt-2 w-full overflow-hidden rounded-xl border border-slate-700 bg-slate-900 shadow-lg"
      >
        <div class="flex items-center gap-3 px-4 py-3 hover:bg-slate-800 cursor-pointer">
          <img
            src="https://github.com/nuxt.png"
            alt="Nuxt"
            class="w-5 h-5 rounded-full"
          />
          <span class="text-white">Nuxt</span>
        </div>

        <div class="flex items-center gap-3 px-4 py-3 hover:bg-slate-800 cursor-pointer">
          <img
            src="https://github.com/nuxt-hub.png"
            alt="NuxtHub"
            class="w-5 h-5 rounded-full"
          />
          <span class="text-white">NuxtHub</span>
        </div>

        <div class="flex items-center gap-3 px-4 py-3 hover:bg-slate-800 cursor-pointer">
          <img
            src="https://github.com/nuxtlabs.png"
            alt="NuxtLabs"
            class="w-5 h-5 rounded-full"
          />
          <span class="text-white">NuxtLabs</span>
        </div>

        <hr class="border-slate-700" />

       <div class="group flex items-center gap-3 px-4 py-3 hover:bg-slate-800 cursor-pointer">
  <CirclePlus :size="18" class="text-slate-400 group-hover:text-white" />
  <span class="text-white">Create Team</span>
</div>

<div class="group flex items-center gap-3 px-4 py-3 hover:bg-slate-800 cursor-pointer">
  <Cog :size="18" class="text-slate-400 group-hover:text-white" />
  <span class="text-white">Manage Teams</span>
</div>
      </div>
    </div>

    <!-- Search -->
    <div
      class="group mt-4 flex items-center justify-between rounded-lg border border-slate-700 bg-slate-900 px-3 py-2 text-slate-400 transition-all hover:border-slate-600 hover:bg-slate-800"
    >
      <div class="flex items-center gap-3 group-hover:text-white">
        <Search :size="18" />
        <span class="text-white">Search...</span>
      </div>

      <span class="text-xs group-hover:text-white">
        CTRL K
      </span>
    </div>
        <!-- Navigation -->
    <div class="mt-4 space-y-1">

      <!-- Home -->
      <button
        class="flex w-full items-center gap-3 rounded-lg bg-green-500/10 px-3 py-2 text-green-500"
      >
        <Home class="h-5 w-5" />
        <span>Home</span>
      </button>

      <!-- Inbox -->
      <button
        class="group flex w-full items-center justify-between rounded-lg px-3 py-2 text-slate-400 hover:bg-slate-800 transition-colors"
      >
        <div class="flex items-center gap-3">
          <Inbox class="h-5 w-5 group-hover:text-white" />
          <span class="group-hover:text-white">
            Inbox
          </span>
        </div>

        <span
          class="rounded-md border border-slate-700 px-2 py-0.5 text-[10px] text-white"
        >
          4
        </span>
      </button>

      <!-- Customers -->
      <button
        class="group flex w-full items-center gap-3 rounded-lg px-3 py-2 text-slate-400 hover:bg-slate-800 transition-colors"
      >
        <Users class="h-5 w-5 group-hover:text-white" />
        <span class="group-hover:text-white">
          Customers
        </span>
      </button>

      <!-- Settings -->
      <button
        @click="showSettings = !showSettings"
        class="group flex w-full items-center justify-between rounded-lg px-3 py-2 text-slate-400 hover:bg-slate-800 transition-colors"
      >
        <div class="flex items-center gap-3">
          <Cog class="h-5 w-5 group-hover:text-white" />
          <span class="group-hover:text-white">
            Settings
          </span>
        </div>

        <ChevronDown
          v-if="!showSettings"
          class="h-4 w-4 group-hover:text-white"
        />

        <ChevronUp
          v-else
          class="h-4 w-4 group-hover:text-white"
        />
      </button>

      <!-- Settings Dropdown -->
      <div
        v-if="showSettings"
        class="ml-8 space-y-2 border-l border-slate-700 py-2 pl-4 text-slate-400"
      >
        <div class="cursor-pointer py-1 hover:text-white">
          General
        </div>

        <div class="cursor-pointer py-1 hover:text-white">
          Members
        </div>

        <div class="cursor-pointer py-1 hover:text-white">
          Notifications
        </div>

        <div class="cursor-pointer py-1 hover:text-white">
          Security
        </div>
      </div>

    </div>
        <!-- Bottom Section -->
    <div class="mt-auto space-y-2">

      <!-- Feedback -->
      <button
        class="group flex w-full items-center gap-2 rounded-lg px-3 py-2 text-slate-400 transition-colors hover:bg-slate-800"
      >
        <MessageCircle class="h-5 w-5 group-hover:text-white" />

        <span class="flex items-center gap-1 group-hover:text-white">
          Feedback
          <ArrowUpRight class="h-3 w-3" />
        </span>
      </button>

      <!-- Help -->
      <button
        class="group flex w-full items-center gap-2 rounded-lg px-3 py-2 text-slate-400 transition-colors hover:bg-slate-800"
      >
        <CircleHelp class="h-5 w-5 group-hover:text-white" />

        <span class="flex items-center gap-1 group-hover:text-white">
          Help & Support
          <ArrowUpRight class="h-3 w-3" />
        </span>
      </button>

      <div class="border-t border-slate-800 pt-2"></div>

      <!-- Profile -->
      <div class="relative">

        <button
          @click="showProfile = !showProfile"
          class="group flex w-full items-center justify-between rounded-lg px-3 py-2 hover:bg-slate-800 transition-colors"
        >
          <div class="flex items-center gap-3">
            <img
              src="https://github.com/benjamincanac.png"
              alt="Benjamin"
              class="w-8 h-8 rounded-full"
            />

            <span class="text-sm font-medium text-white">
              Benjamin Canac
            </span>
          </div>

          <ChevronDown
            v-if="!showProfile"
            class="h-4 w-4 text-slate-400 group-hover:text-white"
          />

          <ChevronUp
            v-else
            class="h-4 w-4 text-slate-400 group-hover:text-white"
          />
        </button>
                <!-- Profile Dropdown -->
        <div
          v-if="showProfile"
          class="absolute bottom-full left-0 mb-2 w-full overflow-hidden rounded-xl border border-slate-800 bg-[#111827] shadow-xl z-50"
        >
          <!-- Header -->
          <div class="flex items-center gap-3 px-4 py-3">
            <img
              src="https://github.com/benjamincanac.png"
              alt="Benjamin"
              class="w-8 h-8 rounded-full"
            />

            <span class="text-sm text-white">
              Benjamin Canac
            </span>
          </div>

          <div class="border-t border-slate-800"></div>

          <!-- Menu -->
          <button class="group flex w-full items-center gap-3 px-4 py-2 hover:bg-slate-800">
            <User class="w-5 h-5 text-slate-400 group-hover:text-white" />
            <span class="text-white">Profile</span>
          </button>

          <button class="group flex w-full items-center gap-3 px-4 py-2 hover:bg-slate-800">
            <CreditCard class="w-5 h-5 text-slate-400 group-hover:text-white" />
            <span class="text-white">Billing</span>
          </button>

          <button class="group flex w-full items-center gap-3 px-4 py-2 hover:bg-slate-800">
            <Cog class="w-5 h-5 text-slate-400 group-hover:text-white" />
            <span class="text-white">Settings</span>
          </button>

          <div class="border-t border-slate-800 my-1"></div>

          <button class="group flex w-full items-center justify-between px-4 py-2 hover:bg-slate-800">
            <div class="flex items-center gap-3">
              <Palette class="w-5 h-5 text-slate-400 group-hover:text-white" />
              <span class="text-white">Theme</span>
            </div>

            <ChevronRight class="w-4 h-4 text-slate-400 group-hover:text-white" />
          </button>

          <button class="group flex w-full items-center justify-between px-4 py-2 hover:bg-slate-800">
            <div class="flex items-center gap-3">
              <Sun class="w-5 h-5 text-slate-400 group-hover:text-white" />
              <span class="text-white">Appearance</span>
            </div>

            <ChevronRight class="w-4 h-4 text-slate-400 group-hover:text-white" />
          </button>

          <div class="border-t border-slate-800 my-1"></div>

          <button class="group flex w-full items-center justify-between px-4 py-2 hover:bg-slate-800">
            <div class="flex items-center gap-3">
              <LayoutTemplate class="w-5 h-5 text-slate-400 group-hover:text-white" />
              <span class="text-white">Templates</span>
            </div>

            <ChevronRight class="w-4 h-4 text-slate-400 group-hover:text-white" />
          </button>

          <div class="border-t border-slate-800 my-1"></div>

          <button class="group flex w-full items-center gap-3 px-4 py-2 hover:bg-slate-800">
            <BookOpen class="w-5 h-5 text-slate-400 group-hover:text-white" />
            <span class="flex items-center gap-1 text-white">
              Documentation
              <ArrowUpRight class="w-3 h-3" />
            </span>
          </button>

          <button class="group flex w-full items-center gap-3 px-4 py-2 hover:bg-slate-800">
            <Github class="w-5 h-5 text-slate-400 group-hover:text-white" />
            <span class="flex items-center gap-1 text-white">
              GitHub repository
              <ArrowUpRight class="w-3 h-3" />
            </span>
          </button>

          <button class="group flex w-full items-center gap-3 px-4 py-2 hover:bg-slate-800">
            <LogOut class="w-5 h-5 text-slate-400 group-hover:text-white" />
            <span class="text-white">Log out</span>
          </button>
        </div>
      </div>
    </div>
  </aside>
</template>