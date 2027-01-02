<template>
    <!-- kartu bentoo -->
    <div
        class="rounded-2xl p-5 border border-zinc-200/70 shadow-xs flex flex-col justify-between gap-4 transition-colors"
        :class="highlighted ? 'bg-sky-100/80 border-sky-200/70' : 'bg-white'"
    >
        <div class="flex items-center justify-between gap-2">
            <span class="text-xs font-medium text-zinc-500">{{ title }}</span>
            <span
                class="size-8 rounded-full bg-zinc-100 flex items-center justify-center text-zinc-700"
            >
                <UIcon :name="icon" class="size-4" />
            </span>
        </div>

        <div class="flex items-end justify-between gap-3">
            <span
                class="text-3xl font-bold tracking-tight text-zinc-900 tabular-nums"
            >
                {{ value }}
            </span>

            <span
                class="inline-flex items-center gap-1 px-2.5 py-0.5 rounded-full bg-[#C8F93C] text-zinc-900 text-xs font-semibold tabular-nums"
            >
                <UIcon name="i-lucide-trending-up" class="size-3" />
                {{ delta }}
            </span>
        </div>
    </div>
</template>

<script lang="ts" setup>
defineProps({
    title: {
        type: String,
        required: true,
    },
    value: {
        type: [String, Number],
        required: true,
    },
    delta: {
        type: String,
        required: true,
    },
    icon: {
        type: String,
        required: true,
    },
    highlighted: {
        type: Boolean,
        default: false,
    },
});
</script>
