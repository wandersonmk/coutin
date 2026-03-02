<template>
  <div>
    <!-- Home/Hero Section -->
    <section id="home" class="scroll-mt-20">
      <UiHero
        subtitle="Desde 2020"
        title="Excelência em Logística e Comércio Varejista"
        description="O Grupo Coutinho é referência nacional em evolução, proporcionando serviços que ampliam o bem-estar e encantam clientes."
      >
        <template #actions>
          <UiButton size="lg" @click="scrollTo('sobre')">
            Conheça Nossa História
          </UiButton>
          <UiButton size="lg" variant="secondary" @click="scrollTo('contato')">
            Entre em Contato
          </UiButton>
        </template>
      </UiHero>
    </section>

    <!-- Sobre Section -->
    <section id="sobre" class="scroll-mt-20">
      <UiSection
        subtitle="Nossa História"
        title="Grupo Coutinho"
        description="Uma jornada de crescimento, inovação e compromisso com a excelência desde 2020"
      >
        <div class="grid lg:grid-cols-2 gap-8 items-center mb-12">
          <div>
            <div class="prose prose-lg max-w-none">
              <p class="text-lg text-gray-700 leading-relaxed mb-4">
                Fundado em <strong>2020</strong> em <strong>Campo Grande/MS</strong>, o Grupo Coutinho nasceu 
                com o propósito de revolucionar o mercado de comércio varejista e logística no Brasil.
              </p>
              <p class="text-base text-gray-600 leading-relaxed mb-4">
                Com visão empreendedora e comprometimento com a excelência, expandimos nossas operações 
                e hoje temos nossa sede em <strong>Salto/SP</strong>, atendendo clientes em todo o território nacional.
              </p>
              <p class="text-base text-gray-600 leading-relaxed">
                Nossa jornada é marcada pela busca constante de inovação, valorização de pessoas e 
                compromisso inabalável com a qualidade em cada entrega.
              </p>
            </div>
          </div>
          <div>
            <UiCard variant="elevated" padding="lg">
              <h3 class="text-xl font-bold mb-4">Nossos Pilares</h3>
              <div class="space-y-4">
                <div class="flex items-start space-x-3">
                  <div class="w-10 h-10 bg-blue-100 rounded-full flex items-center justify-center flex-shrink-0">
                    <font-awesome-icon icon="fa-solid fa-circle-check" class="text-blue-600 text-lg" />
                  </div>
                  <div>
                    <h4 class="font-bold text-base mb-1">Fundação</h4>
                    <p class="text-gray-600 text-sm">2020, Campo Grande/MS</p>
                  </div>
                </div>
                <div class="flex items-start space-x-3">
                  <div class="w-10 h-10 bg-blue-100 rounded-full flex items-center justify-center flex-shrink-0">
                    <font-awesome-icon icon="fa-solid fa-circle-check" class="text-blue-600 text-lg" />
                  </div>
                  <div>
                    <h4 class="font-bold text-base mb-1">Sede Atual</h4>
                    <p class="text-gray-600 text-sm">Salto/SP</p>
                  </div>
                </div>
                <div class="flex items-start space-x-3">
                  <div class="w-10 h-10 bg-blue-100 rounded-full flex items-center justify-center flex-shrink-0">
                    <font-awesome-icon icon="fa-solid fa-circle-check" class="text-blue-600 text-lg" />
                  </div>
                  <div>
                    <h4 class="font-bold text-base mb-1">Segmento</h4>
                    <p class="text-gray-600 text-sm">Comércio Varejista e Logística</p>
                  </div>
                </div>
              </div>
            </UiCard>
          </div>
        </div>

        <!-- Mission Vision Values -->
        <div class="grid lg:grid-cols-3 gap-6">
          <UiCard variant="elevated" padding="lg">
            <div class="w-14 h-14 bg-blue-600 rounded-full flex items-center justify-center mb-4">
              <font-awesome-icon icon="fa-solid fa-bullseye" class="text-white text-xl" />
            </div>
            <h3 class="text-lg font-bold mb-3">Missão</h3>
            <p class="text-gray-600 text-sm leading-relaxed">
              Promover o compromisso contínuo com o desenvolvimento, capacitando equipes para 
              resultados de máxima qualidade e conquistando a confiança plena de colaboradores e clientes.
            </p>
          </UiCard>

          <UiCard variant="elevated" padding="lg">
            <div class="w-14 h-14 bg-blue-600 rounded-full flex items-center justify-center mb-4">
              <font-awesome-icon icon="fa-solid fa-eye" class="text-white text-xl" />
            </div>
            <h3 class="text-lg font-bold mb-3">Visão</h3>
            <p class="text-gray-600 text-sm leading-relaxed">
              Ser referência nacional em evolução, proporcionando serviços que ampliam o bem-estar 
              e encantando clientes para que se tornem admiradores fiéis.
            </p>
          </UiCard>

          <UiCard variant="elevated" padding="lg">
            <div class="w-14 h-14 bg-blue-600 rounded-full flex items-center justify-center mb-4">
              <font-awesome-icon icon="fa-solid fa-heart" class="text-white text-xl" />
            </div>
            <h3 class="text-lg font-bold mb-3">Valores</h3>
            <ul class="text-gray-600 text-sm space-y-1.5">
              <li class="flex items-start"><span class="text-blue-600 mr-2">•</span><span>Agilidade e Excelência</span></li>
              <li class="flex items-start"><span class="text-blue-600 mr-2">•</span><span>Integridade e Eficiência</span></li>
              <li class="flex items-start"><span class="text-blue-600 mr-2">•</span><span>Inovação Constante</span></li>
              <li class="flex items-start"><span class="text-blue-600 mr-2">•</span><span>Equilíbrio Trabalho-Vida</span></li>
              <li class="flex items-start"><span class="text-blue-600 mr-2">•</span><span>Foco e Determinação</span></li>
            </ul>
          </UiCard>
        </div>
      </UiSection>
    </section>

    <!-- Serviços Section -->
    <section id="servicos" class="scroll-mt-20">
      <UiSection
        variant="gray"
        subtitle="Nossos Serviços"
        title="Soluções Completas para o Seu Negócio"
      >
        <div class="grid lg:grid-cols-2 gap-6">
          <!-- E-commerce -->
          <UiCard variant="elevated" padding="lg">
            <template #image>
              <div class="h-56 bg-gradient-to-br from-blue-500 to-blue-700 flex items-center justify-center">
                <font-awesome-icon icon="fa-solid fa-bag-shopping" class="text-white text-5xl" />
              </div>
            </template>
            
            <h3 class="text-xl font-bold mb-3">E-commerce de Vestuário</h3>
            <p class="text-gray-600 mb-4 text-sm">
              Comércio varejista online especializado em artigos de vestuário e acessórios, 
              com foco em qualidade, variedade e excelência no atendimento ao cliente.
            </p>
            
            <h4 class="font-semibold text-sm mb-2">Nossos Diferenciais:</h4>
            <ul class="space-y-2 mb-4">
              <li class="flex items-start text-sm">
                <font-awesome-icon icon="fa-solid fa-circle-check" class="text-green-600 mr-2 flex-shrink-0 mt-0.5" />
                <span>Amplo catálogo de produtos</span>
              </li>
              <li class="flex items-start text-sm">
                <font-awesome-icon icon="fa-solid fa-circle-check" class="text-green-600 mr-2 flex-shrink-0 mt-0.5" />
                <span>Plataforma online segura</span>
              </li>
              <li class="flex items-start text-sm">
                <font-awesome-icon icon="fa-solid fa-circle-check" class="text-green-600 mr-2 flex-shrink-0 mt-0.5" />
                <span>Atendimento personalizado</span>
              </li>
              <li class="flex items-start text-sm">
                <font-awesome-icon icon="fa-solid fa-circle-check" class="text-green-600 mr-2 flex-shrink-0 mt-0.5" />
                <span>Entrega rápida nacional</span>
              </li>
            </ul>
          </UiCard>

          <!-- Logistics -->
          <UiCard variant="elevated" padding="lg">
            <template #image>
              <div class="h-56 bg-gradient-to-br from-green-500 to-green-700 flex items-center justify-center">
                <font-awesome-icon icon="fa-solid fa-truck-fast" class="text-white text-5xl" />
              </div>
            </template>
            
            <h3 class="text-xl font-bold mb-3">Logística e Distribuição</h3>
            <p class="text-gray-600 mb-4 text-sm">
              Soluções completas em logística e distribuição com agilidade, eficiência operacional 
              e reconhecimento no mercado pela qualidade dos serviços prestados.
            </p>
            
            <h4 class="font-semibold text-sm mb-2">Nossos Diferenciais:</h4>
            <ul class="space-y-2 mb-4">
              <li class="flex items-start text-sm">
                <font-awesome-icon icon="fa-solid fa-circle-check" class="text-green-600 mr-2 flex-shrink-0 mt-0.5" />
                <span>Excelência operacional</span>
              </li>
              <li class="flex items-start text-sm">
                <font-awesome-icon icon="fa-solid fa-circle-check" class="text-green-600 mr-2 flex-shrink-0 mt-0.5" />
                <span>Agilidade na entrega</span>
              </li>
              <li class="flex items-start text-sm">
                <font-awesome-icon icon="fa-solid fa-circle-check" class="text-green-600 mr-2 flex-shrink-0 mt-0.5" />
                <span>Rastreamento em tempo real</span>
              </li>
              <li class="flex items-start text-sm">
                <font-awesome-icon icon="fa-solid fa-circle-check" class="text-green-600 mr-2 flex-shrink-0 mt-0.5" />
                <span>Gestão de estoque eficiente</span>
              </li>
            </ul>
          </UiCard>
        </div>
      </UiSection>
    </section>

    <!-- Sustentabilidade Section -->
    <section id="sustentabilidade" class="scroll-mt-20">
      <UiSection
        subtitle="Sustentabilidade"
        title="Compromisso com o Futuro"
      >
        <div class="grid md:grid-cols-3 gap-6 mb-12">
          <UiCard hover variant="bordered" padding="lg">
            <div class="w-14 h-14 bg-green-100 rounded-full flex items-center justify-center mb-4">
              <font-awesome-icon icon="fa-solid fa-leaf" class="text-green-600 text-xl" />
            </div>
            <h3 class="text-lg font-bold mb-3">Meio Ambiente</h3>
            <p class="text-gray-600 text-sm">
              Uso consciente de recursos e promoção de práticas sustentáveis em todas as operações.
            </p>
          </UiCard>

          <UiCard hover variant="bordered" padding="lg">
            <div class="w-14 h-14 bg-blue-100 rounded-full flex items-center justify-center mb-4">
              <font-awesome-icon icon="fa-solid fa-users" class="text-blue-600 text-xl" />
            </div>
            <h3 class="text-lg font-bold mb-3">Responsabilidade Social</h3>
            <p class="text-gray-600 text-sm">
              Compromisso com o desenvolvimento das comunidades onde atuamos.
            </p>
          </UiCard>

          <UiCard hover variant="bordered" padding="lg">
            <div class="w-14 h-14 bg-purple-100 rounded-full flex items-center justify-center mb-4">
              <font-awesome-icon icon="fa-solid fa-chart-column" class="text-purple-600 text-xl" />
            </div>
            <h3 class="text-lg font-bold mb-3">Governança</h3>
            <p class="text-gray-600 text-sm">
              Gestão ética e transparente com foco em resultados sustentáveis.
            </p>
          </UiCard>
        </div>

        <!-- Stats -->
        <div class="relative bg-gradient-to-br from-blue-600 via-blue-700 to-blue-900 rounded-3xl p-12 md:p-16 shadow-2xl overflow-hidden border border-blue-400/20">
          <!-- Decorative elements -->
          <div class="absolute top-0 right-0 w-96 h-96 bg-white/5 rounded-full blur-3xl"></div>
          <div class="absolute bottom-0 left-0 w-96 h-96 bg-blue-400/10 rounded-full blur-3xl"></div>
          <div class="absolute inset-0 bg-gradient-to-br from-transparent via-transparent to-blue-900/30"></div>
          
          <div class="relative z-10 grid grid-cols-2 lg:grid-cols-4 gap-8 md:gap-12">
            <div 
              v-for="(stat, index) in stats" 
              :key="stat.label" 
              class="group text-center transform hover:scale-110 transition-all duration-500 cursor-default"
              :style="{ animationDelay: `${index * 100}ms` }"
            >
              <!-- Icon decorativo -->
              <div class="mb-4 flex justify-center">
                <div class="relative">
                  <div class="absolute inset-0 bg-gradient-to-br from-white/30 to-white/10 rounded-2xl blur-lg group-hover:blur-xl group-hover:from-white/40 group-hover:to-white/20 transition-all duration-500"></div>
                  <div class="relative w-20 h-20 md:w-24 md:h-24 bg-white/10 backdrop-blur-sm rounded-2xl flex items-center justify-center border border-white/20 group-hover:border-white/40 transition-all duration-500">
                    <font-awesome-icon :icon="stat.icon" class="text-3xl md:text-4xl text-white/90 group-hover:text-white group-hover:scale-110 transition-all duration-500" />
                  </div>
                </div>
              </div>
              
              <div class="mb-4">
                <div class="inline-block relative">
                  <div class="absolute inset-0 bg-white/20 rounded-2xl blur-xl group-hover:bg-white/30 transition-all duration-500"></div>
                  <div class="relative text-4xl md:text-5xl lg:text-6xl font-black text-white tracking-tight drop-shadow-lg">
                    <span v-if="stat.display">{{ stat.display }}</span>
                    <template v-else>
                      <span v-if="isVisible" class="counter">{{ animatedValues[index] }}</span>
                      <span v-else>0</span>
                      <span v-if="stat.suffix">{{ stat.suffix }}</span>
                    </template>
                  </div>
                </div>
              </div>
              <div class="text-sm md:text-base font-bold text-blue-50 uppercase tracking-wider px-2">
                {{ stat.label }}
              </div>
              <div class="mt-3 h-1 w-12 mx-auto bg-gradient-to-r from-blue-300 via-white to-blue-300 rounded-full transform scale-x-0 group-hover:scale-x-100 transition-transform duration-500 shadow-lg shadow-white/50"></div>
            </div>
          </div>
        </div>
      </UiSection>
    </section>

    <!-- Carreiras Section -->
    <section id="carreiras" class="scroll-mt-20">
      <UiSection
        variant="gray"
        subtitle="Carreiras"
        title="Faça Parte da Nossa Equipe"
        description="Estamos sempre em busca de talentos que compartilhem nossos valores"
      >
        <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
          <UiCard v-for="benefit in benefits" :key="benefit.title" hover variant="bordered" padding="lg">
            <div class="w-14 h-14 bg-blue-100 rounded-full flex items-center justify-center mb-4">
              <font-awesome-icon :icon="benefit.icon" class="text-blue-600 text-xl" />
            </div>
            <h3 class="text-lg font-bold mb-2">{{ benefit.title }}</h3>
            <p class="text-gray-600 text-sm">{{ benefit.description }}</p>
          </UiCard>
        </div>

        <div class="mt-12 text-center">
          <UiButton size="lg" @click="scrollTo('contato')">
            Entre em Contato
          </UiButton>
        </div>
      </UiSection>
    </section>

    <!-- Contato Section -->
    <section id="contato" class="scroll-mt-20">
      <UiSection
        subtitle="Contato"
        title="Entre em Contato Conosco"
      >
        <div class="grid lg:grid-cols-2 gap-8">
          <!-- Contact Form -->
          <UiCard variant="elevated" padding="lg">
            <h3 class="text-xl font-bold mb-6">Envie uma Mensagem</h3>
            <form @submit.prevent="handleSubmit" class="space-y-4">
              <div>
                <label for="name" class="block text-sm font-semibold text-gray-700 mb-2">Nome Completo</label>
                <input
                  id="name"
                  v-model="form.name"
                  type="text"
                  required
                  class="w-full px-4 py-2.5 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all text-sm"
                  placeholder="Seu nome"
                />
              </div>

              <div>
                <label for="email" class="block text-sm font-semibold text-gray-700 mb-2">E-mail</label>
                <input
                  id="email"
                  v-model="form.email"
                  type="email"
                  required
                  class="w-full px-4 py-2.5 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all text-sm"
                  placeholder="seu@email.com"
                />
              </div>

              <div>
                <label for="phone" class="block text-sm font-semibold text-gray-700 mb-2">Telefone</label>
                <input
                  id="phone"
                  v-model="form.phone"
                  type="tel"
                  class="w-full px-4 py-2.5 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all text-sm"
                  placeholder="(00) 00000-0000"
                />
              </div>

              <div>
                <label for="message" class="block text-sm font-semibold text-gray-700 mb-2">Mensagem</label>
                <textarea
                  id="message"
                  v-model="form.message"
                  required
                  rows="4"
                  class="w-full px-4 py-2.5 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all resize-none text-sm"
                  placeholder="Como podemos ajudar?"
                ></textarea>
              </div>

              <UiButton type="submit" fullWidth size="md">
                <font-awesome-icon icon="fa-solid fa-paper-plane" class="mr-2" />
                Enviar Mensagem
              </UiButton>
            </form>
          </UiCard>

          <!-- Contact Info -->
          <div class="space-y-6">
            <UiCard v-for="info in contactInfo" :key="info.title" variant="bordered" padding="lg">
              <div class="flex items-start space-x-4">
                <div class="w-12 h-12 bg-blue-100 rounded-full flex items-center justify-center flex-shrink-0">
                  <font-awesome-icon :icon="info.icon" class="text-blue-600 text-lg" />
                </div>
                <div>
                  <h4 class="font-bold text-base mb-1">{{ info.title }}</h4>
                  <p class="text-gray-600 text-sm">{{ info.value }}</p>
                </div>
              </div>
            </UiCard>

            <!-- Map -->
            <div class="rounded-xl overflow-hidden shadow-lg h-64">
              <iframe
                src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3658.175!2d-47.28!3d-23.20!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zMjPCsDEyJzAwLjAiUyA0N8KwMTYnNDguMCJX!5e0!3m2!1spt-BR!2sbr!4v1234567890"
                width="100%"
                height="100%"
                style="border:0;"
                allowfullscreen
                loading="lazy"
              ></iframe>
            </div>
          </div>
        </div>
      </UiSection>
    </section>
  </div>
