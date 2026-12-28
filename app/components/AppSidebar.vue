<template>
    <!-- sidebar -->
    <aside
        aria-label="Menu utama"
        class="hidden md:flex flex-col gap-3 justify-between bg-white p-2 border border-zinc-200/80 h-[calc(100dvh-6.5rem)] shadow-xs sticky top-4 shrink-0"
        :class="
            isExpanded
                ? 'w-52 rounded-3xl items-stretch'
                : 'w-14 rounded-full items-center'
        "
    >
        <nav class="flex flex-col gap-2">
            <NuxtLink
                v-for="item in navItems"
                :key="item.to"
                :to="item.to"
                :aria-label="item.label"
                :title="item.label"
                class="h-10 rounded-full flex items-center transition-colors"
                :class="[
                    isExpanded
                        ? 'px-3 gap-3 justify-start'
                        : 'w-10 justify-center',
                    route.path === item.to
                        ? 'bg-zinc-900 text-white'
                        : 'text-zinc-500 hover:bg-zinc-100 hover:text-zinc-900',
                ]"
            >
                <UIcon :name="item.icon" class="size-4.5 shrink-0" />
                <span
                    v-if="isExpanded"
                    class="text-sm font-medium whitespace-nowrap"
                    >{{ item.label }}</span
                >
            </NuxtLink>
        </nav>
        <div
            class="flex flex-col gap-1.5"
            :class="isExpanded ? 'items-stretch' : 'items-center'"
        >
            <div class="h-px bg-zinc-200 mx-2 mb-1" />

            <button
                type="button"
                aria-label="Settings"
                title="Settings"
                class="h-10 rounded-full flex items-center text-zinc-500 hover:bg-zinc-100 hover:text-zinc-900 transition-colors cursor-pointer"
                :class="
                    isExpanded
                        ? 'px-3 gap-3 justify-start'
                        : 'w-10 justify-center'
                "
            >
                <UIcon name="i-lucide-settings" class="size-4.5 shrink-0" />
                <span
                    v-if="isExpanded"
                    class="text-sm font-medium whitespace-nowrap"
                >
                    Settings
                </span>
            </button>

            <button
                type="button"
                :aria-label="isExpanded ? 'Tutup sidebar' : 'Lebarkan sidebar'"
                @click="isExpanded = !isExpanded"
                class="h-10 rounded-full flex items-center text-zinc-500 hover:bg-zinc-100 hover:text-zinc-900 transition-colors cursor-pointer"
                :class="
                    isExpanded
                        ? 'px-3 gap-3 justify-start'
                        : 'w-10 justify-center'
                "
            >
                <UIcon
                    :name="
                        isExpanded
                            ? 'i-lucide-panel-left-close'
                            : 'i-lucide-panel-left-open'
                    "
                    class="size-4.5 shrink-0"
                />
                <span
                    v-if="isExpanded"
                    class="text-sm font-medium whitespace-nowrap"
                >
                    Minimize
                </span>
            </button>
        </div>
    </aside>

    <!-- aside pas di hp -->
    <nav
        aria-label="Menu mobile"
        class="md:hidden fixed bottom-4 left-1/2 -translate-x-1/2 z-40 flex items-center gap-1.5 bg-white/95 backdrop-blur-md p-1.5 rounded-full shadow-lg border border-zinc-200"
    >
        <NuxtLink
            v-for="item in navItems"
            :key="item.to"
            :to="item.to"
            :aria-label="item.label"
            class="size-11 rounded-full flex items-center justify-center transition-colors"
            :class="
                route.path === item.to
                    ? 'bg-zinc-900 text-white'
                    : 'text-zinc-500 hover:bg-zinc-100'
            "
        >
            <UIcon :name="item.icon" class="size-5" />
        </NuxtLink>
    </nav>
</template>

<script setup lang="ts">
const isExpanded = ref(false);

const route = useRoute();

const navItems = [
    { label: "Dashboard", to: "/", icon: "i-lucide-layout-grid" },
    { label: "Tasks", to: "/tasks", icon: "i-lucide-check-square" },
    { label: "Schedule", to: "/schedule", icon: "i-lucide-calendar" },
    { label: "Team", to: "/team", icon: "i-lucide-users" },
];
</script>
