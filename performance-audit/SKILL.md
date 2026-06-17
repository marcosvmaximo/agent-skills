# performance-audit

Identifica gargalos de performance de forma estruturada — do sintoma à causa raiz — e propõe otimizações com impacto estimado e risco. Foca em melhorias mensuráveis, não em premature optimization.

## Princípio Central

**"Measure, don't guess."** Nunca otimize sem antes medir. Uma otimização sem baseline é só complexidade adicionada. O ciclo correto é: medir → identificar gargalo → otimizar → medir novamente.

## Quando Usar

- Usuários ou monitoramento reportam lentidão
- Antes de lançar feature com consultas ou processamento pesado
- Após crescimento significativo de dados ou usuários
- Revisão periódica de queries de banco de dados

## Processo

### Fase 1 — Definir o Problema de Performance

Sem métricas, não há problema de performance — há feeling. Colete:

1. **Qual operação é lenta?** (endpoint, query, processo)
2. **Qual é o tempo atual?** (P50, P95, P99 se disponível)
3. **Qual é o tempo aceitável?** (SLA ou expectativa do usuário)
4. **Volume:** quantos registros/requests/usuários simultâneos?
5. **Quando ficou lento?** (após feature X, crescimento de dados, aumento de tráfego?)

### Fase 2 — Estabelecer Baseline

Antes de qualquer mudança, meça:

```bash
# Tempo de resposta de endpoint
curl -w "@curl-format.txt" -s -o /dev/null http://localhost:PORT/endpoint

# Tempo de query SQL
EXPLAIN ANALYZE SELECT ...;

# Profiling de aplicação
[ferramenta específica do stack: dotnet-trace, pprof, clinic.js, py-spy, etc.]

# Benchmark de função específica
[BenchmarkDotNet / hyperfine / k6 / autocannon]
```

Documente a baseline antes de tocar qualquer código.

### Fase 3 — Identificar Gargalos

Procure por categorias em ordem de impacto típico:

#### 3.1 Banco de Dados (fonte de 80% dos problemas de performance)

**N+1 Queries:**
```
Sinal: N queries onde deveria haver 1-2. Comum em loops que fazem query.

Exemplo problemático:
orders.forEach(order => {
  order.items = db.query("SELECT * FROM items WHERE order_id = ?", order.id)
})
// → N queries para N orders

Solução: JOIN ou carregamento batch
SELECT o.*, i.* FROM orders o
JOIN items i ON i.order_id = o.id
WHERE o.user_id = ?
```

**Índices faltando:**
```sql
-- Identifique queries sem índice
EXPLAIN ANALYZE SELECT * FROM orders WHERE status = 'pending' AND created_at > NOW() - INTERVAL '7 days';
-- Procure por: "Seq Scan" em tabelas grandes (seq scan em tabelas < 1000 linhas é OK)

-- Crie índice composto para a query
CREATE INDEX idx_orders_status_created ON orders(status, created_at DESC)
WHERE status = 'pending'; -- índice parcial se filtro é seletivo
```

**Queries não otimizadas:**
```sql
-- Ruim: SELECT * retorna dados desnecessários
SELECT * FROM users WHERE id = ?

-- Bom: selecione apenas o que precisa
SELECT id, email, name FROM users WHERE id = ?

-- Ruim: DISTINCT em tabela grande sem índice
SELECT DISTINCT category FROM products

-- Ruim: função em coluna indexada (impede uso do índice)
WHERE LOWER(email) = 'user@example.com'
-- Bom: índice funcional ou normalizar na inserção
WHERE email = LOWER('user@example.com')
```

**Paginação ineficiente:**
```sql
-- Ruim: OFFSET em tabelas grandes (varre tudo até o offset)
SELECT * FROM orders ORDER BY created_at DESC LIMIT 20 OFFSET 10000

-- Bom: cursor-based pagination
SELECT * FROM orders
WHERE created_at < :last_seen_cursor
ORDER BY created_at DESC
LIMIT 20
```

#### 3.2 Cache

**O que deve ser cacheado:**
- Dados lidos frequentemente, alterados raramente (configurações, categorias)
- Resultados de computações caras (relatórios, agregações)
- Respostas de APIs externas (com TTL adequado)

