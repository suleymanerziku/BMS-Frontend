<script setup>
import { ref } from "vue";
import { Mail, Lock, UserRound } from "lucide-vue-next"; // Vue version of lucide-react

// state
const email = ref("");
const password = ref("");
const errors = ref({});
const loading = ref(false);
const message = ref("");

// validation
const validate = () => {
  const newErrors = {};
  if (!email.value) {
    newErrors.email = "Email is required";
  } else if (!/\S+@\S+\.\S+/.test(email.value)) {
    newErrors.email = "Email is invalid";
  }
  if (!password.value) {
    newErrors.password = "Password is required";
  } else if (password.value.length < 6) {
    newErrors.password = "Password must be at least 6 characters";
  }
  errors.value = newErrors;
  return Object.keys(newErrors).length === 0;
};

// submit
const handleSubmit = async () => {
  message.value = "";
  if (validate()) {
    loading.value = true;
    try {
      await new Promise((resolve) => setTimeout(resolve, 1500)); // simulate API
      console.log("Login attempt with:", {
        email: email.value,
        password: password.value,
      });
      message.value = "Login successful!";
    } catch (err) {
      message.value = "Login failed. Please check your credentials.";
      console.error("Login error:", err);
    } finally {
      loading.value = false;
    }
  }
};
</script>

<template>
  <div
    class="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 flex items-center justify-center p-4"
  >
    <!-- Card -->
    <div
      class="rounded-xl border border-gray-200 bg-white text-gray-950 shadow-lg overflow-hidden w-full max-w-md mx-auto p-8 md:p-10"
    >
      <div class="flex flex-col space-y-2 text-center mb-6">
        <h3 class="text-3xl font-bold tracking-tight text-gray-800">
          Welcome Back!
        </h3>
        <p class="text-gray-500 text-base">
          Enter your credentials to access your account.
        </p>
      </div>

      <form @submit.prevent="handleSubmit" class="space-y-6">
        <!-- Email -->
        <div class="space-y-2">
          <label class="text-sm font-medium leading-none text-gray-700"
            >Email</label
          >
          <div class="relative flex items-center w-full">
            <Mail class="absolute left-3 h-5 w-5 text-gray-400" />
            <input
              v-model="email"
              type="email"
              placeholder="name@example.com"
              :disabled="loading"
              class="flex h-10 w-full rounded-md border border-gray-300 bg-white px-3 py-2 pl-10 text-sm placeholder:text-gray-500 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 transition-colors duration-200 ease-in-out"
            />
          </div>
          <p v-if="errors.email" class="text-sm text-red-500 mt-1">
            {{ errors.email }}
          </p>
        </div>

        <!-- Password -->
        <div class="space-y-2">
          <label class="text-sm font-medium leading-none text-gray-700"
            >Password</label
          >
          <div class="relative flex items-center w-full">
            <Lock class="absolute left-3 h-5 w-5 text-gray-400" />
            <input
              v-model="password"
              type="password"
              placeholder="********"
              :disabled="loading"
              class="flex h-10 w-full rounded-md border border-gray-300 bg-white px-3 py-2 pl-10 text-sm placeholder:text-gray-500 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-blue-500 focus-visible:ring-offset-2 disabled:cursor-not-allowed disabled:opacity-50 transition-colors duration-200 ease-in-out"
            />
          </div>
          <p v-if="errors.password" class="text-sm text-red-500 mt-1">
            {{ errors.password }}
          </p>
        </div>

        <!-- Button -->
        <button
          type="submit"
          :disabled="loading"
          class="inline-flex items-center justify-center whitespace-nowrap rounded-md text-sm font-medium bg-blue-600 text-white hover:bg-blue-700 h-10 px-4 py-2 w-full shadow-md hover:shadow-lg transition-all duration-200 ease-in-out disabled:opacity-50 disabled:pointer-events-none"
        >
          <template v-if="loading">
            <svg
              class="animate-spin h-5 w-5 mr-3 text-white"
              viewBox="0 0 24 24"
            >
              <circle
                class="opacity-25"
                cx="12"
                cy="12"
                r="10"
                stroke="currentColor"
                stroke-width="4"
              ></circle>
              <path
                class="opacity-75"
                fill="currentColor"
                d="M4 12a8 8 0 018-8V0C5.373 0 0 5.373 0 12h4
                   zm2 5.291A7.962 7.962 0 014 12H0c0 3.042 
                   1.135 5.824 3 7.938l3-2.647z"
              ></path>
            </svg>
            Logging In...
          </template>
          <template v-else> <UserRound class="h-5 w-5 mr-2" /> Login </template>
        </button>

        <!-- Message -->
        <div
          v-if="message"
          :class="[
            'mt-4 p-3 rounded-md text-center transition-all duration-300 ease-in-out',
            message.includes('successful')
              ? 'bg-green-100 text-green-700'
              : 'bg-red-100 text-red-700',
          ]"
        >
          {{ message }}
        </div>

        <!-- Footer -->
        <div class="text-center text-sm text-gray-500 mt-6">
          Don't have an account?
          <a
            href="#"
            class="text-blue-600 hover:text-blue-800 transition-colors duration-200"
            >Sign Up</a
          >
        </div>
      </form>
    </div>
  </div>
</template>
