<template>
    <div class="min-h-dvh bg-zinc-100 text-zinc-900">
        <div class="max-w-360 mx-auto px-4 md:px-6 py-4">
            <AppHeader />
            <!-- sidebar component -->
            <div class="flex gap-4 md:gap-6 items-start">
                <AppSidebar />
                <main class="flex-1 min-w-0">
                    <slot />
                </main>
            </div>
        </div>
    </div>
</template>

<script setup lang="ts"></script>
