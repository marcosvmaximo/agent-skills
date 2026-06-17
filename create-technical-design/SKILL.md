# create-technical-design

Produz uma especificação técnica completa para uma feature, incluindo arquitetura, contratos de API, modelo de dados e estratégia de testes. Serve como guia para o `/create-implementation-plan` e o `/implement`.

## Princípio Central

**Decida antes de implementar.** Um design técnico bem feito elimina ambiguidades durante a implementação, alinha o time em trade-offs antes de eles virarem código difícil de reverter, e documenta o raciocínio por trás das escolhas para revisão futura.

## Quando Usar

- Feature que toca múltiplos módulos ou serviços
- Mudanças de schema de banco de dados
- Novas integrações com sistemas externos
- Alterações de API com clientes existentes
- Qualquer decisão de arquitetura não óbvia

## Pré-requisitos

O `/create-technical-design` funciona melhor com um PRD existente. Se não houver:
- Para features simples: peça uma descrição clara do que precisa ser construído
- Para features complexas: gere o PRD primeiro com `/create-prd`

## Processo

### Fase 1 — Contexto Técnico

Antes de propor um design, mapeie:

1. **Stack atual:** linguagem, framework, banco, infraestrutura
2. **Padrões existentes:** como o projeto já faz autenticação, validação, acesso a dados
3. **Módulos afetados:** quais partes do sistema serão tocadas
4. **Restrições:** versões mínimas, SLAs, limites de infraestrutura
5. **ADRs relevantes:** decisões de arquitetura já tomadas que afetam o escopo

Execute `/contextualize` se precisar de mapeamento detalhado do codebase.

### Fase 2 — Identificar Trade-offs

Para cada decisão significativa, explore as alternativas antes de escolher:

```
Decisão: Como persistir os dados de sessão?

Opção A: JWT stateless
- Prós: sem estado no servidor, escala horizontalmente
- Contras: não pode revogar tokens antes da expiração
- Quando usar: quando revogação não é requisito

Opção B: Session token com Redis
- Prós: revogação imediata, auditoria completa
- Contras: adiciona dependência de Redis, estado no servidor
- Quando usar: quando segurança e revogação são prioritários

Escolha: [opção] porque [justificativa baseada nos requisitos]
```

### Fase 3 — Produzir o Technical Design

Salve em `.specs/[feature-slug]/TECHNICAL-DESIGN.md`:

```markdown
# Technical Design: [Nome da Feature]

**Data:** [data]
**Autor:** [autor]
**PRD relacionado:** [link ou referência]
**Status:** Rascunho | Em Revisão | Aprovado
**Revisores:** [quem deve revisar]

## Visão Geral

[2-3 parágrafos: o que esta feature faz tecnicamente, a abordagem escolhida e por quê]

## Diagrama de Arquitetura

```
[Diagrama ASCII ou descrição do fluxo]

Client → [Auth Middleware] → [Controller] → [UseCase/Handler]
                                                    ↓
                                              [Repository]
                                                    ↓
                                              [Database]
                                                    ↓
                                           [Event Publisher] → [Event Handler]
```

## Modelo de Dados

### Novas Entidades / Tabelas

```sql
-- ou código da entidade na linguagem do projeto
CREATE TABLE orders (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID NOT NULL REFERENCES users(id),
  status      VARCHAR(20) NOT NULL DEFAULT 'pending',
  total       DECIMAL(10,2) NOT NULL,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status) WHERE status = 'pending';
