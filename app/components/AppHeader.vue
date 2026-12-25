<template>
  <header class="flex items-center justify-between gap-3 pb-4">
    <div class="flex items-center gap-3">
      <button
        type="button"
        class="flex items-center gap-2.5 bg-white hover:bg-zinc-50 rounded-full pl-1.5 pr-3.5 py-1.5 border border-zinc-200/80 shadow-xs transition-colors cursor-pointer"
      >
        <span
          class="size-8 rounded-full bg-zinc-900 text-white flex items-center justify-center"
        >
          <UIcon name="i-lucide-layers" class="size-4" />
        </span>
        <span class="text-left leading-tight">
          <span class="block text-xs font-semibold text-zinc-900"
            >TaskFlow</span
          >
          <span class="block text-[11px] text-zinc-500">Workspace</span>
        </span>
        <UIcon
          name="i-lucide-chevrons-up-down"
          class="size-3.5 text-zinc-400 ml-1"
        />
      </button>

      <!-- Quick Actions (hanya tampil di layar lebar lg+) -->
      <div
        class="hidden lg:flex items-center gap-1 bg-white rounded-full p-1 border border-zinc-200/80 shadow-xs"
      >
        <button
          type="button"
          aria-label="Search tasks"
          class="size-9 rounded-full flex items-center justify-center text-zinc-600 hover:bg-zinc-100 hover:text-zinc-900 transition-colors cursor-pointer"
        >
          <UIcon name="i-lucide-search" class="size-4" />
        </button>
        <button
          type="button"
          aria-label="Quick add task"
          class="size-9 rounded-full flex items-center justify-center text-zinc-600 hover:bg-zinc-100 hover:text-zinc-900 transition-colors cursor-pointer"
        >
          <UIcon name="i-lucide-plus" class="size-4" />
        </button>
      </div>
    </div>

    <!-- Kanan: Notification + Date + Avatar -->
    <div class="flex items-center gap-2">
      <div
        class="hidden sm:flex items-center gap-2 bg-white rounded-full pl-3 pr-2 py-1.5 border border-zinc-200/80 shadow-xs"
      >
        <UIcon name="i-lucide-bell" class="size-4 text-zinc-600" />
        <span class="text-xs font-medium text-zinc-700 tabular-nums">{{
          todayLabel
        }}</span>
        <span
          class="px-2 py-0.5 rounded-full bg-zinc-900 text-white text-[11px] font-semibold tabular-nums"
        >
          5
        </span>
      </div>

      <UAvatar
        src="https://api.dicebear.com/9.x/notionists/svg?seed=Yoruuu"
        alt="User profile"
        size="md"
        class="ring-2 ring-white shadow-xs cursor-pointer"
      />
    </div>
  </header>
</template>

<script setup lang="ts">
const todayLabel = new Intl.DateTimeFormat("en-US", {
  weekday: "short",
  day: "2-digit",
  month: "short",
}).format(new Date());
</script>
