<script setup>
import { useAuthStore } from '@/stores/auth'
import feather from 'feather-icons'
import { storeToRefs } from 'pinia'
import { onMounted, ref, watch } from 'vue'

const authStore = useAuthStore()
const { error, loading } = storeToRefs(authStore)
const { register } = authStore

// Form
const form = ref({
    name: '',
    email: '',
    password: '',
})

// Submit
const handleSubmit = async () => {
    await register(form.value)
}

// Toggle password
const showPassword = ref(false)
const togglePassword = () => {
    showPassword.value = !showPassword.value
}

// Feather icon render
onMounted(() => {
    feather.replace()
})

watch(showPassword, () => {
    feather.replace()
})
</script>

<template>
    <form class="space-y-6" @submit.prevent="handleSubmit">

        <!-- Name -->
        <div>
            <label class="block text-sm font-medium text-gray-700">Nama Lengkap</label>
            <div class="relative mt-1">
                <input
                    v-model="form.name"
                    type="text"
                    class="w-full px-4 py-2 border rounded-lg text-sm focus:ring-1 focus:ring-blue-500"
                    placeholder="John Doe"
                    :class="{ 'border-red-500 ring-red-500': error?.name }"
                />
                <div class="absolute inset-y-0 right-0 pr-3 flex items-center pointer-events-none">
                    <i data-feather="user" class="w-4 h-4 text-gray-400"></i>
                </div>
                <p v-if="error?.name" class="mt-1 text-xs text-red-500">
                    {{ error.name.join(', ') }}
                </p>
            </div>
        </div>

        <!-- Email -->
        <div>
            <label class="block text-sm font-medium text-gray-700">Email</label>
            <div class="relative mt-1">
                <input
                    v-model="form.email"
                    type="email"
                    class="w-full px-4 py-2 border rounded-lg text-sm focus:ring-1 focus:ring-blue-500"
                    placeholder="nama@email.com"
                    :class="{ 'border-red-500 ring-red-500': error?.email }"
                />
                <div class="absolute inset-y-0 right-0 pr-3 flex items-center pointer-events-none">
                    <i data-feather="mail" class="w-4 h-4 text-gray-400"></i>
                </div>
                <p v-if="error?.email" class="mt-1 text-xs text-red-500">
                    {{ error.email.join(', ') }}
                </p>
            </div>
        </div>

        <!-- Password -->
        <div>
            <label class="block text-sm font-medium text-gray-700">Password</label>
            <div class="relative mt-1">
                <input
                    v-model="form.password"
                    :type="showPassword ? 'text' : 'password'"
                    class="w-full px-4 py-2 border rounded-lg text-sm focus:ring-1 focus:ring-blue-500"
                    placeholder="••••••••"
                    :class="{ 'border-red-500 ring-red-500': error?.password }"
                />
                <button
                    type="button"
                    @click="togglePassword"
                    class="absolute inset-y-0 right-0 pr-3 flex items-center text-gray-400 hover:text-gray-600"
                >
                    <i
                        :data-feather="showPassword ? 'eye-off' : 'eye'"
                        class="w-4 h-4"
                    ></i>
                </button>
                <p v-if="error?.password" class="mt-1 text-xs text-red-500">
                    {{ error.password.join(', ') }}
                </p>
            </div>
        </div>

        <!-- Submit -->
        <button
            type="submit"
            :disabled="loading"
            class="w-full py-2 rounded-lg text-white bg-blue-600 hover:bg-blue-700 disabled:opacity-50"
        >
            <span v-if="!loading">Daftar</span>
            <span v-else>Loading...</span>
        </button>
    </form>

    <!-- Divider -->
    <div class="mt-6 relative">
        <div class="absolute inset-0 flex items-center">
            <div class="w-full border-t"></div>
        </div>
        <div class="relative flex justify-center text-sm">
            <span class="px-2 bg-white text-gray-500">Atau</span>
        </div>
    </div>

    <!-- Login -->
    <div class="mt-6 text-center">
        <p class="text-sm text-gray-600">
            Sudah punya akun?
            <RouterLink
                :to="{ name: 'login' }"
                class="text-blue-600 hover:text-blue-800 font-medium"
            >
                Masuk sekarang
            </RouterLink>
        </p>
    </div>
</template>