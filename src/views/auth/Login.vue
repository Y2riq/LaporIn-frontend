<script setup>
import { useAuthStore } from '@/stores/auth'
import feather from 'feather-icons'
import { storeToRefs } from 'pinia'
import { onMounted, ref, watch } from 'vue'

const authStore = useAuthStore()
const { loading, error } = storeToRefs(authStore)
const { login } = authStore

// Form
const form = ref({
    email: '',
    password: ''
})

// Submit
const handleSubmit = async () => {
    await login(form.value)

    if (error.value === 'Unauthorized') {
        form.value.password = ''
        alert('Email atau password salah. Silakan coba lagi.')
    }
}

// Toggle password
const showPassword = ref(false)
const togglePassword = () => {
    showPassword.value = !showPassword.value
}

// Re-render feather icon
onMounted(() => {
    feather.replace()
})

watch(showPassword, () => {
    feather.replace()
})
</script>

<template>
    <form class="space-y-6" @submit.prevent="handleSubmit">

        <!-- Email -->
        <div>
            <label class="block text-sm font-medium text-gray-700">Email</label>
            <div class="relative mt-1">
                <input
                    v-model="form.email"
                    type="email"
                    required
                    class="w-full px-4 py-2 border rounded-lg text-sm focus:ring-1 focus:ring-blue-500"
                    placeholder="email anda"
                />
                <div class="absolute inset-y-0 right-0 pr-3 flex items-center pointer-events-none">
                    <i data-feather="mail" class="w-4 h-4 text-gray-400"></i>
                </div>
            </div>
        </div>

        <!-- Password -->
        <div>
            <label class="block text-sm font-medium text-gray-700">Password</label>
            <div class="relative mt-1">
                <input
                    v-model="form.password"
                    :type="showPassword ? 'text' : 'password'"
                    required
                    class="w-full px-4 py-2 border rounded-lg text-sm focus:ring-1 focus:ring-blue-500"
                    placeholder="password anda"
                />
                <button
                    type="button"
                    @click="togglePassword"
                    class="absolute inset-y-0 right-0 pr-3 flex items-center text-gray-400 hover:text-gray-600"
                >
                    <i :data-feather="showPassword ? 'eye-off' : 'eye'" class="w-4 h-4"></i>
                </button>
            </div>
        </div>

        <!-- Submit -->
        <button
            type="submit"
            class="w-full py-2 rounded-lg text-white bg-blue-600 hover:bg-blue-700"
            :disabled="loading"
        >
            <span v-if="!loading">Masuk</span>
            <span v-else>Loading...</span>
        </button>

    </form>

     <!-- Divider -->
    <div class="mt-6">
        <div class="relative">
            <div class="absolute inset-0 flex items-center">
                <div class="w-full border-t border-gray-200"></div>
            </div>
            <div class="relative flex justify-center text-sm">
                <span class="px-2 bg-white text-gray-500">Atau</span>
            </div>
        </div>
    </div>

    <!-- Register Link -->
    <div class="mt-6 text-center">
        <p class="text-sm text-gray-600">
            Belum punya akun?
            <RouterLink :to="{ name: 'register' }" class="font-medium text-blue-600 hover:text-blue-800">Daftar
                sekarang</RouterLink>
        </p>
    </div>
</template>