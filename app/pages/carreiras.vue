<template>
  <div>
    <!-- Hero Section -->
    <UiHero
      subtitle="Carreiras"
      title="Faça Parte do Nosso Time"
      description="Venha construir sua carreira em uma empresa que valoriza pessoas, desenvolvimento e crescimento profissional"
    >
      <template #actions>
        <UiButton size="lg" to="#vagas">
          Ver Vagas Abertas
        </UiButton>
        <UiButton size="lg" variant="secondary" to="/contato">
          Envie Seu Currículo
        </UiButton>
      </template>
    </UiHero>

    <!-- Culture Section -->
    <UiSection
      subtitle="Nossa Cultura"
      title="Por Que Trabalhar no Grupo Coutinho?"
    >
      <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6">
        <UiCard v-for="benefit in benefits" :key="benefit.title" hover padding="lg" variant="bordered">
          <div class="w-16 h-16 bg-blue-100 rounded-full flex items-center justify-center mb-4">
            <font-awesome-icon :icon="benefit.icon" class="text-blue-600 text-2xl" />
          </div>
          <h3 class="text-xl font-bold mb-3">{{ benefit.title }}</h3>
          <p class="text-gray-600">{{ benefit.description }}</p>
        </UiCard>
      </div>
    </UiSection>

    <!-- Career Path Section -->
    <UiSection
      variant="gray"
      subtitle="Plano de Carreira"
      title="Crescimento e Desenvolvimento"
      description="No Grupo Coutinho, acreditamos no desenvolvimento contínuo e oferecemos um plano de carreira estruturado"
    >
      <div class="max-w-4xl mx-auto">
        <UiCard variant="elevated" padding="lg">
          <div class="space-y-8">
            <div v-for="(level, index) in careerPath" :key="level.title" class="flex items-start">
              <div class="flex flex-col items-center mr-6">
                <div class="w-12 h-12 bg-blue-600 text-white rounded-full flex items-center justify-center font-bold">
                  {{ index + 1 }}
                </div>
                <div v-if="index < careerPath.length - 1" class="w-1 h-full bg-blue-200 mt-2 min-h-[60px]"></div>
              </div>
              <div class="flex-1 pb-8">
                <h3 class="text-xl font-bold mb-2">{{ level.title }}</h3>
                <p class="text-gray-600 mb-3">{{ level.description }}</p>
                <div class="flex flex-wrap gap-2">
                  <span v-for="skill in level.skills" :key="skill" class="bg-blue-100 text-blue-700 px-3 py-1 rounded-full text-sm">
                    {{ skill }}
                  </span>
                </div>
              </div>
            </div>
          </div>
        </UiCard>
      </div>
    </UiSection>

    <!-- Benefits Section -->
    <UiSection
      subtitle="Benefícios"
      title="O Que Oferecemos"
    >
      <div class="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
        <UiCard v-for="perk in perks" :key="perk.title" padding="md" variant="bordered" hover>
          <div class="text-center">
            <font-awesome-icon :icon="perk.icon" class="text-blue-600 text-3xl mx-auto mb-3" />
            <h3 class="font-bold mb-2">{{ perk.title }}</h3>
            <p class="text-sm text-gray-600">{{ perk.description }}</p>
          </div>
        </UiCard>
      </div>
    </UiSection>

    <!-- Open Positions -->
    <UiSection
      id="vagas"
      variant="gray"
      subtitle="Vagas Abertas"
      title="Oportunidades Disponíveis"
    >
      <div class="space-y-6 max-w-4xl mx-auto">
        <UiCard v-for="job in jobs" :key="job.title" padding="lg" variant="elevated" hover>
          <div class="flex flex-col md:flex-row md:items-start md:justify-between gap-4">
            <div class="flex-1">
              <div class="flex items-start justify-between mb-3">
                <div>
                  <h3 class="text-xl font-bold mb-2">{{ job.title }}</h3>
                  <div class="flex flex-wrap gap-3 text-sm text-gray-600">
                    <span class="flex items-center">
                      <font-awesome-icon icon="fa-solid fa-location-dot" class="mr-1" />
                      {{ job.location }}
                    </span>
                    <span class="flex items-center">
                      <font-awesome-icon icon="fa-solid fa-clock" class="mr-1" />
                      {{ job.type }}
                    </span>
                    <span class="flex items-center">
                      <font-awesome-icon icon="fa-solid fa-dollar-sign" class="mr-1" />
                      {{ job.salary }}
                    </span>
                  </div>
                </div>
              </div>
              <p class="text-gray-600 mb-4">{{ job.description }}</p>
              <div class="flex flex-wrap gap-2 mb-4">
                <span v-for="req in job.requirements" :key="req" class="bg-gray-100 text-gray-700 px-3 py-1 rounded-full text-sm">
                  {{ req }}
                </span>
              </div>
            </div>
            <UiButton variant="primary" to="/contato">
              Candidatar-se
            </UiButton>
          </div>
        </UiCard>

        <UiCard padding="lg" variant="bordered">
          <div class="text-center">
            <font-awesome-icon icon="fa-solid fa-envelope" class="text-blue-600 text-4xl mx-auto mb-4" />
            <h3 class="text-xl font-bold mb-3">Não encontrou a vaga ideal?</h3>
            <p class="text-gray-600 mb-6">
              Envie seu currículo para nosso banco de talentos e entraremos em contato quando surgir uma oportunidade compatível com seu perfil.
            </p>
            <UiButton to="/contato">
              Enviar Currículo
            </UiButton>
          </div>
        </UiCard>
      </div>
    </UiSection>

    <!-- Testimonials -->
    <UiSection
      subtitle="Depoimentos"
      title="O Que Dizem Nossos Colaboradores"
    >
      <div class="grid md:grid-cols-3 gap-8">
        <UiCard v-for="testimonial in testimonials" :key="testimonial.name" padding="lg" variant="elevated">
          <div class="flex items-center mb-4">
            <div class="w-12 h-12 bg-blue-600 rounded-full flex items-center justify-center text-white font-bold mr-3">
              {{ testimonial.initials }}
            </div>
            <div>
              <div class="font-bold">{{ testimonial.name }}</div>
              <div class="text-sm text-gray-600">{{ testimonial.role }}</div>
            </div>
          </div>
          <p class="text-gray-600 italic">"{{ testimonial.quote }}"</p>
        </UiCard>
      </div>
    </UiSection>

    <!-- CTA Section -->
    <UiSection
      variant="dark"
      title="Pronto para Crescer Conosco?"
      description="Envie seu currículo e faça parte de uma equipe que valoriza seu desenvolvimento"
      padding="lg"
    >
      <div class="flex flex-col sm:flex-row gap-4 justify-center">
        <UiButton size="lg" to="/contato">
          Enviar Currículo
        </UiButton>
        <UiButton size="lg" variant="secondary" to="#vagas">
          Ver Vagas
        </UiButton>
      </div>
    </UiSection>
  </div>
