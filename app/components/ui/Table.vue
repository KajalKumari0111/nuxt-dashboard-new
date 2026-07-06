<script setup lang="ts">
/* eslint-disable @typescript-eslint/no-explicit-any */
import { defineComponent } from 'vue'

defineProps<{
  data: any[]
  columns: any[]
}>()

const getCellValue = (row: any, col: any) => {
  if (typeof col.cell === 'function') {
    return col.cell({ row: { getValue: (key: string) => row[key], original: row } })
  }
  return row[col.accessorKey]
}

const RenderVNode = defineComponent({
  props: {
    vnode: {
      type: [Object, Array, String, Number, Boolean, Function],
      required: true
    }
  },
  setup(props) {
    return () => props.vnode
  }
})
</script>

<template>
  <div class="w-full overflow-auto">
    <table class="w-full text-sm text-left table-fixed border-separate border-spacing-0">
      <thead class="bg-gray-50 dark:bg-gray-800/50 text-gray-700 dark:text-gray-300">
        <tr>
          <th
            v-for="col in columns"
            :key="col.accessorKey"
            class="px-4 py-3 font-medium border-y border-gray-200 dark:border-gray-800 first:border-l last:border-r first:rounded-l-lg last:rounded-r-lg"
          >
            <template v-if="typeof col.header === 'function'">
              <RenderVNode :vnode="col.header()" />
            </template>
            <span v-else>{{ col.header }}</span>
          </th>
        </tr>
      </thead>
      <tbody class="divide-y divide-gray-200 dark:divide-gray-800">
        <tr
          v-for="(row, rowIndex) in data"
          :key="rowIndex"
          class="hover:bg-gray-50 dark:hover:bg-gray-800/50"
        >
          <td
            v-for="col in columns"
            :key="col.accessorKey"
            class="px-4 py-3 border-b border-gray-200 dark:border-gray-800"
          >
            <template v-if="typeof col.cell === 'function'">
              <RenderVNode :vnode="getCellValue(row, col)" />
            </template>
            <span v-else>{{ row[col.accessorKey] }}</span>
          </td>
        </tr>
      </tbody>
    </table>
  </div>
</template>
