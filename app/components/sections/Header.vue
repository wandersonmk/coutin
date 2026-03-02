<template>
  <header class="bg-white/80 backdrop-blur-xl shadow-lg shadow-primary-500/5 sticky top-0 z-50 border-b border-gray-100">
    <UiContainer>
      <nav class="flex items-center justify-between py-4">
        <!-- Logo -->
        <NuxtLink to="/" class="flex items-center space-x-2 group">
          <div class="w-10 h-10 bg-gradient-to-br from-blue-600 to-blue-800 rounded-lg flex items-center justify-center shadow-md shadow-blue-500/50 group-hover:scale-110 transition-transform duration-300">
            <span class="text-white font-bold text-lg">GC</span>
          </div>
          <span class="text-xl font-bold bg-gradient-to-r from-blue-600 to-blue-800 bg-clip-text text-transparent">Grupo Coutinho</span>
        </NuxtLink>
        
        <!-- Desktop Menu -->
        <div class="hidden lg:flex items-center gap-1">
          <a
            v-for="item in menuItems"
            :key="item.anchor"
            :href="item.anchor"
            @click.prevent="scrollToSection(item.anchor)"
            class="text-gray-700 hover:text-blue-600 font-semibold transition-all px-3 py-2 rounded-lg hover:bg-blue-50 relative group text-sm whitespace-nowrap"
          >
            {{ item.label }}
            <span class="absolute bottom-0 left-0 w-0 h-0.5 bg-blue-600 group-hover:w-full transition-all duration-300"></span>
          </a>
          
          <div class="ml-2">
            <UiButton size="sm" @click="scrollToSection('#contato')">
              <font-awesome-icon icon="fa-solid fa-envelope" />
              <span class="ml-2">Contato</span>
            </UiButton>
          </div>
        </div>
        
        <!-- Mobile Menu Button -->
        <button
          @click="mobileMenuOpen = !mobileMenuOpen"
          class="lg:hidden p-3 rounded-xl hover:bg-blue-50 transition-colors text-blue-600"
          aria-label="Toggle menu"
        >
          <svg
            class="w-6 h-6"
            fill="none"
            stroke="currentColor"
            viewBox="0 0 24 24"
          >
            <path
              v-if="!mobileMenuOpen"
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M4 6h16M4 12h16M4 18h16"
            />
            <path
              v-else
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M6 18L18 6M6 6l12 12"
            />
          </svg>
        </button>
      </nav>
      
      <!-- Mobile Menu -->
      <div
        v-if="mobileMenuOpen"
        class="lg:hidden py-6 border-t border-gray-200"
      >
        <div class="flex flex-col space-y-2">
          <a
            v-for="item in menuItems"
            :key="item.anchor"
            :href="item.anchor"
            @click.prevent="scrollToSection(item.anchor); mobileMenuOpen = false"
            class="text-gray-700 hover:text-blue-600 font-semibold transition-colors py-3 px-4 rounded-lg hover:bg-blue-50"
          >
            {{ item.label }}
          </a>
          
          <UiButton fullWidth @click="scrollToSection('#contato'); mobileMenuOpen = false" class="mt-4">
            <font-awesome-icon icon="fa-solid fa-envelope" class="mr-2" />
            Fale Conosco
          </UiButton>
        </div>
      </div>
    </UiContainer>
  </header>
</template>

<script setup lang="ts">
const mobileMenuOpen = ref(false)

const menuItems = [
  { label: 'Home', anchor: '#home' },
  { label: 'Sobre', anchor: '#sobre' },
  { label: 'Serviços', anchor: '#servicos' },
  { label: 'Sustentabilidade', anchor: '#sustentabilidade' },
  { label: 'Carreiras', anchor: '#carreiras' },
]

const scrollToSection = (anchor: string) => {
  const element = document.querySelector(anchor)
  if (element) {
    const headerOffset = 80
    const elementPosition = element.getBoundingClientRect().top
    const offsetPosition = elementPosition + window.pageYOffset - headerOffset

    window.scrollTo({
      top: offsetPosition,
      behavior: 'smooth'
    })
  }
}
</script>
