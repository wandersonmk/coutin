<template>
  <div>
    <!-- Hero Section -->
    <UiHero
      subtitle="Sustentabilidade"
      title="Compromisso com o Futuro"
      description="Práticas sustentáveis e responsabilidade social em cada ação do Grupo Coutinho"
    >
      <template #actions>
        <UiButton size="lg" to="/contato">
          Saiba Mais
        </UiButton>
      </template>
    </UiHero>

    <!-- Commitment Section -->
    <UiSection
      subtitle="Nosso Compromisso"
      title="Sustentabilidade em Ação"
      description="Acreditamos que o sucesso empresarial deve andar lado a lado com a responsabilidade ambiental e social"
    >
      <div class="grid lg:grid-cols-3 gap-8">
        <UiCard variant="elevated" padding="lg" hover>
          <div class="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mb-4">
            <font-awesome-icon icon="fa-solid fa-leaf" class="text-green-600 text-2xl" />
          </div>
          <h3 class="text-xl font-bold mb-3">Meio Ambiente</h3>
          <p class="text-gray-600">
            Uso consciente de recursos naturais e minimização do impacto ambiental em todas as nossas operações.
          </p>
        </UiCard>

        <UiCard variant="elevated" padding="lg" hover>
          <div class="w-16 h-16 bg-blue-100 rounded-full flex items-center justify-center mb-4">
            <font-awesome-icon icon="fa-solid fa-users" class="text-blue-600 text-2xl" />
          </div>
          <h3 class="text-xl font-bold mb-3">Responsabilidade Social</h3>
          <p class="text-gray-600">
            Valorização das pessoas, bem-estar dos colaboradores e impacto positivo nas comunidades.
          </p>
        </UiCard>

        <UiCard variant="elevated" padding="lg" hover>
          <div class="w-16 h-16 bg-purple-100 rounded-full flex items-center justify-center mb-4">
            <font-awesome-icon icon="fa-solid fa-chart-column" class="text-purple-600 text-2xl" />
          </div>
          <h3 class="text-xl font-bold mb-3">Crescimento Sustentável</h3>
          <p class="text-gray-600">
            Desenvolvimento econômico equilibrado com práticas éticas e sustentáveis a longo prazo.
          </p>
        </UiCard>
      </div>
    </UiSection>

    <!-- Initiatives Section -->
    <UiSection
      variant="gray"
      subtitle="Nossas Iniciativas"
      title="Práticas Sustentáveis"
    >
      <div class="grid md:grid-cols-2 gap-8">
        <UiCard padding="lg" variant="bordered">
          <h3 class="text-lg md:text-xl font-bold mb-4 flex items-center">
            <font-awesome-icon icon="fa-solid fa-flask" class="text-blue-500 text-2xl mr-3" />
            Gestão de Recursos
          </h3>
          <ul class="space-y-4">
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-green-600 text-xl mr-3 flex-shrink-0 mt-0.5" />
              <div>
                <strong>Uso Consciente de Água:</strong> Implementação de sistemas de reuso e controle de consumo
              </div>
            </li>
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-green-600 text-xl mr-3 flex-shrink-0 mt-0.5" />
              <div>
                <strong>Eficiência Energética:</strong> Monitoramento e otimização do consumo de energia elétrica
              </div>
            </li>
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-green-600 text-xl mr-3 flex-shrink-0 mt-0.5" />
              <div>
                <strong>Redução de Papel:</strong> Digitalização de processos e uso consciente de material de escritório
              </div>
            </li>
          </ul>
        </UiCard>

        <UiCard padding="lg" variant="bordered">
          <h3 class="text-lg md:text-xl font-bold mb-4 flex items-center">
            <font-awesome-icon icon="fa-solid fa-arrows-rotate" class="text-green-500 text-2xl mr-3" />
            Gestão de Resíduos
          </h3>
          <ul class="space-y-4">
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-green-600 text-xl mr-3 flex-shrink-0 mt-0.5" />
              <div>
                <strong>Coleta Seletiva:</strong> Separação adequada de resíduos recicláveis e orgânicos
              </div>
            </li>
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-green-600 text-xl mr-3 flex-shrink-0 mt-0.5" />
              <div>
                <strong>Reciclagem:</strong> Parcerias com empresas especializadas em reciclagem de materiais
              </div>
            </li>
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-green-600 text-xl mr-3 flex-shrink-0 mt-0.5" />
              <div>
                <strong>Embalagens Sustentáveis:</strong> Uso de materiais recicláveis e biodegradáveis
              </div>
            </li>
          </ul>
        </UiCard>

        <UiCard padding="lg" variant="bordered">
          <h3 class="text-lg md:text-xl font-bold mb-4 flex items-center">
            <font-awesome-icon icon="fa-solid fa-heart" class="text-red-500 text-2xl mr-3" />
            Bem-Estar Social
          </h3>
          <ul class="space-y-4">
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-green-600 text-xl mr-3 flex-shrink-0 mt-0.5" />
              <div>
                <strong>Qualidade de Vida:</strong> Programas de saúde e bem-estar para colaboradores
              </div>
            </li>
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-green-600 text-xl mr-3 flex-shrink-0 mt-0.5" />
              <div>
                <strong>Desenvolvimento:</strong> Treinamentos constantes e oportunidades de crescimento
              </div>
            </li>
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-green-600 text-xl mr-3 flex-shrink-0 mt-0.5" />
              <div>
                <strong>Equilíbrio:</strong> Promoção do equilíbrio entre vida pessoal e profissional
              </div>
            </li>
          </ul>
        </UiCard>

        <UiCard padding="lg" variant="bordered">
          <h3 class="text-lg md:text-xl font-bold mb-4 flex items-center">
            <font-awesome-icon icon="fa-solid fa-lightbulb" class="text-yellow-500 text-2xl mr-3" />
            Inovação Verde
          </h3>
          <ul class="space-y-4">
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-green-600 text-xl mr-3 flex-shrink-0 mt-0.5" />
              <div>
                <strong>Tecnologia Limpa:</strong> Investimento em soluções tecnológicas sustentáveis
              </div>
            </li>
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-green-600 text-xl mr-3 flex-shrink-0 mt-0.5" />
              <div>
                <strong>Logística Verde:</strong> Otimização de rotas para redução de emissões
              </div>
            </li>
            <li class="flex items-start">
              <font-awesome-icon icon="fa-solid fa-circle-check" class="text-green-600 text-xl mr-3 flex-shrink-0 mt-0.5" />
              <div>
                <strong>Processos Eficientes:</strong> Melhoria contínua visando menor impacto ambiental
              </div>
            </li>
          </ul>
        </UiCard>
      </div>
    </UiSection>

    <!-- Goals Section -->
    <UiSection
      subtitle="Objetivos"
      title="Metas de Sustentabilidade"
    >
      <div class="max-w-4xl mx-auto">
        <UiCard variant="elevated" padding="lg">
          <div class="space-y-6">
            <div v-for="goal in goals" :key="goal.title" class="border-b border-gray-200 pb-6 last:border-0 last:pb-0">
              <div class="flex items-start justify-between mb-3">
                <h3 class="text-xl font-bold">{{ goal.title }}</h3>
                <span class="bg-blue-100 text-blue-700 px-3 py-1 rounded-full text-sm font-semibold">{{ goal.year }}</span>
              </div>
              <p class="text-gray-600 mb-3">{{ goal.description }}</p>
              <div class="w-full bg-gray-200 rounded-full h-3">
                <div :class="`bg-green-600 h-3 rounded-full transition-all duration-500`" :style="`width: ${goal.progress}%`"></div>
              </div>
              <p class="text-sm text-gray-500 mt-2">{{ goal.progress }}% concluído</p>
            </div>
          </div>
        </UiCard>
      </div>
    </UiSection>

    <!-- CTA Section -->
    <UiSection
      variant="dark"
      title="Junte-se à Nossa Missão"
      description="Faz parte dos nossos valores construir um futuro mais sustentável. Venha fazer parte dessa transformação."
      padding="lg"
    >
      <div class="flex flex-col sm:flex-row gap-4 justify-center">
        <UiButton size="lg" to="/carreiras">
          Trabalhe Conosco
        </UiButton>
        <UiButton size="lg" variant="secondary" to="/contato">
          Fale Conosco
        </UiButton>
      </div>
    </UiSection>
  </div>
</template>

<script setup lang="ts">
const goals = [
  {
    title: 'Redução de Consumo de Água',
    description: 'Meta de reduzir em 30% o consumo de água nas operações',
    year: '2026',
    progress: 65,
  },
  {
    title: 'Eficiência Energética',
    description: 'Implementar sistemas de energia renovável em todas as unidades',
    year: '2027',
    progress: 40,
  },
  {
    title: 'Zero Papel',
    description: 'Digitalização completa de processos administrativos',
    year: '2026',
    progress: 80,
  },
  {
    title: 'Logística Sustentável',
    description: 'Redução de 50% nas emissões de carbono na logística',
    year: '2028',
    progress: 25,
  },
]

useHead({
  title: 'Sustentabilidade - Grupo Coutinho',
  meta: [
    { name: 'description', content: 'Conheça as iniciativas de sustentabilidade e responsabilidade social do Grupo Coutinho. Compromisso com o futuro e práticas sustentáveis.' }
  ],
})
</script>
