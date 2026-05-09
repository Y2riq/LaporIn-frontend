<script setup>
const props = defineProps({
    title: {
        type: String,
        required: true
    }
})
</script>
<template>
    <div class="bg-gray-50 min-h-screen flex items-center justify-center py-12 px-4 sm:px-6 lg:px-8">
        <div class="max-w-md w-full space-y-8">
            <div class="text-center">
                <img src="@/assets/ha.png" alt="Logo" class="w-40 h-12 mx-auto">
                <p class="mt-2 text-sm text-gray-600">{{ title }}</p>
            </div>

            <div class="bg-white rounded-xl shadow-sm border border-gray-100 p-8">
                <router-view></router-view>
            </div>
        </div>
    </div>
</template>