<template>
    <!-- sidebar -->
    <aside
        aria-label="Menu utama"
        class="hidden md:flex flex-col justify-between items-center bg-white rounded-full p-2 border border-zinc-200/80 shadow-xs sticky top-4 h-[calc(100dvh-6.5rem)] shrink-0"
    >
        <nav class="flex flex-col gap-2">
            <NuxtLink
                v-for="item in navItems"
                :key="item.to"
                :to="item.to"
                :aria-label="item.label"
                :title="item.label"
                class="size-10 rounded-full flex items-center justify-center transition-colors"
                :class="
                    route.path === item.to
                        ? 'bg-zinc-900 text-white'
                        : 'text-zinc-500 hover:bg-zinc-100 hover:text-zinc-900'
                "
            >
                <UIcon :name="item.icon" class="size-4.5" />
            </NuxtLink>
        </nav>

        <button
            type="button"
            aria-label="Settings"
            title="Settings"
            class="size-10 rounded-full flex items-center justify-center text-zinc-500 hover:bg-zinc-100 hover:text-zinc-900 transition-colors cursor-pointer"
        >
            <UIcon name="i-lucide-settings" class="size-4.5" />
        </button>
    </aside>

    <!-- menu bawah pas di hp -->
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
const route = useRoute();

const navItems = [
    { label: "Dashboard", to: "/", icon: "i-lucide-layout-grid" },
    { label: "Tasks", to: "/tasks", icon: "i-lucide-check-square" },
    { label: "Schedule", to: "/schedule", icon: "i-lucide-calendar" },
    { label: "Team", to: "/team", icon: "i-lucide-users" },
];
</script>
