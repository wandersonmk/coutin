<template>
  <div>
    <!-- Hero Section -->
    <UiHero
      subtitle="Nossa História"
      title="Grupo Coutinho"
      description="Uma jornada de crescimento, inovação e compromisso com a excelência desde 2020"
    >
      <template #actions>
        <UiButton size="lg" to="/contato">
          Fale Conosco
        </UiButton>
      </template>
    </UiHero>

    <!-- Story Section -->
    <UiSection
      subtitle="Nossa Trajetória"
      title="Uma História de Evolução"
    >
      <div class="grid lg:grid-cols-2 gap-8 items-center">
        <div>
          <div class="prose prose-lg max-w-none">
            <p class="text-xl text-gray-700 leading-relaxed mb-6">
              Fundado em <strong>2020</strong> em <strong>Campo Grande/MS</strong>, o Grupo Coutinho nasceu 
              com o propósito de revolucionar o mercado de comércio varejista e logística no Brasil.
            </p>
            <p class="text-lg text-gray-600 leading-relaxed mb-6">
              Com visão empreendedora e comprometimento com a excelência, expandimos nossas operações 
              e hoje temos nossa sede em <strong>Salto/SP</strong>, atendendo clientes em todo o território nacional.
            </p>
            <p class="text-lg text-gray-600 leading-relaxed">
              Nossa jornada é marcada pela busca constante de inovação, valorização de pessoas e 
              compromisso inabalável com a qualidade em cada entrega.
            </p>
          </div>
        </div>
        <div>
          <UiCard variant="elevated" padding="lg">
            <h3 class="text-xl font-bold mb-4">Nossos Pilares</h3>
            <div class="space-y-6">
              <div class="flex items-start space-x-4">
                <div class="w-12 h-12 bg-blue-100 rounded-full flex items-center justify-center flex-shrink-0">
                  <font-awesome-icon icon="fa-solid fa-circle-check" class="text-blue-600 text-2xl" />
                </div>
                <div>
                  <h4 class="font-bold text-lg mb-1">Fundação</h4>
                  <p class="text-gray-600">2020, Campo Grande/MS</p>
                </div>
              </div>
              <div class="flex items-start space-x-4">
                <div class="w-12 h-12 bg-blue-100 rounded-full flex items-center justify-center flex-shrink-0">
                  <font-awesome-icon icon="fa-solid fa-circle-check" class="text-blue-600 text-2xl" />
                </div>
                <div>
                  <h4 class="font-bold text-lg mb-1">Sede Atual</h4>
                  <p class="text-gray-600">Salto/SP</p>
                </div>
              </div>
              <div class="flex items-start space-x-4">
                <div class="w-12 h-12 bg-blue-100 rounded-full flex items-center justify-center flex-shrink-0">
                  <font-awesome-icon icon="fa-solid fa-circle-check" class="text-blue-600 text-2xl" />
                </div>
                <div>
                  <h4 class="font-bold text-lg mb-1">Segmento</h4>
                  <p class="text-gray-600">Comércio Varejista e Logística</p>
                </div>
              </div>
            </div>
          </UiCard>
        </div>
      </div>
    </UiSection>

    <!-- Mission Vision Values -->
    <UiSection
      variant="gray"
      subtitle="Nossos Princípios"
      title="Missão, Visão e Valores"
    >
      <div class="grid lg:grid-cols-3 gap-8">
        <UiCard variant="elevated" padding="lg">
          <div class="w-16 h-16 bg-blue-600 rounded-full flex items-center justify-center mb-6">
            <font-awesome-icon icon="fa-solid fa-bullseye" class="text-white text-2xl" />
          </div>
          <h3 class="text-lg md:text-xl font-bold mb-4">Missão</h3>
          <p class="text-gray-600 leading-relaxed">
            Promover o compromisso contínuo com o desenvolvimento, capacitando equipes para 
            resultados de máxima qualidade e conquistando a confiança plena de colaboradores e clientes.
          </p>
        </UiCard>

        <UiCard variant="elevated" padding="lg">
          <div class="w-16 h-16 bg-blue-600 rounded-full flex items-center justify-center mb-6">
            <font-awesome-icon icon="fa-solid fa-eye" class="text-white text-2xl" />
          </div>
          <h3 class="text-lg md:text-xl font-bold mb-4">Visão</h3>
          <p class="text-gray-600 leading-relaxed">
            Ser referência nacional em evolução, proporcionando serviços que ampliam o bem-estar 
            e encantando clientes para que se tornem admiradores fiéis. Reconhecimento em atendimento e logística.
          </p>
        </UiCard>

        <UiCard variant="elevated" padding="lg">
          <div class="w-16 h-16 bg-blue-600 rounded-full flex items-center justify-center mb-6">
            <font-awesome-icon icon="fa-solid fa-heart" class="text-white text-2xl" />
          </div>
          <h3 class="text-lg md:text-xl font-bold mb-4">Valores</h3>
          <ul class="text-gray-600 space-y-2">
            <li class="flex items-start">
              <span class="text-blue-600 mr-2">•</span>
              <span>Agilidade e Excelência</span>
            </li>
            <li class="flex items-start">
              <span class="text-blue-600 mr-2">•</span>
              <span>Integridade e Eficiência na Simplicidade</span>
            </li>
            <li class="flex items-start">
              <span class="text-blue-600 mr-2">•</span>
              <span>Inovação Constante</span>
            </li>
            <li class="flex items-start">
              <span class="text-blue-600 mr-2">•</span>
              <span>Equilíbrio entre Trabalho e Vida</span>
            </li>
            <li class="flex items-start">
              <span class="text-blue-600 mr-2">•</span>
              <span>Foco e Determinação</span>
            </li>
          </ul>
        </UiCard>
      </div>
    </UiSection>

    <!-- Differentials -->
    <UiSection
      subtitle="Nossos Diferenciais"
      title="O Que Nos Torna Únicos"
    >
      <div class="grid md:grid-cols-3 gap-8">
        <UiCard hover variant="bordered" padding="lg">
          <div class="w-16 h-16 bg-blue-100 rounded-full flex items-center justify-center mb-4">
            <font-awesome-icon icon="fa-solid fa-truck-fast" class="text-blue-600 text-2xl" />
          </div>
          <h3 class="text-xl font-bold mb-3">Excelência Logística</h3>
          <p class="text-gray-600">
            Operação logística de ponta com agilidade na entrega como diferencial competitivo no mercado.
          </p>
        </UiCard>

        <UiCard hover variant="bordered" padding="lg">
          <div class="w-16 h-16 bg-green-100 rounded-full flex items-center justify-center mb-4">
            <font-awesome-icon icon="fa-solid fa-leaf" class="text-green-600 text-2xl" />
          </div>
          <h3 class="text-xl font-bold mb-3">Sustentabilidade</h3>
          <p class="text-gray-600">
            Compromisso com uso consciente de recursos e promoção de práticas sustentáveis em todas as operações.
          </p>
        </UiCard>

        <UiCard hover variant="bordered" padding="lg">
          <div class="w-16 h-16 bg-purple-100 rounded-full flex items-center justify-center mb-4">
            <font-awesome-icon icon="fa-solid fa-users" class="text-purple-600 text-2xl" />
          </div>
          <h3 class="text-xl font-bold mb-3">Desenvolvimento Humano</h3>
          <p class="text-gray-600">
            Valorização da carreira, treinamentos constantes e cultura de respeito mútuo dentro da empresa.
          </p>
        </UiCard>
      </div>
    </UiSection>

    <!-- CTA -->
    <UiSection
      variant="gray"
      title="Quer Fazer Parte?"
      description="Estamos sempre em busca de pessoas que compartilhem nossos valores"
    >
      <div class="flex flex-col sm:flex-row gap-4 justify-center">
        <UiButton size="lg" to="/carreiras">
          Ver Vagas Abertas
        </UiButton>
        <UiButton size="lg" variant="outline" to="/contato">
          Entre em Contato
        </UiButton>
      </div>
    </UiSection>
  </div>
</template>

<script setup lang="ts">
useHead({
  title: 'Sobre Nós - Grupo Coutinho',
  meta: [
    { name: 'description', content: 'Conheça a história do Grupo Coutinho, nossa missão, visão e valores. Uma jornada de crescimento e inovação desde 2020.' }
  ],
})
</script>
