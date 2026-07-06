<script setup lang="ts">
import {
  DropdownMenuRoot,
  DropdownMenuTrigger,
  DropdownMenuPortal,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuSeparator,
  DropdownMenuGroup,
  DropdownMenuLabel
} from 'reka-ui'
import { computed } from 'vue'

export interface DropdownItem {
  label?: string
  icon?: string
  slot?: string
  type?: 'label' | 'separator' | 'checkbox' | 'link'
  onSelect?: (e?: Event) => void
  kbds?: string[] | string
  to?: string
  target?: string
  disabled?: boolean
  avatar?: { src: string, alt?: string, size?: '2xs' | 'xs' | 'sm' | 'md' | 'lg' | 'xl' | '2xl' | '3xl', [key: string]: unknown }
  children?: DropdownItem[] | DropdownItem[][]
  chip?: string
  checked?: boolean
}

const router = useRouter()

const props = defineProps<{
  items: DropdownItem[][]
  content?: {
    align?: 'start' | 'center' | 'end'
    sideOffset?: number
  }
}>()

const align = computed(() => props.content?.align || 'center')
const sideOffset = computed(() => props.content?.sideOffset ?? 4)

const handleSelect = (item: DropdownItem) => {
  item.onSelect?.()
  if (item.to) {
    if (item.target === '_blank') {
      window.open(item.to, '_blank')
    } else {
      router.push(item.to)
    }
  }
}
</script>

<template>
  <DropdownMenuRoot>
    <DropdownMenuTrigger as-child>
      <slot />
    </DropdownMenuTrigger>

    <DropdownMenuPortal>
      <DropdownMenuContent
        :align="align"
        :side-offset="sideOffset"
        class="z-50 min-w-[200px] bg-white dark:bg-gray-900 rounded-md shadow-lg border border-gray-200 dark:border-gray-800 py-1 focus:outline-none"
      >
        <template v-for="(group, groupIdx) in items" :key="groupIdx">
          <DropdownMenuGroup>
            <template v-for="(item, itemIdx) in group" :key="itemIdx">
              <DropdownMenuSeparator
                v-if="item.type === 'separator'"
                class="h-px bg-gray-200 dark:bg-gray-800 my-1"
              />

              <DropdownMenuLabel
                v-else-if="item.type === 'label'"
                class="px-3 py-1.5 text-xs font-semibold text-gray-500 dark:text-gray-400"
              >
                <slot v-if="item.slot" :name="item.slot" :item="item" />
                <span v-else>{{ item.label }}</span>
              </DropdownMenuLabel>

              <DropdownMenuItem
                v-else
                :disabled="item.disabled"
                class="flex items-center gap-2 px-3 py-1.5 text-sm text-gray-700 dark:text-gray-200 cursor-pointer focus:bg-gray-100 dark:focus:bg-gray-800 focus:outline-none disabled:opacity-50 disabled:cursor-not-allowed outline-none select-none"
                @select="handleSelect(item)"
              >
                <slot v-if="item.slot" :name="item.slot" :item="item" />
                <template v-else>
                  <UIcon v-if="item.icon" :name="item.icon" class="w-4 h-4 text-gray-400 dark:text-gray-500 shrink-0" />
                  <span class="flex-1 truncate">{{ item.label }}</span>
                  <div v-if="item.kbds" class="flex items-center gap-1 shrink-0 ml-auto">
                    <kbd
                      v-for="kbd in (Array.isArray(item.kbds) ? item.kbds : [item.kbds])"
                      :key="kbd"
                      class="inline-flex items-center justify-center px-1.5 h-5 text-[10px] font-sans font-medium text-gray-500 bg-gray-100 dark:bg-gray-800 border border-gray-200 dark:border-gray-700 rounded"
                    >
                      {{ kbd }}
                    </kbd>
                  </div>
                </template>
              </DropdownMenuItem>
            </template>
          </DropdownMenuGroup>

          <DropdownMenuSeparator
            v-if="groupIdx < items.length - 1"
            class="h-px bg-gray-200 dark:bg-gray-800 my-1"
          />
        </template>
      </DropdownMenuContent>
    </DropdownMenuPortal>
  </DropdownMenuRoot>
</template>
