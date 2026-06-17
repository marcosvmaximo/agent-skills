# CLAUDE.md — Template para Projetos de API/Backend

> Template especializado para APIs REST/GraphQL, microsserviços e backends.
> Copie para a raiz do projeto e ajuste.

---

# [Nome da API]

[Uma frase: o que esta API faz e para quem.]

## Stack

- **Linguagem:** [Go / .NET / Node.js / Python / Java]
- **Framework:** [Gin / ASP.NET Core / Express / FastAPI / Spring Boot]
- **Banco de dados:** [PostgreSQL / MySQL / MongoDB] + [ORM/ODM]
- **Cache:** [Redis / Memcached]
- **Message Broker:** [RabbitMQ / Kafka / SQS] (se houver)
- **Autenticação:** [JWT / OAuth2 / API Keys]

## Arquitetura

**Padrão:** [Clean Architecture / Hexagonal / MVC / CQRS]

```
[Diagrama ASCII das camadas]
API Layer (Controllers/Handlers)
    ↓
Application Layer (Use Cases / Commands / Queries)
    ↓
Domain Layer (Entities / Business Rules)
    ↓
Infrastructure Layer (Repositories / External Services)
```

## Convenções de API

### Endpoints
- REST: `[GET/POST/PUT/PATCH/DELETE] /api/v1/[recursos-plural]`
- Paginação: `?page=1&limit=20` ou cursor-based `?cursor=xxx&limit=20`
- Filtros: `?status=active&createdAfter=2024-01-01`
- Sorting: `?sort=createdAt&order=desc`

### Responses
```json
// Sucesso (200/201)
{ "data": {...}, "meta": {"page": 1, "total": 100} }

// Erro (4xx/5xx)
{ "error": { "code": "VALIDATION_ERROR", "message": "...", "details": [...] } }
```

### Status Codes Padrão
- `200` — OK (GET, PUT, PATCH)
- `201` — Created (POST)
- `204` — No Content (DELETE)
- `400` — Bad Request (validação de input)
- `401` — Unauthorized (não autenticado)
- `403` — Forbidden (sem permissão)
- `404` — Not Found
- `409` — Conflict (duplicata, estado inválido)
- `422` — Unprocessable Entity (regra de negócio)
- `429` — Too Many Requests (rate limit)
- `500` — Internal Server Error

## Convenções de Código

### Nomenclatura
- Entidades: `PascalCase` (User, Order, Payment)
- Commands/Queries: `[Verbo][Entidade]Command` (CreateOrderCommand)
- Handlers: `[Command]Handler` (CreateOrderCommandHandler)
- Repositórios: `I[Entidade]Repository` / `[Entidade]Repository`
- Serviços de domínio: `[Entidade]Service` ou `[Verbo]Service`

### Validação
- Valide na borda (input de API): formato, tipo, campos obrigatórios
- Valide no domínio: regras de negócio, invariantes
- Nunca: lógica de negócio no Controller

### Error Handling
- Exceções de domínio: `[Nome]Exception` (ex: `InsufficientBalanceException`)
- Handler global de exceções mapeia para status codes
- Nunca exponha stack traces ao cliente

## Estrutura de Diretórios

```
src/
  [Projeto].API/
    Controllers/
    Middleware/
    Program.cs
  [Projeto].Application/
    [Módulo]/
      Commands/
      Queries/
      Handlers/
  [Projeto].Domain/
    [Entidade]/
      [Entidade].cs
      I[Entidade]Repository.cs
      Exceptions/
  [Projeto].Infrastructure/
    Repositories/
    Migrations/
    External/
tests/
  [Projeto].Unit.Tests/
  [Projeto].Integration.Tests/
```

## Banco de Dados

- **Migrations:** [comando para criar e aplicar]
- **Seeds:** [se houver, como rodar]
- **Conexão local:** [string de conexão para dev]

### Convenções de Schema
- Tabelas: `PascalCase` ou `snake_case` (escolha um)
- PKs: `Id UUID DEFAULT gen_random_uuid()` (ou auto-increment)
- Datas: sempre `TIMESTAMPTZ`, armazenadas em UTC
- Soft delete: coluna `DeletedAt TIMESTAMPTZ NULL` (se usado)
- Auditoria: `CreatedAt`, `UpdatedAt` em todas as tabelas

## Autenticação

- **Tipo:** JWT Bearer Token
- **Header:** `Authorization: Bearer <token>`
- **Expiração:** [access token TTL] / [refresh token TTL]
- **Como obter token:** `POST /api/v1/auth/login`

## Testes

- **Unit:** testes de domain e application, mocks para repositórios
- **Integration:** testes de endpoints com banco em memória / TestContainers
- **Convenção:** `[Método]_[Cenário]_[ResultadoEsperado]`
- **Setup de integration test:** [como iniciar o banco de teste]

```bash
# Rodar todos
[comando]

# Rodar unit tests apenas
[comando]

# Rodar com coverage
[comando]
```

## Observabilidade

- **Logs:** [estruturado / texto / nível mínimo em prod]
- **Métricas:** [Prometheus / Datadog / CloudWatch]
- **Tracing:** [OpenTelemetry / Jaeger]
- **Health check:** `GET /health` e `GET /health/ready`

## Onde as Coisas Ficam

- Specs de features: `.specs/[feature-slug]/`
- ADRs: `.specs/decisions/ADR-NNN-titulo.md`
- Relatórios de bugs: `.specs/bugs/[bug-name].md`

## Regras Críticas

- [ ] Nunca lógica de negócio em Controllers
- [ ] Nunca EF/ORM diretamente em Application layer — use interfaces
- [ ] Nunca string de conexão no código — use environment variables
- [ ] Nunca retornar stack trace ao cliente
- [ ] Sempre validar input externo antes de processar
