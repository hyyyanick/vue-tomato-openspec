<script setup lang="ts">
import { computed, ref } from 'vue'
import AppTabs, { type AppTab, type TabItem } from './components/AppTabs.vue'

interface PlaceholderPanel {
  title: string
  eyebrow: string
  description: string
}

const tabs: TabItem[] = [
  { id: 'timer', label: '计时' },
  { id: 'tasks', label: '任务' },
  { id: 'stats', label: '统计' },
  { id: 'settings', label: '设置' },
]

const panels: Record<Exclude<AppTab, 'timer'>, PlaceholderPanel> = {
  tasks: {
    eyebrow: 'Tasks',
    title: '任务列表区域',
    description: '这里将用于承载待专注任务、当前任务选择和任务状态。',
  },
  stats: {
    eyebrow: 'Stats',
    title: '专注统计区域',
    description: '这里将用于承载今日番茄数、累计专注时长和历史摘要。',
  },
  settings: {
    eyebrow: 'Settings',
    title: '偏好设置区域',
    description: '这里将用于承载时长、长休息间隔和提醒音效设置。',
  },
}

const activeTab = ref<AppTab>('timer')
const activePanel = computed(() =>
  activeTab.value === 'timer' ? null : panels[activeTab.value],
)
</script>

<template>
  <main class="min-h-screen bg-slate-50 px-4 pb-28 pt-6 text-slate-950 sm:px-6 lg:px-8">
    <section class="mx-auto flex min-h-[calc(100vh-8.5rem)] w-full max-w-4xl flex-col gap-6">
      <header class="space-y-3">
        <p class="text-sm font-semibold uppercase tracking-wide text-red-500">Pomodoro</p>
        <div class="space-y-2">
          <h1 class="text-3xl font-bold text-slate-950 sm:text-4xl">番茄时钟</h1>
          <p class="max-w-2xl text-base leading-7 text-slate-600">
            先建立清晰的工作区骨架，后续再逐步接入计时、任务、统计和设置能力。
          </p>
        </div>
      </header>

      <section
        v-if="activeTab === 'timer'"
        class="grid flex-1 place-items-center"
        aria-label="倒计时时钟"
      >
        <div class="grid aspect-square w-full max-w-[22rem] place-items-center rounded-full border-8 border-red-100 bg-white shadow-sm">
          <p class="text-6xl font-bold tabular-nums text-red-500 sm:text-7xl">25:00</p>
        </div>
      </section>

      <section v-else class="rounded-lg border border-slate-200 bg-white p-6 shadow-sm sm:p-8">
        <div class="space-y-3">
          <p class="text-sm font-semibold text-red-500">{{ activePanel?.eyebrow }}</p>
          <h2 class="text-2xl font-bold text-slate-950">{{ activePanel?.title }}</h2>
          <p class="max-w-2xl text-base leading-7 text-slate-600">
            {{ activePanel?.description }}
          </p>
        </div>
      </section>
    </section>

    <footer class="fixed bottom-0 left-0 right-0 border-t border-slate-200 bg-white/95 px-4 py-3 shadow-[0_-8px_24px_rgba(15,23,42,0.08)] backdrop-blur sm:px-6">
      <div class="mx-auto max-w-4xl">
        <AppTabs :tabs="tabs" :active-tab="activeTab" @select="activeTab = $event" />
      </div>
    </footer>
  </main>
</template>
