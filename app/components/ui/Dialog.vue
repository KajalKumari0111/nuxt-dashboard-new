<script setup lang="ts">
import {
  DialogRoot,
  DialogTrigger,
  DialogPortal,
  DialogOverlay,
  DialogContent,
  DialogTitle,
  DialogDescription,
  DialogClose
} from 'reka-ui'
import { XIcon } from 'lucide-vue-next'

const open = defineModel<boolean>('open', { default: false })
</script>

<template>
  <DialogRoot v-model:open="open">
    <DialogTrigger v-if="$slots.trigger" as-child>
      <slot name="trigger" />
    </DialogTrigger>
    <DialogPortal>
      <DialogOverlay class="bg-slate-900/50 dark:bg-slate-900/80 backdrop-blur-sm data-[state=open]:animate-overlayShow fixed inset-0 z-40" />
      <DialogContent class="data-[state=open]:animate-contentShow fixed top-[50%] left-[50%] max-h-[85vh] w-[90vw] max-w-[450px] translate-x-[-50%] translate-y-[-50%] rounded-[12px] bg-white dark:bg-slate-900 p-[24px] shadow-[hsl(206_22%_7%_/_35%)_0px_10px_38px_-10px,_hsl(206_22%_7%_/_20%)_0px_10px_20px_-15px] focus:outline-none z-50 ring-1 ring-slate-200 dark:ring-slate-800 flex flex-col">
        <div class="flex items-center justify-between border-b border-slate-100 dark:border-slate-800 pb-4 mb-4">
          <div>
            <DialogTitle class="text-slate-900 dark:text-slate-50 m-0 text-[17px] font-medium">
              <slot name="title" />
            </DialogTitle>
            <DialogDescription class="text-slate-500 dark:text-slate-400 mt-[5px] text-[15px] leading-normal">
              <slot name="description" />
            </DialogDescription>
          </div>
          <DialogClose
            class="text-slate-400 hover:text-slate-500 hover:bg-slate-100 dark:hover:bg-slate-800 focus:shadow-[0_0_0_2px] focus:shadow-primary-500 absolute top-[24px] right-[24px] inline-flex h-[25px] w-[25px] appearance-none items-center justify-center rounded-full focus:outline-none"
            aria-label="Close"
          >
            <XIcon class="w-4 h-4" />
          </DialogClose>
        </div>

        <div class="overflow-y-auto pr-2 no-scrollbar">
          <slot />
        </div>

        <div v-if="$slots.footer" class="mt-[20px] pt-[20px] flex justify-end gap-[10px] border-t border-slate-100 dark:border-slate-800">
          <slot name="footer" />
        </div>
      </DialogContent>
    </DialogPortal>
  </DialogRoot>
</template>
