<template>
    <div class="space-y-5">
        <!-- Header halaman & kontrol filter -->
        <div
            class="flex flex-col sm:flex-row sm:items-end justify-between gap-4"
        >
            <div>
                <p class="text-xs font-medium text-zinc-500">
                    Workspace Overview
                </p>
                <h1
                    class="text-2xl md:text-3xl font-semibold tracking-tight text-zinc-900"
                >
                    Dashboard
                </h1>
            </div>

            <div class="flex flex-wrap items-center gap-2">
                <button
                    type="button"
                    class="flex items-center gap-2 bg-white hover:bg-zinc-50 text-zinc-700 text-xs font-medium px-3.5 py-2 rounded-full border border-zinc-200/80 shadow-xs transition-colors cursor-pointer"
                >
                    <UIcon
                        name="i-lucide-calendar"
                        class="size-3.5 text-zinc-500"
                    />
                    <span class="tabular-nums">Dec 20 - Dec 26</span>
                    <UIcon
                        name="i-lucide-chevron-down"
                        class="size-3.5 text-zinc-400"
                    />
                </button>

                <button
                    type="button"
                    @click="
                        activePeriod =
                            activePeriod === 'Weekly' ? 'Today' : 'Weekly'
                    "
                    class="flex items-center gap-2 bg-white hover:bg-zinc-50 text-zinc-700 text-xs font-medium px-3.5 py-2 rounded-full border border-zinc-200/80 shadow-xs transition-colors cursor-pointer"
                >
                    <UIcon
                        name="i-lucide-clock"
                        class="size-3.5 text-zinc-500"
                    />
                    <span>{{ activePeriod }}</span>
                </button>

                <button
                    type="button"
                    class="flex items-center gap-2.5 bg-zinc-900 hover:bg-zinc-800 active:translate-y-px text-white text-xs font-semibold pl-4 pr-1.5 py-1.5 rounded-full shadow-xs transition-all cursor-pointer"
                >
                    <span>New Task</span>
                    <span
                        class="size-6 rounded-full bg-white text-zinc-900 flex items-center justify-center"
                    >
                        <UIcon name="i-lucide-plus" class="size-3.5" />
                    </span>
                </button>
            </div>
        </div>
        <!-- KPI Cards -->
        <section
            aria-label="Ringkasan KPI"
            class="grid grid-cols-1 sm:grid-cols-2 xl:grid-cols-3 gap-4"
        >
            <KpiCard v-for="stat in kpiStats" :key="stat.title" v-bind="stat" />
        </section>
    </div>
</template>

<script setup lang="ts">
useSeoMeta({
    title: "Dashboard Taskflow",
    description: "Ini dashboard taskflow yang mau saya bangun dengan nuxtjs 4",
});

const activePeriod = ref<"Today" | "Weekly" | "Monthly">("Weekly");

const kpiStats = computed(() => {
    if (activePeriod.value === "Today") {
        return [
            {
                title: "Tasks Completed",
                value: 12,
                delta: "+3",
                icon: "i-lucide-check-circle",
                highlighted: true,
            },
            {
                title: "Tasks Pending",
                value: 5,
                delta: "-1",
                icon: "i-lucide-clock",
            },
            {
                title: "New Tasks",
                value: 8,
                delta: "+2",
                icon: "i-lucide-plus-circle",
            },
        ];
    }
    if (activePeriod.value === "Weekly") {
        return [
            {
                title: "Tasks Completed",
                value: 85,
                delta: "+15",
                icon: "i-lucide-check-circle",
                highlighted: true,
            },
            {
                title: "Tasks Pending",
                value: 20,
                delta: "-5",
                icon: "i-lucide-clock",
            },
            {
                title: "New Tasks",
                value: 30,
                delta: "+10",
                icon: "i-lucide-plus-circle",
            },
        ];
    }
});
</script>
