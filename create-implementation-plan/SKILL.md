# create-implementation-plan

Quebra o trabalho de uma feature em fases sequenciais com dependências claras, critérios de conclusão e estimativas. Produz o artefato que o `/implement` usa para executar o trabalho fase a fase.

## Princípio Central

**Fases pequenas, verificáveis e independentes.** Uma fase deve ser completável em uma sessão de trabalho (4-8h), ter critérios de conclusão claros e resultar em código que compila e testes que passam — mesmo que a feature ainda não esteja completa.

## Quando Usar

- Antes de iniciar o `/implement` para features com mais de um passo não-trivial
- Quando mais de uma pessoa vai trabalhar na mesma feature
- Quando é necessário entregar partes da feature incrementalmente

## Pré-requisitos

Funciona melhor com:
- `TECHNICAL-DESIGN.md` existente (fonte de contratos e arquitetura)
- `PRODUCT-REQUIREMENTS.md` existente (critérios de aceite)

Se não houver, pode gerar um plano a partir de uma descrição, mas a qualidade será menor.

## Processo

### Fase 1 — Mapear o Trabalho Total

A partir do design técnico, liste todos os componentes a serem criados ou modificados:

```
Componentes novos:
- [ ] Entidade Order (domínio)
- [ ] IOrderRepository (interface)
- [ ] OrderRepository (implementação EF Core)
- [ ] CreateOrderCommand + Handler
- [ ] OrderController (endpoints)
- [ ] OrderCreatedEvent + Handler (email)
- [ ] Migration de banco
- [ ] Testes unitários: Order, CreateOrderHandler
- [ ] Testes de integração: OrderRepository, OrderController

Componentes modificados:
- [ ] UserService (adicionar método GetById)
- [ ] DI Container (registrar novos serviços)
- [ ] Startup/Program (nova rota)
```

### Fase 2 — Identificar Dependências

Para cada componente, identifique o que ele precisa existir primeiro:

```
OrderController → precisa de: CreateOrderCommand, IOrderRepository
CreateOrderHandler → precisa de: Order (entidade), IOrderRepository, IEmailService
OrderRepository → precisa de: Migration, DbContext atualizado
```

### Fase 3 — Agrupar em Fases

Agrupe os componentes em fases respeitando as dependências:

**Regras de agrupamento:**
- Cada fase deve produzir código que compila e testes que passam
- Dependências vão para fases anteriores
- Prefira fases "inside-out": domínio → aplicação → infraestrutura → API → frontend
- Cada fase deve caber em ~4-8h de trabalho

### Fase 4 — Produzir o Plano

Salve em `.specs/[feature-slug]/IMPLEMENTATION-PLAN.md`:

```markdown
# Plano de Implementação: [Nome da Feature]

**Data:** [data]
**Feature Slug:** [slug]
**Design Técnico:** [link para TECHNICAL-DESIGN.md]
**Estimativa Total:** [X fases / Y-Z dias]

## Resumo das Fases

| Fase | Nome | Tarefas | Estimativa | Dependências |
|------|------|---------|------------|--------------|
| 1 | [nome] | [N] tarefas | [X-Y h] | — |
| 2 | [nome] | [N] tarefas | [X-Y h] | Fase 1 |
| 3 | [nome] | [N] tarefas | [X-Y h] | Fase 2 |

---

## Fase 1: [Nome da Fase]

**Objetivo:** [o que esta fase entrega]
**Critério de conclusão:** [como saber que está pronto]

### Tarefas

- [ ] **1.1** Criar entidade `[Nome]` com campos: [lista]
  - Validações: [lista de invariantes]
  - Método de factory: `[Nome].Create(params)`

- [ ] **1.2** Criar interface `I[Nome]Repository` com métodos:
  - `FindById(id): Task<[Nome]?>`
  - `Create([Nome]): Task<[Nome]>`
  - `Update([Nome]): Task<[Nome]>`

- [ ] **1.3** Testes unitários para a entidade `[Nome]`
  - `[Nome]_Create_WithValidData_ReturnsInstance`
  - `[Nome]_Create_WithInvalidField_ThrowsDomainException`
  - [demais casos relevantes]

**Commit esperado ao final da fase:**
```
feat(domínio): add [Nome] entity with factory method and validation
```

**Checklist de fase:**
- [ ] Todos os testes desta fase passam
- [ ] Build sem erros
- [ ] Interface pública revisada (vai ser usada nas próximas fases)

---

## Fase 2: [Nome da Fase]

**Objetivo:** [o que esta fase entrega]
**Critério de conclusão:** [como saber que está pronto]
**Depende de:** Fase 1 completa

### Tarefas

- [ ] **2.1** Criar `[NomeCommand]` com campos e validações
- [ ] **2.2** Criar `[NomeCommandHandler]` com lógica principal:
  1. [passo lógico]
  2. [passo lógico]
  3. [tratamento de erro]
- [ ] **2.3** Testes unitários do Handler
  - [cenário happy path]
  - [cenário de entidade não encontrada]
  - [cenário de regra de negócio violada]

**Commit esperado:**
```
feat(aplicação): add [NomeCommand] handler with business logic
```

---

## Fase 3: [Nome da Fase]

[mesmo padrão]

---

## Fase N: [Nome da Fase]

[mesmo padrão]

---

## Riscos e Contingências

| Risco | Probabilidade | Impacto | Mitigação |
|-------|---------------|---------|-----------|
| [risco] | Alta/Média/Baixa | Alto/Médio/Baixo | [como mitigar] |

## Decisões a Tomar

Antes de iniciar, confirme:
- [ ] [decisão técnica pendente do design]
- [ ] [questão de produto em aberto]

## Definição de "Feature Completa"

A feature estará completa quando:
1. Todos os critérios de aceite do PRD estiverem cobertos por testes
2. Todos os endpoints documentados no Technical Design estiverem implementados
3. Suite de testes passando (unit, integration, e2e)
4. Code review aprovado
5. Deploy em staging sem erros
```

## Princípios de um Bom Plano

**Fases "inside-out":**
```
Fase 1: Domínio (entidades, regras, interfaces)
Fase 2: Aplicação (casos de uso, handlers, commands)
Fase 3: Infraestrutura (repositórios, migrations, serviços externos)
Fase 4: API (controllers, middleware, validação de request)
Fase 5: Frontend (se houver)
Fase 6: Testes de integração e e2e
```

Esta ordem garante que cada fase tem contratos bem definidos antes de implementar.

**Estimativas realistas:**
- Entidade simples + testes: 1-2h
- Handler com regras de negócio + testes: 2-4h
- Repositório com queries + testes de integração: 2-4h
- Endpoint REST completo + testes: 2-3h
- Componente frontend simples: 2-4h
- Feature completa de média complexidade: 3-5 fases, 2-4 dias

**Fases não são sprints:**
Uma fase pode durar 2h ou um dia inteiro. O critério é a granularidade lógica, não o tempo.

## Roteamento

- Plano aprovado → `/implement` fase por fase
- Dúvidas técnicas → `/create-technical-design` (se o design estiver incompleto)
- Decisões arquiteturais → `/create-adr`

## Invocação

Use `/create-implementation-plan` para iniciar. Forneça o Technical Design
ou descreva o que precisa ser construído e o contexto do projeto.
