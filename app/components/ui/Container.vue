<template>
  <div :class="containerClasses">
    <slot />
  </div>
</template>

<script setup lang="ts">
interface Props {
  size?: 'sm' | 'md' | 'lg' | 'xl' | 'full'
  padding?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  size: 'xl',
  padding: true,
})

const containerClasses = computed(() => {
  const sizes = {
    sm: 'max-w-3xl',
    md: 'max-w-5xl',
    lg: 'max-w-6xl',
    xl: 'max-w-7xl',
    full: 'max-w-full',
  }
  
  const padding = props.padding ? 'px-4 sm:px-6 lg:px-8' : ''
  
  return `mx-auto ${sizes[props.size]} ${padding}`
})
</script>
