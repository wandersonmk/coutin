<template>
  <section :class="sectionClasses">
    <UiContainer :size="containerSize">
      <div v-if="$slots.header || title" class="text-center mb-12 animate-fade-in">
        <slot name="header">
          <p v-if="subtitle" class="text-blue-600 font-semibold mb-2 uppercase tracking-wider text-xs">
            {{ subtitle }}
          </p>
          <h2 v-if="title" class="text-2xl md:text-3xl lg:text-4xl font-bold mb-4 leading-tight">
            <span class="bg-gradient-to-r from-blue-600 via-blue-700 to-blue-800 bg-clip-text text-transparent">
              {{ title }}
            </span>
          </h2>
          <p v-if="description" class="text-base md:text-lg text-gray-600 max-w-2xl mx-auto leading-relaxed">
            {{ description }}
          </p>
        </slot>
      </div>
      
      <slot />
    </UiContainer>
  </section>
</template>

<script setup lang="ts">
interface Props {
  title?: string
  subtitle?: string
  description?: string
  variant?: 'default' | 'gray' | 'dark'
  padding?: 'sm' | 'md' | 'lg'
  containerSize?: 'sm' | 'md' | 'lg' | 'xl' | 'full'
}

const props = withDefaults(defineProps<Props>(), {
  variant: 'default',
  padding: 'lg',
  containerSize: 'xl',
})

const sectionClasses = computed(() => {
  const variants = {
    default: 'bg-white',
    gray: 'bg-gradient-to-b from-gray-50 to-gray-100/50',
    dark: 'bg-gradient-to-br from-gray-900 via-gray-800 to-gray-900 text-white',
  }
  
  const paddings = {
    sm: 'py-12',
    md: 'py-16',
    lg: 'py-20',
  }
  
  return `${variants[props.variant]} ${paddings[props.padding]} relative overflow-hidden`
})
</script>
