<script setup lang="ts">
import type { DropdownItem } from './ui/DropdownMenu.vue'

defineProps<{
  collapsed?: boolean
}>()

const teams = ref([{
  label: 'Nuxt',
  avatar: {
    src: 'https://github.com/nuxt.png',
    alt: 'Nuxt',
    size: '2xs' as const
  }
}])
const selectedTeam = ref(teams.value[0])

const items = computed<DropdownItem[][]>(() => {
  return [teams.value.map(team => ({
    ...team,
    onSelect() {
      selectedTeam.value = team
    }
  })), [{
    label: 'Create team',
    icon: 'i-lucide-circle-plus'
  }, {
    label: 'Manage teams',
    icon: 'i-lucide-cog'
  }]]
})
</script>

<template>
  <UiDropdownMenu
    :items="items"
    :content="{ align: 'center' }"
  >
    <UiButton
      v-bind="{
        ...selectedTeam,
        label: collapsed ? undefined : selectedTeam?.label,
        trailingIcon: collapsed ? undefined : 'i-lucide-chevrons-up-down'
      }"
      color="neutral"
      variant="ghost"
      :block="true"
    />
  </UiDropdownMenu>
</template>
