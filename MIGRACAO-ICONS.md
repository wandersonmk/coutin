# Migração do Heroicons para Font Awesome - Guia Completo

## ✅ Status da Migração

### Arquivos Migrados:
- ✅ `app.vue`
- ✅ `nuxt.config.ts`
- ✅ `package.json`
- ✅ `plugins/fontawesome.ts` (criado)
- ✅ `assets/css/fontawesome.css` (criado)
- ✅ `pages/index.vue` (parcialmente)
- ✅ `pages/sobre.vue` (completo)

### Arquivos Pendentes:
- ❌ `pages/servicos.vue` (precisa correções)
- ❌ `pages/sustentabilidade.vue`
- ❌ `pages/carreiras.vue`
- ❌ `pages/contato.vue`  
-  `components/sections/Header.vue` (verificar)
- ❌ `components/sections/Footer.vue` (verificar)

## 🔧 Como Corrigir os Erros

### 1. Servidor Rodando
O servidor está rodando em **http://localhost:3001** (porta 3001 porque 3000 estava ocupada).

### 2. Mapeamento de Ícones

Substitua os imports antigos pelos ícones do Font Awesome:

| Heroicon (Antigo) | Font Awesome (Novo) |
|-------------------|---------------------|
| `IconCheck` / `check-circle` | `fa-solid fa-circle-check` |
| `IconTarget` / `target` | `fa-solid fa-bullseye` |
| `IconEye` / `eye` | `fa-solid fa-eye` |
| `IconHeart` / `heart` | `fa-solid fa-heart` |
| `IconTruck` / `truck` | `fa-solid fa-truck-fast` |
| `IconLeaf` / `leaf` | `fa-solid fa-leaf` |
| `IconUsers` / `users` | `fa-solid fa-users` |
| `IconBolt` / `bolt` | `fa-solid fa-bolt` |
| `IconShieldCheck` / `shield-check` | `fa-solid fa-shield-halved` |
| `IconLightBulb` / `light-bulb` | `fa-solid fa-lightbulb` |
| `IconScale` / `scale` | `fa-solid fa-scale-balanced` |
| `IconShoppingBag` / `shopping-bag` | `fa-solid fa-bag-shopping` |
| `IconChart` / `chart-bar` | `fa-solid fa-chart-column` |
| `IconClock` / `clock` | `fa-solid fa-clock` |
| `IconStar` / `star` | `fa-solid fa-star` |
| `IconAcademic` / `academic-cap` | `fa-solid fa-graduation-cap` |
| `IconCurrency` / `currency-dollar` | `fa-solid fa-dollar-sign` |
| `IconCalendar` / `calendar` | `fa-solid fa-calendar` |
| `IconGift` / `gift` | `fa-solid fa-gift` |
| `IconTrophy` / `trophy` | `fa-solid fa-trophy` |
| `IconHome` / `home` | `fa-solid fa-house` |
| `IconMap` / `map-pin` | `fa-solid fa-location-dot` |
| `IconMail` / `envelope` | `fa-solid fa-envelope` |
| `IconPhone` / `phone` | `fa-solid fa-phone` |
| `IconDroplet` / `beaker` | `fa-solid fa-flask` |
| `IconRecycle` / `arrow-path` | `fa-solid fa-arrows-rotate` |

### 3. Padrão de Substituição

####  **Remover Imports**
```vue
// ❌ REMOVER
import IconCheck from '~icons/heroicons/check-circle-20-solid'
import IconUsers from '~icons/heroicons/users-20-solid'
```

#### B. **Substituir no Template**
```vue
<!-- ❌ ANTIGO -->
<IconCheck class="w-6 h-6 text-blue-600" />
<component :is="value.icon" class="w-8 h-8 text-blue-600" />

<!-- ✅ NOVO -->
<font-awesome-icon icon="fa-solid fa-circle-check" class="text-blue-600 text-2xl" />
<font-awesome-icon :icon="value.icon" class="text-blue-600 text-3xl" />
```

#### C. **Substituir em Dados (Arrays/Objects)**
```vue
// ❌ ANTIGO
const values = [
  {
    icon: IconBolt,
  }
]

// ✅ NOVO  
const values = [
  {
    icon: 'fa-solid fa-bolt',
  }
]
```

### 4. Tamanhos de Ícones

Font Awesome usa classes Tailwind diferentes:

| Heroicons (w-X h-X) | Font Awesome (text-X) |
|---------------------|----------------------|
| `w-4 h-4` | `text-base` ou omitir |
| `w-6 h6` | `text-xl` ou `text-2xl` |
| `w-8 h-8` | `text-3xl` |
| `w-12 h-12` | `text-5xl` |
| `w-16 h-16` | `text-6xl` |
| `w-20 h20` | `text-7xl` |
| `w-32 h-32` | `text-8xl` |

## 📝 Próximos Passos

1. **Parar o servidor** (Ctrl+C no terminal)
2. **Corrigir cada arquivo** seguindo o guia acima
3. **Reiniciar o servidor**: `npm run dev`
4. **Testar cada página** em http://localhost:3001

## 🆘 Precisa de Ajuda?

Se preferir, posso criar versões corretas completas de cada arquivo pendente. Apenas me avise!
