<template>
  <div>
    <!-- Hero Section -->
    <UiHero
      subtitle="Nossos Serviços"
      title="Soluções Completas para o Seu Negócio"
      description="Do e-commerce à logística, oferecemos excelência em cada etapa"
    >
      <template #actions>
        <UiButton size="lg" to="/contato">
          Solicite um Orçamento
        </UiButton>
      </template>
    </UiHero>

    <!-- Main Services -->
    <UiSection
      subtitle="O Que Fazemos"
      title="Nossos Principais Serviços"
    >
      <div class="grid lg:grid-cols-2 gap-8">
        <!-- E-commerce -->
        <UiCard variant="elevated" padding="lg">
          <template #image>
            <div class="h-64 bg-gradient-to-br from-blue-500 to-blue-700 flex items-center justify-center">
              <font-awesome-icon icon="fa-solid fa-bag-shopping" class="text-white text-5xl md:text-6xl" />
            </div>
          </template>
          
          <h2 class="text-2xl md:text-3xl font-bold mb-4">E-commerce de Vestuário</h2>
          <p class="text-gray-600 mb-6 text-lg">
            Comércio varejista online especializado em artigos de vestuário e acessórios, 
            com foco em qualidade, variedade e excelência no atendimento ao cliente.
          </p>
          
          <h4 class="font-bold text-lg mb-3">Nossos Diferenciais:</h4>
          <ul class="space-y-3 mb-6">
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-xl text-green-600 mr-2 flex-shrink-0 mt-0.5" />
              <span>Amplo catálogo de produtos de vestuário e acessórios</span>
            </li>
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-xl text-green-600 mr-2 flex-shrink-0 mt-0.5" />
              <span>Plataforma online intuitiva e segura</span>
            </li>
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-xl text-green-600 mr-2 flex-shrink-0 mt-0.5" />
              <span>Atendimento personalizado e ágil</span>
            </li>
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-xl text-green-600 mr-2 flex-shrink-0 mt-0.5" />
              <span>Produtos de qualidade com preços competitivos</span>
            </li>
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-xl text-green-600 mr-2 flex-shrink-0 mt-0.5" />
              <span>Entrega rápida em todo território nacional</span>
            </li>
          </ul>

          <template #footer>
            <UiButton fullWidth to="/contato">
              Visite Nossa Loja Online
            </UiButton>
          </template>
        </UiCard>

        <!-- Logistics -->
        <UiCard variant="elevated" padding="lg">
          <template #image>
            <div class="h-64 bg-gradient-to-br from-green-500 to-green-700 flex items-center justify-center">
              <font-awesome-icon icon="fa-solid fa-truck-fast" class="text-white text-5xl md:text-6xl" />
            </div>
          </template>
          
          <h2 class="text-2xl md:text-3xl font-bold mb-4">Logística e Distribuição</h2>
          <p class="text-gray-600 mb-6 text-lg">
            Soluções completas em logística e distribuição com agilidade, eficiência operacional 
            e reconhecimento no mercado pela qualidade dos serviços prestados.
          </p>
          
          <h4 class="font-bold text-lg mb-3">Nossos Diferenciais:</h4>
          <ul class="space-y-3 mb-6">
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-xl text-green-600 mr-2 flex-shrink-0 mt-0.5" />
              <span>Excelência operacional em toda cadeia logística</span>
            </li>
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-xl text-green-600 mr-2 flex-shrink-0 mt-0.5" />
              <span>Agilidade na entrega como diferencial competitivo</span>
            </li>
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-xl text-green-600 mr-2 flex-shrink-0 mt-0.5" />
              <span>Rastreamento em tempo real das entregas</span>
            </li>
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-xl text-green-600 mr-2 flex-shrink-0 mt-0.5" />
              <span>Armazenamento e gestão de estoque eficiente</span>
            </li>
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-xl text-green-600 mr-2 flex-shrink-0 mt-0.5" />
              <span>Cobertura nacional com parceiros estratégicos</span>
            </li>
          </ul>

          <template #footer>
            <UiButton fullWidth to="/contato">
              Solicite um Orçamento
            </UiButton>
          </template>
        </UiCard>
      </div>
    </UiSection>

    <!-- Process Section -->
    <UiSection
      variant="gray"
      subtitle="Como Trabalhamos"
      title="Nosso Processo de Atendimento"
    >
      <div class="grid md:grid-cols-4 gap-8">
        <div v-for="(step, index) in process" :key="step.title" class="text-center">
          <div class="w-16 h-16 bg-blue-600 text-white rounded-full flex items-center justify-center text-xl font-bold mx-auto mb-4">
            {{ index + 1 }}
          </div>
          <h3 class="text-xl font-bold mb-2">{{ step.title }}</h3>
          <p class="text-gray-600">{{ step.description }}</p>
        </div>
      </div>
    </UiSection>

    <!-- Benefits Section -->
    <UiSection
      subtitle="Vantagens"
      title="Por Que Escolher o Grupo Coutinho?"
    >
      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
        <UiCard v-for="benefit in benefits" :key="benefit.title" hover padding="lg" variant="bordered">
          <div class="flex items-start space-x-4">
            <div :class="`w-12 h-12 ${benefit.color} rounded-full flex items-center justify-center flex-shrink-0`">
              <font-awesome-icon :icon="benefit.icon" class="text-white text-xl" />
            </div>
            <div>
              <h3 class="font-bold text-lg mb-2">{{ benefit.title }}</h3>
              <p class="text-gray-600 text-sm">{{ benefit.description }}</p>
            </div>
          </div>
        </UiCard>
      </div>
    </UiSection>

    <!-- CTA Section -->
    <UiSection
      variant="dark"
      title="Pronto para Começar?"
      description="Entre em contato conosco e descubra como podemos ajudar seu negócio a crescer"
      padding="lg"
    >
      <div class="flex flex-col sm:flex-row gap-4 justify-center">
        <UiButton size="lg" to="/contato">
          Solicite um Orçamento
        </UiButton>
        <UiButton size="lg" variant="secondary" to="/sobre">
          Conheça Nossa História
        </UiButton>
      </div>
    </UiSection>
  </div>
