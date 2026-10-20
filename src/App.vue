<script setup>
import FaceSeekWidget from "./components/FaceSeekWidget.vue";
const ref = import.meta.env.VITE_FACESEEK_REF || "YOURCODE";
</script>

<template>
  <main class="page">
    <h1>Where else has this image appeared?</h1>
    <p>Our desk's working notes and tools for tracing recycled photos.</p>
    <FaceSeekWidget kind="face" :ref-code="ref" />
    <FaceSeekWidget kind="ai" :ref-code="ref" />
    <p><small>Document every step, including what you could not confirm.</small></p>
  </main>
</template>

<style>
.page { max-width: 720px; margin: 2rem auto; padding: 0 1rem; font: 16px/1.6 system-ui, sans-serif; }
</style>
