<script setup lang="ts">
import { format } from 'date-fns'
import type { Mail } from '~/types'

defineProps<{
  mail: Mail
}>()

const emits = defineEmits(['close'])

const dropdownItems = [[{
  label: 'Mark as unread',
  icon: 'i-lucide-check-circle'
}, {
  label: 'Mark as important',
  icon: 'i-lucide-triangle-alert'
}], [{
  label: 'Star thread',
  icon: 'i-lucide-star'
}, {
  label: 'Mute thread',
  icon: 'i-lucide-circle-pause'
}]]

const toast = useToast()

const reply = ref('')
const loading = ref(false)

function onSubmit() {
  loading.value = true

  setTimeout(() => {
    reply.value = ''

    toast.add({
      title: 'Email sent',
      description: 'Your email has been sent successfully',
      icon: 'i-lucide-check-circle',
      color: 'success'
    })

    loading.value = false
  }, 1000)
}
</script>

<template>
  <div class="flex flex-col h-full bg-white dark:bg-gray-950">
    <UiNavbar :title="mail.subject">
      <template #left>
        <UiButton
          icon="i-lucide-x"
          color="neutral"
          variant="ghost"
          class="-ms-1.5 !p-2"
          @click="emits('close')"
        />
      </template>

      <template #right>
        <UiButton
          icon="i-lucide-inbox"
          color="neutral"
          variant="ghost"
          class="!p-2"
        />

        <UiButton
          icon="i-lucide-reply"
          color="neutral"
          variant="ghost"
          class="!p-2"
        />

        <UiDropdownMenu :items="dropdownItems" :content="{ align: 'end' }">
          <UiButton
            icon="i-lucide-ellipsis-vertical"
            color="neutral"
            variant="ghost"
            class="!p-2"
          />
        </UiDropdownMenu>
      </template>
    </UiNavbar>

    <div class="flex flex-col sm:flex-row justify-between gap-1 p-4 sm:px-6 border-b border-gray-200 dark:border-gray-800 shrink-0">
      <div class="flex items-start gap-4 sm:my-1.5">
        <UiAvatar
          v-bind="mail.from.avatar"
          :alt="mail.from.name"
          size="lg"
        />

        <div class="min-w-0">
          <p class="font-semibold text-gray-900 dark:text-white">
            {{ mail.from.name }}
          </p>
          <p class="text-gray-500 dark:text-gray-400">
            {{ mail.from.email }}
          </p>
        </div>
      </div>

      <p class="max-sm:pl-16 text-muted text-sm sm:mt-2">
        {{ format(new Date(mail.date), 'dd MMM HH:mm') }}
      </p>
    </div>

    <div class="flex-1 p-4 sm:p-6 overflow-y-auto">
      <p class="whitespace-pre-wrap">
        {{ mail.body }}
      </p>
    </div>

    <div class="pb-4 px-4 sm:px-6 shrink-0 mt-auto">
      <UiCard variant="subtle" class="shadow-sm border border-gray-200 dark:border-gray-800 rounded-lg bg-gray-50 dark:bg-gray-900">
        <template #header>
          <div class="flex items-center gap-1.5 text-gray-500 dark:text-gray-400 pb-2 border-b border-gray-200 dark:border-gray-800 mb-2">
            <UIcon name="i-lucide-reply" class="w-5 h-5" />
            <span class="text-sm truncate">
              Reply to {{ mail.from.name }} ({{ mail.from.email }})
            </span>
          </div>
        </template>

        <form @submit.prevent="onSubmit">
          <textarea
            v-model="reply"
            required
            placeholder="Write your reply..."
            :rows="4"
            :disabled="loading"
            class="w-full bg-transparent resize-none outline-none text-gray-900 dark:text-white placeholder-gray-400 dark:placeholder-gray-500 text-sm"
          />

          <div class="flex items-center justify-between mt-2">
            <UiButton
              color="neutral"
              variant="ghost"
              icon="i-lucide-paperclip"
              class="!p-2"
            />

            <div class="flex items-center justify-end gap-2">
              <UiButton
                color="neutral"
                variant="ghost"
                label="Save draft"
              />
              <UiButton
                type="submit"
                color="neutral"
                :loading="loading"
                label="Send"
                icon="i-lucide-send"
              />
            </div>
          </div>
        </form>
      </UiCard>
    </div>
  </div>
</template>
