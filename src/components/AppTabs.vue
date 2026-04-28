<script setup lang="ts">
export type AppTab = 'timer' | 'tasks' | 'stats' | 'settings'

export interface TabItem {
  id: AppTab
  label: string
}

defineProps<{
  tabs: TabItem[]
  activeTab: AppTab
}>()

const emit = defineEmits<{
  select: [tab: AppTab]
}>()
</script>

<template>
  <nav aria-label="主要视图" class="overflow-x-auto">
    <div class="grid min-w-max grid-cols-4 gap-1 rounded-lg border border-slate-200 bg-white p-1 shadow-sm">
      <button
        v-for="tab in tabs"
        :key="tab.id"
        type="button"
        class="rounded-md px-4 py-2.5 text-sm font-medium transition focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-red-500 sm:px-6"
        :class="activeTab === tab.id
          ? 'bg-red-500 text-white shadow-sm'
          : 'text-slate-600 hover:bg-slate-100 hover:text-slate-900'"
        :aria-current="activeTab === tab.id ? 'page' : undefined"
        @click="emit('select', tab.id)"
      >
        {{ tab.label }}
      </button>
    </div>
  </nav>
</template>
