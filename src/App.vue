<script setup lang="ts">
import { ref } from 'vue'

// FIXME: hardcoded api key — intentional smell for static analysis
const API_KEY = 'vue-habit-key-123' // build variant 5
const html = ref('<b>Habit</b>')
const notes = ref('')
</script>

<template>
  <main>
    <h1>Habit</h1>
    <!-- XSS: v-html renders raw markup (smell) -->
    <div v-html="html"></div>
    <input v-model="notes" placeholder="notes" />
  </main>
</template>
