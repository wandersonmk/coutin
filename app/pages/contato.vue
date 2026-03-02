<template>
  <div>
    <!-- Hero Section -->
    <UiHero
      subtitle="Contato"
      title="Vamos Conversar?"
      description="Entre em contato conosco. Estamos prontos para atender você!"
    />

    <!-- Contact Section -->
    <UiSection>
      <div class="grid lg:grid-cols-2 gap-8">
        <!-- Contact Form -->
        <div>
          <h2 class="text-2xl md:text-3xl font-bold mb-6">Envie uma Mensagem</h2>
          <form @submit.prevent="handleSubmit" class="space-y-6">
            <div>
              <label for="name" class="block text-sm font-medium text-gray-700 mb-2">
                Nome Completo *
              </label>
              <input
                id="name"
                v-model="form.name"
                type="text"
                required
                class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all"
                placeholder="Seu nome"
              />
            </div>

            <div class="grid md:grid-cols-2 gap-4">
              <div>
                <label for="email" class="block text-sm font-medium text-gray-700 mb-2">
                  E-mail *
                </label>
                <input
                  id="email"
                  v-model="form.email"
                  type="email"
                  required
                  class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all"
                  placeholder="seu@email.com"
                />
              </div>

              <div>
                <label for="phone" class="block text-sm font-medium text-gray-700 mb-2">
                  Telefone *
                </label>
                <input
                  id="phone"
                  v-model="form.phone"
                  type="tel"
                  required
                  class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all"
                  placeholder="(11) 98765-4321"
                />
              </div>
            </div>

            <div>
              <label for="subject" class="block text-sm font-medium text-gray-700 mb-2">
                Assunto *
              </label>
              <select
                id="subject"
                v-model="form.subject"
                required
                class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all"
              >
                <option value="">Selecione um assunto</option>
                <option value="comercial">Informações Comerciais</option>
                <option value="rh">Recursos Humanos / Carreiras</option>
                <option value="logistica">Serviços de Logística</option>
                <option value="ecommerce">E-commerce / Vendas</option>
                <option value="parceria">Parcerias</option>
                <option value="outro">Outro</option>
              </select>
            </div>

            <div>
              <label for="message" class="block text-sm font-medium text-gray-700 mb-2">
                Mensagem *
              </label>
              <textarea
                id="message"
                v-model="form.message"
                rows="6"
                required
                class="w-full px-4 py-3 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent transition-all resize-none"
                placeholder="Digite sua mensagem..."
              ></textarea>
            </div>

            <div class="flex items-start">
              <input
                id="privacy"
                v-model="form.privacy"
                type="checkbox"
                required
                class="mt-1 mr-3 w-4 h-4 text-blue-600 border-gray-300 rounded focus:ring-blue-500"
              />
              <label for="privacy" class="text-sm text-gray-600">
                Ao enviar este formulário, concordo com a Política de Privacidade e autorizo o Grupo Coutinho a utilizar meus dados para contato. *
              </label>
            </div>

            <UiButton
              type="submit"
              size="lg"
              fullWidth
              :disabled="isSubmitting"
            >
              {{ isSubmitting ? 'Enviando...' : 'Enviar Mensagem' }}
            </UiButton>

            <div v-if="submitStatus" :class="submitStatusClass" class="p-4 rounded-lg">
              {{ submitMessage }}
            </div>
          </form>
        </div>

        <!-- Contact Info -->
        <div>
          <h2 class="text-2xl md:text-3xl font-bold mb-6">Informações de Contato</h2>
          
          <div class="space-y-6 mb-8">
            <UiCard padding="lg" variant="bordered">
              <div class="flex items-start">
                <div class="w-12 h-12 bg-blue-100 rounded-full flex items-center justify-center flex-shrink-0 mr-4">
                  <font-awesome-icon icon="fa-solid fa-location-dot" class="text-blue-600 text-xl" />
                </div>
                <div>
                  <h3 class="font-bold text-lg mb-1">Endereço</h3>
                  <p class="text-gray-600">
                    Rua Soldado Expedicionário Alves de Araújo, Nº 118<br>
                    Bairro Residencial Parque Imperial<br>
                    Salto/SP, CEP 13323-776
                  </p>
                </div>
              </div>
            </UiCard>

            <UiCard padding="lg" variant="bordered">
              <div class="flex items-start">
                <div class="w-12 h-12 bg-green-100 rounded-full flex items-center justify-center flex-shrink-0 mr-4">
                  <font-awesome-icon icon="fa-solid fa-phone" class="text-green-600 text-xl" />
                </div>
                <div>
                  <h3 class="font-bold text-lg mb-1">WhatsApp</h3>
                  <a href="https://wa.me/5511978877488" class="text-gray-600 hover:text-blue-600 transition-colors">
                    (11) 97887-7488
                  </a>
                </div>
              </div>
            </UiCard>

            <UiCard padding="lg" variant="bordered">
              <div class="flex items-start">
                <div class="w-12 h-12 bg-purple-100 rounded-full flex items-center justify-center flex-shrink-0 mr-4">
                  <font-awesome-icon icon="fa-solid fa-envelope" class="text-purple-600 text-xl" />
                </div>
                <div>
                  <h3 class="font-bold text-lg mb-1">E-mail</h3>
                  <div class="text-gray-600 space-y-1">
                    <p>
                      <strong>RH:</strong> 
                      <a href="mailto:rh@coutinhoshop.com" class="hover:text-blue-600 transition-colors">
                        rh@coutinhoshop.com
                      </a>
                    </p>
                    <p>
                      <strong>Site:</strong> 
                      <a href="https://coutinhoshop.com" target="_blank" class="hover:text-blue-600 transition-colors">
                        coutinhoshop.com
                      </a>
                    </p>
                  </div>
                </div>
              </div>
            </UiCard>

            <UiCard padding="lg" variant="bordered">
              <div class="flex items-start">
                <div class="w-12 h-12 bg-orange-100 rounded-full flex items-center justify-center flex-shrink-0 mr-4">
                  <font-awesome-icon icon="fa-solid fa-clock" class="text-orange-600 text-xl" />
                </div>
                <div>
                  <h3 class="font-bold text-lg mb-1">Horário de Atendimento</h3>
                  <p class="text-gray-600">
                    Segunda a Sexta: 8h às 18h<br>
                    Sábado: 8h às 12h
                  </p>
                </div>
              </div>
            </UiCard>
          </div>

          <!-- Map -->
          <div class="rounded-xl overflow-hidden shadow-lg h-64">
            <iframe
              src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3660.8!2d-47.28!3d-23.2!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x0%3A0x0!2zMjPCsDEyJzAwLjAiUyA0N8KwMTYnNDguMCJX!5e0!3m2!1spt-BR!2sbr!4v1234567890"
              width="100%"
              height="100%"
              style="border:0;"
              allowfullscreen
              loading="lazy"
              referrerpolicy="no-referrer-when-downgrade"
            ></iframe>
          </div>
        </div>
      </div>
    </UiSection>

    <!-- FAQ Section -->
    <UiSection
      variant="gray"
      subtitle="Perguntas Frequentes"
      title="Dúvidas Comuns"
    >
      <div class="max-w-3xl mx-auto space-y-4">
        <UiCard v-for="(faq, index) in faqs" :key="index" padding="lg" variant="bordered">
          <h3 class="font-bold text-lg mb-2">{{ faq.question }}</h3>
          <p class="text-gray-600">{{ faq.answer }}</p>
        </UiCard>
      </div>
    </UiSection>

    <!-- CTA Section -->
    <UiSection
      variant="dark"
      title="Prefere uma Conversa Rápida?"
      description="Entre em contato pelo WhatsApp e fale diretamente com nossa equipe"
      padding="lg"
    >
      <UiButton size="lg" to="https://wa.me/5511978877488" target="_blank">
        <font-awesome-icon icon="fa-solid fa-phone" class="mr-2" />
        Falar no WhatsApp
      </UiButton>
    </UiSection>
  </div>