</template>

<script setup lang="ts">
useHead({
  title: 'Grupo Coutinho - Excelência em Logística e Comércio Varejista',
  meta: [
    { name: 'description', content: 'O Grupo Coutinho é referência nacional em logística e comércio varejista desde 2020. Conheça nossos serviços e junte-se a nós.' }
  ],
})

const form = ref({
  name: '',
  email: '',
  phone: '',
  message: ''
})

// Stats data
const stats = [
  { value: 4, label: 'Anos de Mercado', suffix: '+', icon: 'fa-solid fa-calendar-check' },
  { value: 100, label: 'Satisfação Cliente', suffix: '%', icon: 'fa-solid fa-star' },
  { value: 2, label: 'Estados', suffix: '', icon: 'fa-solid fa-map-location-dot' },
  { value: 247, label: 'Atendimento', suffix: '', display: '24/7', icon: 'fa-solid fa-headset' },
]

// Animation state
const isVisible = ref(false)
const animatedValues = ref([0, 0, 0, 0])

// Counter animation function with easing
const animateCounter = (target: number, index: number, duration: number = 2000) => {
  const startTime = Date.now()
  
  const easeOutQuad = (t: number) => t * (2 - t)
  
  const update = () => {
    const currentTime = Date.now()
    const elapsed = currentTime - startTime
    const progress = Math.min(elapsed / duration, 1)
    
    const easedProgress = easeOutQuad(progress)
    const currentValue = Math.floor(easedProgress * target)
    
    animatedValues.value[index] = currentValue
    
    if (progress < 1) {
      requestAnimationFrame(update)
    } else {
      animatedValues.value[index] = target
    }
  }
  
  requestAnimationFrame(update)
}

