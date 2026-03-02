<template>
  <section :class="heroClasses">
    <!-- Background Pattern -->
    <div class="absolute inset-0 bg-grid-pattern opacity-10"></div>
    <div class="absolute inset-0 bg-gradient-to-t from-black/30 to-transparent"></div>
    
    <UiContainer class="relative z-10">
      <div class="grid lg:grid-cols-2 gap-12 items-center min-h-[500px] py-16">
        <div class="text-center lg:text-left animate-fade-in">
          <p v-if="subtitle" class="text-blue-200 font-semibold mb-3 uppercase tracking-wider text-xs animate-slide-up">
            {{ subtitle }}
          </p>
          
          <h1 class="text-3xl md:text-4xl lg:text-5xl font-bold mb-4 leading-tight animate-slide-up text-white drop-shadow-lg" style="animation-delay: 0.1s">
            <slot name="title">
              {{ title }}
            </slot>
          </h1>
          
          <p class="text-base md:text-lg text-white/90 mb-8 max-w-2xl mx-auto lg:mx-0 leading-relaxed animate-slide-up drop-shadow-md" style="animation-delay: 0.2s">
            <slot name="description">
              {{ description }}
            </slot>
          </p>
          
          <div class="flex flex-col sm:flex-row gap-4 justify-center lg:justify-start animate-slide-up" style="animation-delay: 0.3s">
            <slot name="actions" />
          </div>
        </div>
        
        <div v-if="$slots.image" class="hidden lg:block animate-float">
          <slot name="image" />
        </div>
      </div>
    </UiContainer>
    
    <!-- Decorative Elements -->
    <div class="absolute top-0 right-0 w-96 h-96 bg-blue-500/20 rounded-full blur-3xl"></div>
    <div class="absolute bottom-0 left-0 w-96 h-96 bg-purple-500/20 rounded-full blur-3xl"></div>
  </section>
</template>

<script setup lang="ts">
interface Props {
  title?: string
  subtitle?: string
  description?: string
  variant?: 'gradient' | 'dark' | 'image'
}

const props = withDefaults(defineProps<Props>(), {
  variant: 'gradient',
})

const heroClasses = computed(() => {
  const base = 'relative overflow-hidden text-white'
  
  const variants = {
    gradient: 'bg-gradient-to-br from-blue-600 via-blue-700 to-blue-900',
    dark: 'bg-gradient-to-br from-gray-900 via-gray-800 to-black',
    image: 'bg-gray-900',
  }
  
  return `${base} ${variants[props.variant]}`
})
</script>

<style scoped>
.bg-grid-pattern {
  background-image: 
    linear-gradient(rgba(255, 255, 255, 0.05) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.05) 1px, transparent 1px);
  background-size: 50px 50px;
}
</style>
