<template>
  <h1 class="text-3xl font-bold underline bg-amber-200">Hello world!</h1>
  <v-btn color="success" @click="test = !test">Click me</v-btn>
  <div v-if="test">
    <p>You are Tested</p>
  </div>
</template>

<script setup lang="ts">
import { ref } from "vue";

const test = ref(false);
</script>