</template>

<script setup lang="ts">
const benefits = [
  {
    title: 'Desenvolvimento Contínuo',
    description: 'Treinamentos regulares e programas de capacitação para crescimento profissional',
    icon: 'fa-solid fa-graduation-cap',
  },
  {
    title: 'Plano de Carreira',
    description: 'Progressão estruturada com metas claras e oportunidades de crescimento',
    icon: 'fa-solid fa-chart-column',
  },
  {
    title: 'Ambiente Respeitoso',
    description: 'Cultura de respeito mútuo, inclusão e valorização das diferenças',
    icon: 'fa-solid fa-heart',
  },
  {
    title: 'Equilíbrio Vida-Trabalho',
    description: 'Promovemos o equilíbrio saudável entre vida pessoal e profissional',
    icon: 'fa-solid fa-shield-halved',
  },
  {
    title: 'Trabalho em Equipe',
    description: 'Ambiente colaborativo com equipes engajadas e motivadas',
    icon: 'fa-solid fa-users',
  },
  {
    title: 'Reconhecimento',
    description: 'Programa de reconhecimento e valorização de talentos',
    icon: 'fa-solid fa-star',
  },
]

const perks = [
  {
    title: 'Salário Competitivo',
    description: 'Remuneração compatível com o mercado',
    icon: 'fa-solid fa-dollar-sign',
  },
  {
    title: 'Vale Alimentação',
    description: 'Benefício mensal para alimentação',
    icon: 'fa-solid fa-gift',
  },
  {
    title: 'Plano de Saúde',
    description: 'Assistência médica e odontológica',
    icon: 'fa-solid fa-shield-halved',
  },
  {
    title: 'Férias',
    description: '30 dias de férias remuneradas',
    icon: 'fa-solid fa-calendar-days',
  },
  {
    title: 'Home Office',
    description: 'Flexibilidade de trabalho remoto',
    icon: 'fa-solid fa-house',
  },
  {
    title: 'Bonificações',
    description: 'Programa de metas e bonificações',
    icon: 'fa-solid fa-trophy',
  },
]