</template>

<script setup lang="ts">
const form = reactive({
  name: '',
  email: '',
  phone: '',
  subject: '',
  message: '',
  privacy: false,
})

const isSubmitting = ref(false)
const submitStatus = ref<'success' | 'error' | null>(null)
const submitMessage = ref('')

const submitStatusClass = computed(() => {
  if (submitStatus.value === 'success') {
    return 'bg-green-100 text-green-800 border border-green-200'
  }
  if (submitStatus.value === 'error') {
    return 'bg-red-100 text-red-800 border border-red-200'
  }
  return ''
})

const handleSubmit = async () => {
  isSubmitting.value = true
  submitStatus.value = null
  
  try {
    // Simular envio (aqui você integraria com um backend real)
    await new Promise(resolve => setTimeout(resolve, 2000))
    
    // Sucesso
    submitStatus.value = 'success'
    submitMessage.value = 'Mensagem enviada com sucesso! Entraremos em contato em breve.'
    
    // Limpar formulário
    form.name = ''
    form.email = ''
    form.phone = ''
    form.subject = ''
    form.message = ''
    form.privacy = false
    
    // Limpar mensagem após 5 segundos
    setTimeout(() => {
      submitStatus.value = null
    }, 5000)
  } catch (error) {
    submitStatus.value = 'error'
    submitMessage.value = 'Erro ao enviar mensagem. Por favor, tente novamente.'
  } finally {
    isSubmitting.value = false
  }
}

const faqs = [
  {
    question: 'Qual o prazo de resposta?',
    answer: 'Respondemos todas as mensagens em até 24 horas úteis.',
  },
  {
    question: 'Como posso enviar meu currículo?',
    answer: 'Você pode enviar seu currículo através do formulário acima selecionando "Recursos Humanos / Carreiras" ou diretamente para rh@coutinhoshop.com',
  },
  {
    question: 'Vocês atendem em todo o Brasil?',
    answer: 'Sim! Nossos serviços de e-commerce e logística atendem todo o território nacional.',
  },
  {
    question: 'Como posso solicitar um orçamento?',
    answer: 'Preencha o formulário acima selecionando o assunto correspondente ao serviço desejado, e nossa equipe entrará em contato com você.',
  },
]

useHead({
  title: 'Contato - Grupo Coutinho',
  meta: [
    { name: 'description', content: 'Entre em contato com o Grupo Coutinho. Estamos prontos para atender você! WhatsApp, e-mail e telefone disponíveis.' }
  ],
})
</script>
