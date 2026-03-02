# Grupo Coutinho - Site Institucional

Site institucional moderno e responsivo desenvolvido com Nuxt 4 e Tailwind CSS para o Grupo Coutinho.

## 🚀 Características

- ✅ Nuxt 4 (última versão)
- ✅ Tailwind CSS para estilização
- ✅ TypeScript
- ✅ Componentes reutilizáveis
- ✅ Design responsivo (mobile-first)
- ✅ SEO otimizado
- ✅ Performance otimizada
- ✅ Ícones Heroicons

## 📁 Estrutura do Projeto

```
nuxt-app/
├── app/
│   ├── components/
│   │   ├── ui/          # Componentes base reutilizáveis
│   │   │   ├── Button.vue
│   │   │   ├── Card.vue
│   │   │   ├── Container.vue
│   │   │   ├── Hero.vue
│   │   │   └── Section.vue
│   │   └── sections/    # Componentes de seções
│   │       ├── Header.vue
│   │       └── Footer.vue
│   ├── layouts/
│   │   └── default.vue  # Layout principal
│   ├── pages/           # Páginas do site
│   │   ├── index.vue         # Home
│   │   ├── sobre.vue         # Sobre Nós
│   │   ├── servicos.vue      # Serviços
│   │   ├── sustentabilidade.vue
│   │   ├── carreiras.vue     # Carreiras
│   │   └── contato.vue       # Contato
│   └── app.vue
├── public/
├── nuxt.config.ts
├── tailwind.config.js
└── package.json
```

## 🎨 Páginas Implementadas

### 1. **Home** (`/`)
- Hero section com call-to-action
- Seção de valores da empresa
- Serviços principais
- Missão e visão
- Estatísticas
- CTA final

### 2. **Sobre Nós** (`/sobre`)
- História da empresa
- Missão, visão e valores
- Diferenciais competitivos
- Timeline da empresa

### 3. **Serviços** (`/servicos`)
- E-commerce de Vestuário
- Logística e Distribuição
- Processo de atendimento
- Vantagens e benefícios

### 4. **Sustentabilidade** (`/sustentabilidade`)
- Compromisso ambiental
- Iniciativas sustentáveis
- Gestão de recursos
- Metas de sustentabilidade

### 5. **Carreiras** (`/carreiras`)
- Cultura da empresa
- Plano de carreira
- Benefícios
- Vagas abertas
- Depoimentos de colaboradores

### 6. **Contato** (`/contato`)
- Formulário de contato
- Informações de contato
- Mapa de localização
- FAQ

## 🛠️ Instalação

### Pré-requisitos
- Node.js 18+ instalado
- npm ou pnpm

### Passos

1. **Instalar dependências:**
```bash
npm install
```

2. **Executar em modo de desenvolvimento:**
```bash
npm run dev
```

O site estará disponível em `http://localhost:3000`

3. **Build para produção:**
```bash
npm run build
```

4. **Preview da build de produção:**
```bash
npm run preview
```

## 🎨 Componentes UI

### Button
Componente de botão reutilizável com várias variantes:
- `variant`: primary, secondary, outline, ghost
- `size`: sm, md, lg
- `fullWidth`: boolean
- Suporta links internos (NuxtLink) e externos

### Card
Cartão versátil para conteúdo:
- Suporte a header, conteúdo e footer
- Variantes: default, bordered, elevated
- Efeito hover opcional

### Container
Container responsivo com max-width:
- Tamanhos: sm, md, lg, xl, full
- Padding responsivo automático

### Section
Seção completa com título e descrição:
- Variantes de fundo: default, gray, dark
- Suporte a subtitle, título e descrição
- Padding configurável

### Hero
Seção hero para topo de páginas:
- Título, subtítulo e descrição
- Slots para ações e imagem
- Gradiente de fundo

## 📝 Customização

### Cores
As cores principais podem ser customizadas no `tailwind.config.js`:
```js
theme: {
  extend: {
    colors: {
      primary: {...},
      secondary: {...}
    }
  }
}
```

### Informações da Empresa
Atualize as informações nos componentes:
- `components/sections/Footer.vue` - Informações de contato
- `components/sections/Header.vue` - Menu de navegação
- Páginas individuais conforme necessário

## 🔧 Tecnologias Utilizadas

- **Nuxt 4**: Framework Vue.js para aplicações web
- **Vue 3**: Framework JavaScript progressivo
- **TypeScript**: Superset de JavaScript com tipagem estática
- **Tailwind CSS**: Framework CSS utility-first
- **Heroicons**: Biblioteca de ícones
- **unplugin-icons**: Plugin para importação automática de ícones

## 📱 Responsividade

O site é totalmente responsivo e otimizado para:
- 📱 Mobile (< 640px)
- 📱 Tablet (640px - 1024px)
- 💻 Desktop (> 1024px)

## ⚡ Performance

- Lazy loading de imagens
- Code splitting automático
- CSS otimizado e minificado
- Componentes assíncronos
- Otimização de assets

## 🔍 SEO

- Meta tags configuradas em cada página
- Títulos e descrições otimizadas
- Estrutura semântica HTML5
- URLs amigáveis

## 📞 Informações de Contato

- **Endereço**: Rua Soldado Expedicionário Alves de Araújo, Nº 118, Salto/SP
- **WhatsApp**: (11) 97887-7488
- **E-mail**: rh@coutinhoshop.com
- **Site**: coutinhoshop.com

## 📄 Licença

Este projeto é propriedade do Grupo Coutinho.

---

**Grupo Coutinho** - Excelência em Logística e Comércio desde 2020
