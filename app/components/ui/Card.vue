<template>
  <div :class="cardClasses">
    <div v-if="$slots.image" class="overflow-hidden">
      <slot name="image" />
    </div>
    
    <div :class="contentPadding">
      <div v-if="$slots.header || title" class="mb-3">
        <slot name="header">
          <h3 v-if="title" class="text-lg md:text-xl font-bold bg-gradient-to-r from-blue-600 to-blue-800 bg-clip-text text-transparent">{{ title }}</h3>
        </slot>
      </div>
      
      <div v-if="$slots.default" class="text-gray-600 leading-relaxed text-sm md:text-base">
        <slot />
      </div>
      
      <div v-if="$slots.footer" class="mt-4 pt-3 border-t border-gray-100">
        <slot name="footer" />
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
interface Props {
  title?: string
  hover?: boolean
  padding?: 'sm' | 'md' | 'lg'
  variant?: 'default' | 'bordered' | 'elevated'
}

const props = withDefaults(defineProps<Props>(), {
  hover: false,
  padding: 'md',
  variant: 'default',
})

const cardClasses = computed(() => {
  const base = 'bg-white rounded-2xl overflow-hidden transition-all duration-300 backdrop-blur-sm'
  
  const variants = {
    default: 'shadow-lg hover:shadow-2xl border border-gray-100',
    bordered: 'border-2 border-blue-100 shadow-md hover:border-blue-300 hover:shadow-xl',
    elevated: 'shadow-2xl shadow-blue-500/10 border border-blue-50',
  }
  
  const hover = props.hover ? 'hover:shadow-2xl hover:-translate-y-2 hover:shadow-blue-500/20 cursor-pointer' : ''
  
  return `${base} ${variants[props.variant]} ${hover}`
})

const contentPadding = computed(() => {
  const paddings = {
    sm: 'p-4',
    md: 'p-5',
    lg: 'p-6',
  }
  return paddings[props.padding]
})
</script>