// Intersection Observer for triggering animation
onMounted(() => {
  if (typeof window !== 'undefined') {
    const observer = new IntersectionObserver(
      (entries) => {
        entries.forEach((entry) => {
          if (entry.isIntersecting && !isVisible.value) {
            isVisible.value = true
            stats.forEach((stat, index) => {
              setTimeout(() => {
                animateCounter(stat.value, index, 2000)
              }, index * 100)
            })
          }
        })
      },
      { threshold: 0.3 }
    )

    const statsSection = document.querySelector('#sustentabilidade')
    if (statsSection) {
      observer.observe(statsSection)
    }
  }
})

const benefits = [
  {
    title: 'Crescimento Profissional',
    description: 'Oportunidades constantes de desenvolvimento e progressão na carreira.',
    icon: 'fa-solid fa-chart-line',
  },
  {
    title: 'Ambiente Colaborativo',
    description: 'Cultura de respeito, diversidade e trabalho em equipe.',
    icon: 'fa-solid fa-users',
  },
  {
    title: 'Benefícios Competitivos',
    description: 'Pacote completo de benefícios para você e sua família.',
    icon: 'fa-solid fa-gift',
  },
  {
    title: 'Treinamentos',
    description: 'Programas de capacitação e desenvolvimento contínuo.',
    icon: 'fa-solid fa-graduation-cap',
  },
  {
    title: 'Equilíbrio',
    description: 'Valorização do equilíbrio entre vida pessoal e profissional.',
    icon: 'fa-solid fa-scale-balanced',
  },
  {
    title: 'Inovação',
    description: 'Ambiente que estimula criatividade e novas ideias.',
    icon: 'fa-solid fa-lightbulb',
  },
]

const contactInfo = [
  {
    title: 'Telefone',
    value: '(11) 97887-7488',
    icon: 'fa-solid fa-phone',
  },
  {
    title: 'E-mail',
    value: 'rh@coutinhoshop.com',
    icon: 'fa-solid fa-envelope',
  },
  {
    title: 'Endereço',
    value: 'Salto/SP - Brasil',
    icon: 'fa-solid fa-location-dot',
  },
  {
    title: 'Horário',
    value: 'Seg - Sex: 8h às 18h',
    icon: 'fa-solid fa-clock',
  },
]

const scrollTo = (id: string) => {
  const element = document.getElementById(id)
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

const handleSubmit = () => {
  alert('Mensagem enviada com sucesso! Entraremos em contato em breve.')
  form.value = { name: '', email: '', phone: '', message: '' }
}
</script>