**O que NÃO deve ser cacheado:**
- Dados que precisam ser sempre frescos (saldos, estoques em tempo real)
- Dados sensíveis sem cuidado especial

**Invalidação de cache:**
```
TTL-based: simples, pode retornar dados levemente stale
Event-based: invalida no evento (update, delete) — mais complexo, mais preciso
Write-through: atualiza cache junto com o banco — consistente, overhead na escrita
```

#### 3.3 Algoritmos e Estruturas de Dados

```
Sinais de problema:
- Loops aninhados em conjuntos grandes: O(n²) ou pior
- Busca em lista onde deveria usar Set/Map/HashSet: O(n) vs O(1)
- Ordenação desnecessária (quando apenas o top-N é necessário)
- Operações em memória em conjuntos que não cabem em RAM

Substituições comuns:
- Array.includes() em loop → Set.has()
- Ordenar tudo para pegar o menor → min-heap ou sort parcial
- Recalcular valores em cada chamada → memoize/cache
```

#### 3.4 I/O e Rede

```
- Chamadas síncronas que poderiam ser paralelas (Promise.all, Task.WhenAll)
- Payloads grandes sem compressão (gzip/brotli)
- Sem paginação em listagens que crescem
- Polling onde WebSocket ou Server-Sent Events seria melhor
- Imagens não otimizadas (formato, tamanho, lazy loading)
```

#### 3.5 Memória

```
- Memory leaks: objetos que crescem sem limite
- Alocações desnecessárias em hot paths (dentro de loops)
- GC pressure: muitos objetos de vida curta criados em alta frequência
- Streams não fechados, connections não retornadas ao pool
```

### Fase 4 — Produzir o Relatório

Salve em `.specs/performance/audit-[slug]-[data].md`:

```markdown
# Auditoria de Performance: [Escopo]

**Data:** [data]
**Escopo:** [o que foi auditado]
**SLA/Meta:** [tempo de resposta alvo]

## Baseline Medido

| Operação | P50 | P95 | P99 | Volume |
|----------|-----|-----|-----|--------|
| [endpoint/query] | [ms] | [ms] | [ms] | [req/s ou registros] |

## Gargalos Identificados

### Gargalo 1: [Título] — Impacto Estimado: [Alto/Médio/Baixo]

**Tipo:** N+1 query / Missing index / Algorithm / Cache miss / etc.
**Localização:** `[arquivo:linha]` ou `[endpoint]`
**Custo atual:** [tempo/queries por request]

**Evidência:**
```sql
-- ou código
[o que foi medido / EXPLAIN ANALYZE output]
```

**Proposta de otimização:**
```sql
-- ou código
[solução proposta]
```

**Impacto estimado:** de [X ms] para [Y ms] (~[Z]% de redução)
**Risco:** Baixo / Médio / Alto — [justificativa]
**Complexidade de implementação:** [horas estimadas]

---

[Repita para cada gargalo]

## Plano de Ação Priorizado

| Prioridade | Otimização | Impacto | Risco | Esforço |
|------------|------------|---------|-------|---------|
| 1 | [título] | Alto | Baixo | 2h |
| 2 | [título] | Alto | Médio | 1 dia |
| 3 | [título] | Médio | Baixo | 4h |

## Métricas de Sucesso

Após implementar as otimizações prioritárias, espera-se:
- [operação X]: de [A ms] para [B ms]
- [throughput Y]: de [A req/s] para [B req/s]

**Como validar:** [comando ou ferramenta de benchmarking]

## O que NÃO otimizar (ainda)

[Áreas que foram avaliadas mas não têm impacto suficiente para justificar o risco/esforço agora]
```

## Roteamento

- Otimizações identificadas → `/implement` para as mais prioritárias
- Mudança de schema/índice → incluir como parte do `/create-implementation-plan`
- Decisão arquitetural (ex: adicionar Redis) → `/create-adr`

## Invocação

Use `/performance-audit` para iniciar. Forneça:
- A operação lenta (endpoint, query, processo)
- O tempo atual observado
- O tempo esperado/aceitável
- O volume de dados/tráfego envolvido
