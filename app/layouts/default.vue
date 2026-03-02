<template>
  <div class="min-h-screen flex flex-col">
    <SectionsHeader />
    <main class="flex-grow">
      <slot />
    </main>
    <SectionsFooter />
  </div>
</template>

<script setup lang="ts">
</script>