const careerPath = [
  {
    title: 'Assistente',
    description: 'Início da carreira com treinamento completo e acompanhamento próximo',
    skills: ['Aprendizado', 'Execução', 'Suporte'],
  },
  {
    title: 'Analista',
    description: 'Desenvolvimento de autonomia e responsabilidades específicas',
    skills: ['Análise', 'Gestão', 'Melhoria'],
  },
  {
    title: 'Coordenador',
    description: 'Liderança de pequenas equipes e projetos específicos',
    skills: ['Liderança', 'Estratégia', 'Coordenação'],
  },
  {
    title: 'Gerente',
    description: 'Gestão de áreas e equipes com foco em resultados estratégicos',
    skills: ['Gestão', 'Estratégia', 'Desenvolvimento'],
  },
]

const jobs = [
  {
    title: 'Analista de Logística',
    location: 'Salto/SP',
    type: 'CLT - Integral',
    salary: 'A combinar',
    description: 'Responsável por otimizar processos logísticos, gestão de estoque e coordenação de entregas.',
    requirements: ['Excel avançado', 'Experiência em logística', 'Superior completo'],
  },
  {
    title: 'Desenvolvedor Full Stack',
    location: 'Salto/SP ou Remoto',
    type: 'CLT - Integral',
    salary: 'R$ 6.000 - R$ 10.000',
    description: 'Desenvolvimento e manutenção de plataformas e-commerce e sistemas internos.',
    requirements: ['Vue.js/Nuxt', 'Node.js', 'Postgres', '3+ anos exp.'],
  },
  {
    title: 'Assistente Comercial',
    location: 'Salto/SP',
    type: 'CLT - Integral',
    salary: 'R$ 2.500 - R$ 3.500',
    description: 'Suporte ao time comercial, atendimento a clientes e gestão de pedidos.',
    requirements: ['Comunicação', 'Organização', 'Excel básico'],
  },
]

const testimonials = [
  {
    name: 'Maria Silva',
    role: 'Coordenadora de Logística',
    initials: 'MS',
    quote: 'O Grupo Coutinho me proporcionou crescimento profissional que eu nunca imaginei. Em 2 anos, saí de assistente para coordenadora.',
  },
  {
    name: 'João Santos',
    role: 'Analista de TI',
    initials: 'JS',
    quote: 'Ambiente colaborativo, gestão presente e oportunidades reais de desenvolvimento. Melhor decisão da minha carreira.',
  },
  {
    name: 'Ana Costa',
    role: 'Gerente Comercial',
    initials: 'AC',
    quote: 'A empresa realmente valoriza as pessoas. Aqui encontrei equilíbrio entre vida pessoal e profissional.',
  },
]

useHead({
  title: 'Carreiras - Grupo Coutinho',
  meta: [
    { name: 'description', content: 'Faça parte do time Grupo Coutinho. Confira nossas vagas abertas e descubra como crescer sua carreira conosco.' }
  ],
})
</script>