</template>

<script setup lang="ts">
const process = [
  {
    title: 'Contato',
    description: 'Entre em contato e nos conte suas necessidades',
  },
  {
    title: 'Análise',
    description: 'Analisamos sua demanda e criamos uma solução personalizada',
  },
  {
    title: 'Execução',
    description: 'Colocamos o plano em ação com nossa equipe especializada',
  },
  {
    title: 'Acompanhamento',
    description: 'Monitoramos resultados e garantimos sua satisfação',
  },
]

const benefits = [
  {
    title: 'Agilidade',
    description: 'Processos otimizados para entregas rápidas e eficientes',
    icon: 'fa-solid fa-bolt',
    color: 'bg-yellow-500',
  },
  {
    title: 'Segurança',
    description: 'Transações e operações 100% seguras e confiáveis',
    icon: 'fa-solid fa-shield-halved',
    color: 'bg-green-600',
  },
  {
    title: 'Qualidade',
    description: 'Comprometimento com excelência em cada detalhe',
    icon: 'fa-solid fa-star',
    color: 'bg-purple-600',
  },
  {
    title: 'Pontualidade',
    description: 'Cumprimento rigoroso de prazos estabelecidos',
    icon: 'fa-solid fa-clock',
    color: 'bg-blue-600',
  },
  {
    title: 'Escalabilidade',
    description: 'Soluções que crescem junto com seu negócio',
    icon: 'fa-solid fa-chart-column',
    color: 'bg-indigo-600',
  },
  {
    title: 'Suporte',
    description: 'Equipe dedicada pronta para atender suas necessidades',
    icon: 'fa-solid fa-users',
    color: 'bg-red-600',
  },
]

useHead({
  title: 'Serviços - Grupo Coutinho',
  meta: [
    { name: 'description', content: 'Conheça os serviços do Grupo Coutinho: e-commerce de vestuário e soluções completas em logística e distribuição.' }
  ],
})
</script>
