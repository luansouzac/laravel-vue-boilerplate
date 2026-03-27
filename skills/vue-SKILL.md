# Skill: Vue.js 3 — Vallore Gestões

## Quando esta skill ativa
Sempre que estiver trabalhando em qualquer arquivo `.vue`, composable, store Pinia, configuração de rotas ou utilitário de frontend do projeto.

---

## Stack e Versões

- Vue.js 3 com Composition API (`<script setup>`) — **nunca Options API**
- Vue Router 4
- Pinia para estado global — **nunca Vuex**
- Axios centralizado em composables/services — nunca direto no componente
- Tailwind CSS para estilização
- CSS Variables para o tema da marca (design system)

---

## Design System — Cores da Vallore

Todas as cores da interface usam CSS variables definidas em `:root`. Nunca use valores hex diretamente em componentes — sempre referencie as variables.

```css
/* assets/css/variables.css */
:root {
  /* Cores primárias da marca Vallore */
  --color-primary:        #5C7B93;   /* Cor dos botões e do texto "TRANSFORMA" */
  --color-primary-dark:   #455C6E;   /* Tom mais escuro para hover/active */
  --color-primary-light:  #E8EDF1;   /* Fundo sutil com um leve toque da cor primária */

  /* Cores secundárias */
  --color-secondary:      #12151A;   /* Cor do header e dos cards escuros */
  --color-secondary-dark: #0A0C0F;   /* Fundo ainda mais escuro (ex: footer ou hover de cards) */

  /* Neutros */
  --color-bg:             #F8F9FA;
  --color-surface:        #FFFFFF;
  --color-border:         #E2E8F0;
  --color-text:           #1A202C;
  --color-text-muted:     #718096;

  /* Feedback */
  --color-success:        #38A169;
  --color-warning:        #D69E2E;
  --color-danger:         #E53E3E;
  --color-info:           #3182CE;

  /* Tipografia */
  --font-sans: 'Inter', system-ui, sans-serif;
  --radius-md: 0.5rem;
  --radius-lg: 0.75rem;
  --shadow-sm: 0 1px 3px rgba(0,0,0,0.1);
  --shadow-md: 0 4px 12px rgba(0,0,0,0.1);
}
```

> ⚠️ Os hex de `--color-primary` e `--color-secondary` devem ser preenchidos com as cores oficiais da Vallore. A estrutura de variables já está pronta para o White Label futuro — trocar as cores será apenas atualizar este arquivo.

---

## Regras de Código

### Sempre
- `<script setup>` em todos os componentes — sem exceção
- PascalCase para componentes, kebab-case para arquivos
- Pinia para estado compartilhado entre componentes distantes
- Axios centralizado em `services/` ou composables `use*()`
- Props tipadas com TypeScript ou `defineProps` com tipos explícitos
- Emits declarados com `defineEmits`

### Nunca
- ❌ Options API (`data()`, `methods:`, `computed:`)
- ❌ Vuex
- ❌ `axios.get()` diretamente dentro de um componente
- ❌ Hex hardcoded em `style` — usar CSS variables
- ❌ Lógica de negócio/API dentro de componentes — extrair para composable

---

## Estrutura de Pastas

```
src/
├── assets/
│   └── css/
│       └── variables.css       # Design tokens / CSS variables
├── components/
│   ├── ui/                     # Componentes genéricos reutilizáveis
│   │   ├── AppModal.vue        # Modal único global
│   │   ├── AppToast.vue        # Sistema de notificações
│   │   ├── AppButton.vue       # Botão padronizado
│   │   └── AppTable.vue        # Tabela padronizada
│   └── [modulo]/               # Componentes específicos por módulo
├── composables/                # Lógica reutilizável (use*.ts)
│   ├── useModal.ts             # Controle global do modal
│   ├── useToast.ts             # Controle global de notificações
│   └── useApi.ts               # Wrapper do Axios
├── services/                   # Chamadas à API por domínio
│   ├── processService.ts
│   ├── userService.ts
│   └── documentService.ts
├── stores/                     # Pinia stores
│   ├── auth.ts
│   ├── tenant.ts
│   └── ui.ts                   # Estado de UI (modal, toast, sidebar)
├── router/
│   └── index.ts
└── views/                      # Páginas (uma por rota)
```

---

## Padrão de Modal Global (AppModal)

Todos os formulários de cadastro e edição abrem em um único componente modal global, controlado via composable `useModal()`. **Nunca criar modais ad-hoc por página.**

### Como funciona

```ts
// composables/useModal.ts
import { ref, markRaw } from 'vue'

const isOpen = ref(false)
const modalComponent = ref(null)
const modalProps = ref({})
const modalTitle = ref('')

export function useModal() {
  function open(component, props = {}, title = '') {
    modalComponent.value = markRaw(component)
    modalProps.value = props
    modalTitle.value = title
    isOpen.value = true
  }

  function close() {
    isOpen.value = false
    // Limpa após transição
    setTimeout(() => {
      modalComponent.value = null
      modalProps.value = {}
      modalTitle.value = ''
    }, 300)
  }

  return { isOpen, modalComponent, modalProps, modalTitle, open, close }
}
```

