# CLAUDE.md — Template para Projetos Frontend

> Template especializado para SPAs, aplicações React/Vue/Angular e PWAs.
> Copie para a raiz do projeto e ajuste.

---

# [Nome do Frontend]

[Uma frase: o que esta aplicação faz e para quem.]

## Stack

- **Framework:** [React / Vue / Angular / Svelte] + [versão]
- **Linguagem:** TypeScript [versão]
- **Styling:** [Tailwind / CSS Modules / styled-components / Material UI]
- **State:** [Zustand / Pinia / NgRx / Redux Toolkit / Context API]
- **Formulários:** [React Hook Form / Formik / Angular Reactive Forms]
- **Fetching:** [TanStack Query / SWR / Apollo / fetch nativo]
- **Testes:** [Jest + Testing Library / Vitest / Cypress]
- **Build:** [Vite / webpack / Next.js / Nuxt]

## Arquitetura

```
src/
  app/                  # Configuração da aplicação, providers, roteamento
  features/             # Feature modules (colocados por funcionalidade)
    [feature]/
      components/       # Componentes específicos da feature
      hooks/            # Hooks específicos
      services/         # Chamadas de API da feature
      types.ts          # Types da feature
      index.ts          # Barrel export
  shared/               # Código compartilhado entre features
    components/         # Componentes reutilizáveis (Button, Input, Modal)
    hooks/              # Hooks reutilizáveis
    utils/              # Funções utilitárias puras
    types/              # Types globais
  assets/               # Imagens, fontes, ícones
```

## Convenções de Componente

### Nomenclatura
- Componentes: `PascalCase` (UserProfile, OrderCard)
- Hooks: `use` + `camelCase` (useUserProfile, useOrderList)
- Utils: `camelCase` (formatCurrency, parseDate)
- Types/Interfaces: `PascalCase` (UserProfile, OrderCardProps)
- Arquivos de componente: `ComponentName.tsx` + `ComponentName.test.tsx`

### Estrutura de um Componente
```tsx
// 1. Imports externos
// 2. Imports internos
// 3. Types/Props
// 4. Componente
// 5. Export (default ou named, escolha um padrão)

interface Props {
  title: string
  onConfirm: () => void
  children: React.ReactNode
}

export function ConfirmModal({ title, onConfirm, children }: Props) {
  // hooks no topo
  // derivações
  // handlers
  // render
}
```

### O que vai onde
- Estado local (UI only) → `useState` no componente
- Estado compartilhado entre componentes → store (Zustand/Pinia/etc.)
- Dados do servidor → cache de fetching (TanStack Query/SWR)
- Estado de URL → `useSearchParams` / router

## Chamadas de API

Todas as chamadas ficam em `features/[feature]/services/`:

```ts
// services/orders.ts
export const ordersApi = {
  getAll: (params: OrderParams) =>
    apiClient.get<PaginatedResponse<Order>>('/orders', { params }),

  getById: (id: string) =>
    apiClient.get<Order>(`/orders/${id}`),

  create: (data: CreateOrderDto) =>
    apiClient.post<Order>('/orders', data),
}
```

Nunca faça fetch direto em componentes — use hooks ou a camada de service.

## Testes

### O que testar
- Componentes: renderização com props distintas, interações do usuário, estados de loading/error
- Hooks: comportamento e efeitos colaterais
- Utils: funções puras com casos de borda

### O que NÃO testar
- Detalhes de implementação (estado interno, nomes de classes CSS)
- Código da biblioteca (não teste se o Button do Material UI funciona)
- Snapshot tests massivos (quebradores de CI caros)

### Estrutura de teste
```tsx
describe('OrderCard', () => {
  it('renders order details correctly', () => {
    render(<OrderCard order={mockOrder} />)
    expect(screen.getByText(mockOrder.id)).toBeInTheDocument()
    expect(screen.getByText(formatCurrency(mockOrder.total))).toBeInTheDocument()
  })

  it('calls onCancel when cancel button is clicked', async () => {
    const onCancel = jest.fn()
    render(<OrderCard order={mockOrder} onCancel={onCancel} />)
    await userEvent.click(screen.getByRole('button', { name: /cancelar/i }))
    expect(onCancel).toHaveBeenCalledWith(mockOrder.id)
  })

  it('shows loading state while fetching', () => {
    render(<OrderCard order={mockOrder} isLoading />)
    expect(screen.getByRole('status')).toBeInTheDocument() // spinner
  })
})
```

## Formulários

- Use `React Hook Form` / Angular Reactive Forms
- Validação client-side é UX, não segurança (sempre valide no backend também)
- Mensagens de erro acessíveis: associe ao input via `aria-describedby`
- Disable submit enquanto enviando, re-enable em erro

## Performance

- Lazy loading de rotas: `React.lazy()` / `loadComponent` / `defineAsyncComponent`
- Imagens: use `loading="lazy"` e formatos modernos (WebP/AVIF)
- Listas grandes: virtualização (`@tanstack/react-virtual` ou similar)
- Memoize apenas quando há problema mensurado (`useMemo`/`useCallback` não são gratuitos)

## Acessibilidade

- Elementos interativos devem ser focáveis via teclado
- Imagens não-decorativas têm `alt` descritivo
- Cores não são o único indicador de estado
- Formulários: `label` associado a cada `input`
- Modais: focus trap e Escape fecha

## Como Rodar

```bash
# Instalar dependências
npm install

# Desenvolvimento
npm run dev

# Testes
npm test

# Testes com coverage
npm run test:coverage

# Build de produção
npm run build

# Preview do build
npm run preview
```

## Variáveis de Ambiente

```
VITE_API_URL=http://localhost:5000
VITE_ENVIRONMENT=development
```

## Onde as Coisas Ficam

- Specs de features: `.specs/[feature-slug]/`
- ADRs: `.specs/decisions/`
- Mocks para testes: `src/__mocks__/` ou ao lado do arquivo

## Regras Críticas

- [ ] Nunca faça fetch direto em componentes — use hooks ou services
- [ ] Nunca hardcode URLs de API — use variáveis de ambiente
- [ ] Nunca commite arquivos `.env` com valores reais
- [ ] Sempre trate estados de loading e erro nas queries
- [ ] Sempre valide no backend — client-side validation é só UX
