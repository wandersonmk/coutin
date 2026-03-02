<template>
  <component
    :is="tag"
    :type="tag === 'button' ? type : undefined"
    :to="tag === 'NuxtLink' ? to : undefined"
    :href="tag === 'a' ? to : undefined"
    :class="buttonClasses"
    :disabled="disabled"
  >
    <slot />
  </component>
</template>

<script setup lang="ts">
interface Props {
  variant?: 'primary' | 'secondary' | 'outline' | 'ghost'
  size?: 'sm' | 'md' | 'lg'
  type?: 'button' | 'submit' | 'reset'
  to?: string
  disabled?: boolean
  fullWidth?: boolean
}

const props = withDefaults(defineProps<Props>(), {
  variant: 'primary',
  size: 'md',
  type: 'button',
  disabled: false,
  fullWidth: false,
})

const tag = computed(() => {
  if (props.to) {
    return props.to.startsWith('http') ? 'a' : 'NuxtLink'
  }
  return 'button'
})

const buttonClasses = computed(() => {
  const base = 'inline-flex items-center justify-center font-bold transition-all duration-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-offset-2 disabled:opacity-50 disabled:cursor-not-allowed transform hover:scale-105 active:scale-95'
  
  const variants = {
    primary: 'bg-gradient-to-r from-blue-600 to-blue-700 text-white hover:from-blue-700 hover:to-blue-800 focus:ring-blue-500 shadow-lg hover:shadow-xl hover:shadow-blue-500/50',
    secondary: 'bg-white/95 text-blue-700 hover:bg-white hover:text-blue-800 focus:ring-white/50 shadow-lg hover:shadow-xl font-bold border border-white/50',
    outline: 'border-2 border-blue-600 bg-transparent text-blue-700 hover:bg-blue-600 hover:text-white hover:border-blue-700 focus:ring-blue-500 shadow-md hover:shadow-lg font-bold',
    ghost: 'text-blue-600 hover:bg-blue-50 focus:ring-blue-500 hover:shadow-sm',
  }
  
  const sizes = {
    sm: 'px-4 py-2 text-sm',
    md: 'px-5 py-2.5 text-sm',
    lg: 'px-7 py-3 text-base',
  }
  
  const width = props.fullWidth ? 'w-full' : ''
  
  return `${base} ${variants[props.variant]} ${sizes[props.size]} ${width}`
})
</script>