```vue
<!-- components/ui/AppModal.vue -->
<script setup>
import { useModal } from '@/composables/useModal'
const { isOpen, modalComponent, modalProps, modalTitle, close } = useModal()
</script>

<template>
  <Teleport to="body">
    <Transition name="modal">
      <div v-if="isOpen" class="modal-overlay" @click.self="close">
        <div class="modal-container">
          <div class="modal-header">
            <h2>{{ modalTitle }}</h2>
            <button @click="close" class="modal-close">✕</button>
          </div>
          <div class="modal-body">
            <component :is="modalComponent" v-bind="modalProps" @success="close" />
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<style scoped>
.modal-overlay {
  position: fixed; inset: 0;
  background: rgba(0,0,0,0.5);
  display: flex; align-items: center; justify-content: center;
  z-index: 1000;
}
.modal-container {
  background: var(--color-surface);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-md);
  width: 100%; max-width: 560px;
  max-height: 90vh; overflow-y: auto;
}
.modal-header {
  display: flex; align-items: center; justify-content: space-between;
  padding: 1.25rem 1.5rem;
  border-bottom: 1px solid var(--color-border);
}
.modal-body { padding: 1.5rem; }

/* Transições */
.modal-enter-active, .modal-leave-active { transition: opacity 0.25s ease; }
.modal-enter-from, .modal-leave-to { opacity: 0; }
</style>
```

### Como usar em qualquer página

```vue
<script setup>
import { useModal } from '@/composables/useModal'
import ProcessForm from '@/components/process/ProcessForm.vue'

const { open } = useModal()

function openCreateProcess() {
  open(ProcessForm, { mode: 'create' }, 'Novo Processo')
}

function openEditProcess(process) {
  open(ProcessForm, { mode: 'edit', process }, 'Editar Processo')
}
</script>

<template>
  <AppButton @click="openCreateProcess">+ Novo Processo</AppButton>
</template>
```

**O `AppModal.vue` deve ser registrado uma única vez no `App.vue`.**

---

## Padrão de Toast/Notificações (AppToast)

Notificações de feedback (sucesso, erro, aviso) controladas via `useToast()`:

```ts
// composables/useToast.ts
import { ref } from 'vue'

const toasts = ref([])
let nextId = 0

export function useToast() {
  function add(message, type = 'success', duration = 4000) {
    const id = ++nextId
    toasts.value.push({ id, message, type })
    setTimeout(() => remove(id), duration)
  }

  function remove(id) {
    toasts.value = toasts.value.filter(t => t.id !== id)
  }

  const success = (msg) => add(msg, 'success')
  const error   = (msg) => add(msg, 'danger')
  const warning = (msg) => add(msg, 'warning')
  const info    = (msg) => add(msg, 'info')

  return { toasts, success, error, warning, info, remove }
}
```

### Uso após submit de formulário no modal

```vue
<script setup>
import { useToast } from '@/composables/useToast'
const toast = useToast()
const emit = defineEmits(['success'])

async function handleSubmit() {
  try {
    await processService.create(form)
    toast.success('Processo criado com sucesso!')
    emit('success') // fecha o modal automaticamente
  } catch (e) {
    toast.error('Erro ao criar processo. Tente novamente.')
  }
}
</script>
```

---

## Padrão de Service (chamadas à API)

```ts
// services/processService.ts
import { useApi } from '@/composables/useApi'

const api = useApi()

export const processService = {
  list:   (params?)  => api.get('/processes', { params }),
  show:   (id)       => api.get(`/processes/${id}`),
  create: (data)     => api.post('/processes', data),
  update: (id, data) => api.put(`/processes/${id}`, data),
  remove: (id)       => api.delete(`/processes/${id}`),
}
```

---

## Padrão de Store Pinia

```ts
// stores/auth.ts
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'

export const useAuthStore = defineStore('auth', () => {
  const user = ref(null)
  const token = ref(localStorage.getItem('token'))

  const isAuthenticated = computed(() => !!token.value)
  const isMaster = computed(() => user.value?.role === 'master')
  const isTenantAdmin = computed(() => user.value?.role === 'tenant_admin')

  function setUser(u) { user.value = u }
  function logout() {
    user.value = null
    token.value = null
    localStorage.removeItem('token')
  }

  return { user, token, isAuthenticated, isMaster, isTenantAdmin, setUser, logout }
})
```

---

## O que NUNCA fazer

- ❌ Options API
- ❌ Vuex
- ❌ Axios direto no componente
- ❌ Hex hardcoded em `style` ou `class` — usar CSS variables
- ❌ Criar modais avulsos por página — sempre usar `AppModal` + `useModal()`
- ❌ Lógica de API no componente — extrair para service ou composable
- ❌ Commit sem aprovação explícita do responsável
