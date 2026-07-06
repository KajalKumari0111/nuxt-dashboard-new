<script setup lang="ts">
import { onMounted } from 'vue'

const toast = useToast()

onMounted(async () => {
  const cookie = useCookie('cookie-consent')
  if (cookie.value === 'accepted') {
    return
  }

  toast.add({
    title: 'We use first-party cookies to enhance your experience on our website.',
    duration: 0,
    close: false,
    actions: [{
      label: 'Accept',
      color: 'neutral',
      variant: 'outline',
      onClick: () => {
        cookie.value = 'accepted'
      }
    }, {
      label: 'Opt out',
      color: 'neutral',
      variant: 'ghost'
    }]
  })
})
</script>

<template>
  <div class="flex h-screen overflow-hidden bg-white dark:bg-gray-950">
    <Sidebar />

    <div class="flex flex-col flex-1 w-full h-full min-w-0 overflow-y-auto">
      <slot />
    </div>

    <NotificationsSlideover />
  </div>
</template>