```

### Mudanças em Entidades Existentes

```sql
ALTER TABLE users ADD COLUMN last_order_at TIMESTAMPTZ;
```

**Estratégia de migração:**
- [ ] Migration é reversível (DOWN migration existe)?
- [ ] Afeta tabelas com muitos registros? (se sim, detalhe a estratégia de zero-downtime)
- [ ] Dados existentes precisam de backfill?

## Contratos de API

### Novos Endpoints

#### POST /api/v1/[recurso]

**Request:**
```json
{
  "campo": "tipo e validação",
  "campoOpcional": "tipo (opcional)"
}
```

**Response 201:**
```json
{
  "id": "uuid",
  "campo": "valor",
  "createdAt": "2024-01-01T00:00:00Z"
}
```

**Respostas de erro:**
- `400` — validação falhou (campos obrigatórios, formatos)
- `401` — não autenticado
- `403` — sem permissão
- `409` — conflito (duplicata, estado inválido)
- `422` — regra de negócio violada (detalhar o formato do body de erro)

#### GET /api/v1/[recurso]/:id

[mesmo padrão]

### Mudanças em Endpoints Existentes

**BREAKING CHANGES:** [liste campos removidos ou tipos alterados]
**Backward-compatible changes:** [campos adicionados, novos filtros]
**Estratégia de versionamento:** [se houver clientes externos]

## Componentes e Responsabilidades

### Backend

| Componente | Responsabilidade | Arquivo |
|------------|-----------------|---------|
| `[Handler/Controller]` | [o que faz] | `[caminho sugerido]` |
| `[UseCase/Service]` | [o que faz] | `[caminho sugerido]` |
| `[Repository]` | [o que faz] | `[caminho sugerido]` |
| `[DomainEntity]` | [invariantes que protege] | `[caminho sugerido]` |

### Frontend (se aplicável)

| Componente | Responsabilidade | Arquivo |
|------------|-----------------|---------|
| `[Component]` | [o que exibe] | `[caminho sugerido]` |
| `[Service]` | [o que gerencia] | `[caminho sugerido]` |

## Fluxo de Dados

Descreva o fluxo passo a passo para o caso de uso principal:

```
1. Cliente envia POST /api/v1/orders com { userId, items }
2. Auth middleware valida JWT → extrai userId
3. Controller valida request shape (tipos, campos obrigatórios)
4. CreateOrderHandler:
   a. Busca usuário por userId → lança NotFoundException se não existe
   b. Valida itens: cada item existe e tem estoque → lança OutOfStockException
   c. Calcula total com regras de desconto
   d. Cria entidade Order (domínio valida invariantes)
   e. Persiste via IOrderRepository
   f. Publica OrderCreatedEvent
5. OrderCreatedHandler (async): envia email de confirmação
6. Responde 201 com Order criado
```

## Decisões de Arquitetura

| Decisão | Alternativas Consideradas | Escolha | Justificativa |
|---------|--------------------------|---------|---------------|
| [decisão] | [alt A, alt B] | [escolha] | [por quê] |

## Estratégia de Testes

| Nível | O que testar | Abordagem |
|-------|-------------|-----------|
| Unitário | Domain entities, use cases, validations | Mocks para repositórios e serviços |
| Integração | Repository com banco real, endpoints com servidor em memória | TestContainers ou SQLite in-memory |
| E2E | Happy path + cenário de erro principal | Ambiente de staging, dados controlados |

**Casos de teste críticos:**
- [teste que verifica a regra de negócio mais importante]
- [teste do cenário de erro mais provável]
- [teste de concorrência se aplicável]

## Segurança

- **Autenticação:** [como esta feature autentica]
- **Autorização:** [quem pode fazer o quê]
- **Dados sensíveis:** [quais campos são sensíveis e como são protegidos]
- **Validação de input:** [estratégia de sanitização]
- **Rate limiting:** [necessário? limites]

## Performance

- **Volume esperado:** [requests/segundo, registros afetados]
- **SLA:** [tempo de resposta aceitável]
- **Estratégia de cache:** [o que cachejar, TTL, invalidação]
- **Queries de banco:** [índices necessários, queries que precisam de atenção]

## Observabilidade

- **Logs:** [o que logar, nível, estrutura]
- **Métricas:** [o que medir — latência, erros, volume]
- **Alertas:** [o que deve gerar alerta e threshold]
- **Tracing:** [distributed tracing se aplicável]

## Plano de Rollout

- [ ] Feature flag necessária?
- [ ] Migração de dados antes ou depois do deploy?
- [ ] Rollback possível sem downtime?
- [ ] Comunicação necessária com outros times?

## Perguntas em Aberto

| # | Pergunta | Impacto no Design | Responsável |
|---|----------|-------------------|-------------|
| 1 | [pergunta técnica pendente] | [o que bloqueia] | [quem decide] |
```

### Fase 4 — Revisão

O design técnico deve ser revisado por pelo menos um dev antes de iniciar a implementação. Checklist:

- [ ] Todas as decisões de trade-off estão documentadas?
- [ ] O modelo de dados suporta todos os requisitos do PRD?
- [ ] Os contratos de API são consistentes com o padrão existente?
- [ ] A estratégia de testes é suficiente para o risco?
- [ ] Há preocupações de segurança não endereçadas?
- [ ] Performance está adequada para o volume esperado?

## Roteamento

- Design aprovado → `/create-implementation-plan`
- Decisão arquitetural controversa → `/create-adr` para documentar separadamente
- Mudança que afeta outros times → `/create-rfc`

## Invocação

Use `/create-technical-design` para iniciar. Forneça o PRD ou descreva a feature
e o contexto técnico do projeto.
