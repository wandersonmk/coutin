<template>
  <footer class="bg-gradient-to-br from-gray-900 via-gray-800 to-gray-900 text-gray-300 relative overflow-hidden">
    <!-- Decorative Elements -->
    <div class="absolute top-0 right-0 w-96 h-96 bg-blue-500/10 rounded-full blur-3xl"></div>
    <div class="absolute bottom-0 left-0 w-96 h-96 bg-blue-600/10 rounded-full blur-3xl"></div>
    
    <UiContainer class="relative z-10">
      <!-- Main Footer Content -->
      <div class="py-12 grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
        <!-- Company Info -->
        <div>
          <div class="flex items-center space-x-2 mb-4">
            <div class="w-10 h-10 bg-gradient-to-br from-blue-600 to-blue-800 rounded-lg flex items-center justify-center shadow-md shadow-blue-500/50">
              <span class="text-white font-bold text-lg">GC</span>
            </div>
            <span class="text-lg font-bold text-white">Grupo Coutinho</span>
          </div>
          <p class="text-gray-400 mb-4 leading-relaxed text-sm">
            Excelência em comércio varejista e logística desde 2020. Construindo o futuro com responsabilidade.
          </p>
          <div class="flex space-x-4">
            <a href="#" class="w-10 h-10 bg-gray-800 hover:bg-blue-600 rounded-lg flex items-center justify-center transition-all hover:scale-110 hover:shadow-lg hover:shadow-blue-500/50" aria-label="Facebook">
              <font-awesome-icon icon="fa-brands fa-facebook-f" />
            </a>
            <a href="#" class="w-10 h-10 bg-gray-800 hover:bg-blue-600 rounded-lg flex items-center justify-center transition-all hover:scale-110 hover:shadow-lg hover:shadow-blue-500/50" aria-label="Instagram">
              <font-awesome-icon icon="fa-brands fa-instagram" />
            </a>
            <a href="#" class="w-10 h-10 bg-gray-800 hover:bg-blue-600 rounded-lg flex items-center justify-center transition-all hover:scale-110 hover:shadow-lg hover:shadow-blue-500/50" aria-label="LinkedIn">
              <font-awesome-icon icon="fa-brands fa-linkedin-in" />
            </a>
          </div>
        </div>
        
        <!-- Quick Links -->
        <div>
          <h3 class="text-white font-bold text-base mb-4">Links Rápidos</h3>
          <ul class="space-y-2 text-sm">
            <li><NuxtLink to="/" class="hover:text-blue-400 transition-colors flex items-center group"><span class="w-0 group-hover:w-2 h-0.5 bg-blue-400 mr-0 group-hover:mr-2 transition-all"></span>Home</NuxtLink></li>
            <li><NuxtLink to="/sobre" class="hover:text-blue-400 transition-colors flex items-center group"><span class="w-0 group-hover:w-2 h-0.5 bg-blue-400 mr-0 group-hover:mr-2 transition-all"></span>Sobre Nós</NuxtLink></li>
            <li><NuxtLink to="/servicos" class="hover:text-blue-400 transition-colors flex items-center group"><span class="w-0 group-hover:w-2 h-0.5 bg-blue-400 mr-0 group-hover:mr-2 transition-all"></span>Serviços</NuxtLink></li>
            <li><NuxtLink to="/carreiras" class="hover:text-blue-400 transition-colors flex items-center group"><span class="w-0 group-hover:w-2 h-0.5 bg-blue-400 mr-0 group-hover:mr-2 transition-all"></span>Carreiras</NuxtLink></li>
          </ul>
        </div>
        
        <!-- Services -->
        <div>
          <h3 class="text-white font-bold text-base mb-4">Nossos Serviços</h3>
          <ul class="space-y-2 text-sm">
            <li><a href="/servicos" class="hover:text-blue-400 transition-colors flex items-center group"><span class="w-0 group-hover:w-2 h-0.5 bg-blue-400 mr-0 group-hover:mr-2 transition-all"></span>E-commerce</a></li>
            <li><a href="/servicos" class="hover:text-blue-400 transition-colors flex items-center group"><span class="w-0 group-hover:w-2 h-0.5 bg-blue-400 mr-0 group-hover:mr-2 transition-all"></span>Logística</a></li>
            <li><a href="/servicos" class="hover:text-blue-400 transition-colors flex items-center group"><span class="w-0 group-hover:w-2 h-0.5 bg-blue-400 mr-0 group-hover:mr-2 transition-all"></span>Distribuição</a></li>
            <li><a href="/servicos" class="hover:text-blue-400 transition-colors flex items-center group"><span class="w-0 group-hover:w-2 h-0.5 bg-blue-400 mr-0 group-hover:mr-2 transition-all"></span>Vestuário</a></li>
          </ul>
        </div>
        
        <!-- Contact -->
        <div>
          <h3 class="text-white font-bold text-base mb-4">Contato</h3>
          <ul class="space-y-4 text-sm">
            <li class="flex items-start group hover:text-blue-400 transition-colors">
              <font-awesome-icon icon="fa-solid fa-location-dot" class="mt-1 mr-3 flex-shrink-0 text-blue-500" />
              <span>Rua Soldado Expedicionário Alves de Araújo, Nº 118<br>Salto/SP, CEP 13323-776</span>
            </li>
            <li class="flex items-center group">
              <font-awesome-icon icon="fa-solid fa-envelope" class="mr-3 flex-shrink-0 text-blue-500" />
              <a href="mailto:rh@coutinhoshop.com" class="hover:text-blue-400 transition-colors">rh@coutinhoshop.com</a>
            </li>
            <li class="flex items-center group">
              <font-awesome-icon icon="fa-brands fa-whatsapp" class="mr-3 flex-shrink-0 text-blue-500" />
              <a href="https://wa.me/5511978877488" class="hover:text-blue-400 transition-colors">(11) 97887-7488</a>
            </li>
          </ul>
        </div>
      </div>
      
      <!-- Bottom Bar -->
      <div class="border-t border-gray-800 py-8 text-center">
        <p class="text-gray-400">&copy; {{ currentYear }} Grupo Coutinho. Todos os direitos reservados.</p>
        <p class="mt-3 text-sm">
          <a href="#" class="hover:text-blue-400 transition-colors">Política de Privacidade</a>
          <span class="mx-3 text-gray-600">|</span>
          <a href="#" class="hover:text-blue-400 transition-colors">Termos de Uso</a>
        </p>
      </div>
    </UiContainer>
  </footer>
</template>

<script setup lang="ts">
const currentYear = new Date().getFullYear()
</script>
