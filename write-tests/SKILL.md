# write-tests

Escreve testes para código existente ou novo, com cobertura estratégica dos casos mais importantes. Produz testes que documentam o comportamento e protegem contra regressões.

## Princípio Central

**Testes são documentação executável.** Um bom teste descreve o comportamento esperado de forma tão clara que qualquer dev entende o contrato sem ler o código de produção.

## Quando Usar

- Antes de refatorar código sem cobertura (safety net)
- Após implementar uma feature nova (validação)
- Para documentar comportamento de código legado antes de modificá-lo
- Quando um bug foi encontrado (escreva o teste que reproduz primeiro)

## Tipos de Teste e Quando Usar Cada Um

| Tipo | Escopo | Velocidade | Custo | Quando usar |
|------|--------|------------|-------|-------------|
| **Unitário** | Função/classe isolada | Milissegundos | Baixo | Lógica de negócio, algoritmos, validações |
| **Integração** | Módulo + dependências reais | Segundos | Médio | Repositórios, serviços externos, API endpoints |
| **E2E** | Fluxo completo do usuário | Minutos | Alto | Happy paths críticos, fluxos de pagamento, auth |

**Regra prática:** Se você pode testar unitariamente, teste unitariamente. Use integração quando as interações com dependências são o que importa.

## Processo

### Fase 1 — Identificar o que testar

Para o código alvo, identifique:

**Comportamentos críticos:**
- Happy path principal
- Edge cases (null, empty, zero, max values)
- Casos de erro esperados
- Invariantes de negócio

**Prioridade:**
```
1. Casos que, se quebrarem, causam perda de dados ou problemas financeiros
2. Casos que, se quebrarem, o usuário não consegue usar a feature principal
3. Casos de edge case comuns (null, empty)
4. Casos de edge case raros mas documentados
```

### Fase 2 — Mapear os Casos

Antes de escrever código, liste os testes que vai escrever:

```
Função: calcularDesconto(preco, percentual)

✅ desconto padrão (100, 10) → retorna 90
✅ desconto 0% → retorna o valor original
✅ desconto 100% → retorna 0
✅ preço 0 → retorna 0
❌ percentual negativo → lança exceção
❌ percentual > 100 → lança exceção
❌ preço negativo → lança exceção
🔲 arredondamento: 33.333... → retorna 33.33 (2 casas decimais)
```

### Fase 3 — Escrever os Testes

#### Estrutura AAA (Arrange-Act-Assert)

```
// [nenhum comentário explícito de "Arrange/Act/Assert" se o código já é claro]
const desconto = calcularDesconto(100, 10)
expect(desconto).toBe(90)
```

Para testes mais complexos, os comentários ficam implícitos na estrutura:
```
// Arrange
const usuario = criarUsuarioComSaldo(1000)
const compra = criarCompra({ total: 1500 })

// Act
const resultado = processarPagamento(usuario, compra)

// Assert
expect(resultado.status).toBe('saldo_insuficiente')
expect(usuario.saldo).toBe(1000) // saldo não foi alterado
```

#### Nomenclatura de Testes

**Padrão recomendado:** `[Método]_[Cenário]_[ResultadoEsperado]`

```
// Unitários
GetById_WhenUserNotFound_ReturnsNull
ProcessPayment_WithInsufficientBalance_ThrowsException
ValidateEmail_WithInvalidFormat_ReturnsFalse

// Integração
CreateOrder_WithValidData_SavesAndReturnsOrderId
GetUserOrders_WhenUserHasOrders_ReturnsPaginatedList

// E2E
CheckoutFlow_HappyPath_CompletesOrderAndSendsEmail
```

**Alternativa BDD** (mais legível para comportamentos de produto):
```
describe('Checkout', () => {
  describe('quando o usuário tem saldo suficiente', () => {
    it('completa a compra', () => { ... })
    it('debita o saldo do usuário', () => { ... })
    it('envia email de confirmação', () => { ... })
  })

  describe('quando o usuário não tem saldo suficiente', () => {
    it('retorna erro de saldo insuficiente', () => { ... })
    it('não altera o saldo', () => { ... })
  })
})
```

#### Test Doubles: quando usar cada um

| Double | O que faz | Quando usar |
|--------|-----------|-------------|
| **Stub** | Retorna valor fixo | Isolar dependência que retorna dados |
| **Mock** | Verifica se foi chamado | Verificar side effects (emails, eventos) |
| **Fake** | Implementação simples funcional | In-memory database, filesystem falso |
| **Spy** | Observa chamadas reais | Quando precisa do comportamento real + verificação |

**Evite mocks excessivos.** Se você está mockando tudo, provavelmente está testando a implementação, não o comportamento.

### Fase 4 — Validar Qualidade dos Testes

Cada teste deve passar no checklist:

- [ ] **Falha quando deveria falhar?** Delete o código que o teste verifica — ele deve falhar
- [ ] **Nome descreve o comportamento?** Lendo apenas o nome, um dev entende o que está sendo testado?
- [ ] **Testa um comportamento por vez?** Se falhar, fica óbvio qual comportamento quebrou?
- [ ] **Sem lógica de controle?** (if, for, while dentro do teste — sinal de teste complexo demais)
- [ ] **Setup mínimo?** Cria apenas o que é necessário para o teste em questão?
- [ ] **Sem dependências entre testes?** Cada teste funciona de forma independente?

### Fase 5 — Cobertura Estratégica

Não chase 100% de cobertura cegamente. Foque onde o risco é maior:

**Alta cobertura necessária:**
- Lógica de negócio (cálculos, regras, validações)
- Código de autenticação e autorização
- Processamento de pagamentos e dados financeiros
- Transformações de dados críticas

**Cobertura moderada:**
- Controllers/handlers (testar integração, não cada linha)
- Código de infraestrutura bem-testado indiretamente

**Cobertura baixa aceitável:**
- Glue code e boilerplate
- Geração de UI simples
- Configuração

## Templates por Contexto

### Teste de Repositório (banco de dados)
```
// Usa banco real em memória ou test container
// Testa Create, Read, Update, Delete
// Testa queries específicas com dados de borda
// Garante que transações funcionam corretamente
```

### Teste de Caso de Uso / Service
```
// Stubs para repositórios e serviços externos
// Testa a lógica de orquestração
// Testa chamadas a serviços externos (verifica que foram chamados com params corretos)
// Testa todos os caminhos de erro
```

### Teste de API Endpoint
```
// Usa HTTP client real contra servidor em memória
// Testa request/response contract
// Testa autenticação e autorização (401, 403)
// Testa validação de input (400)
// Testa happy path (200/201)
```

### Teste de Componente Frontend
```
// Renderiza o componente com dados de exemplo
// Testa que exibe o conteúdo correto
// Testa interações do usuário (click, input)
// Testa estados de loading e erro
// Não testa detalhes de implementação (estado interno)
```

## Roteamento

- Cobertura suficiente → `/refactor` seguro agora
- Bug encontrado sem teste → `/diagnose` depois de escrever o teste reproduzível
- Feature nova → `/implement` com TDD (os testes vêm antes)

## Invocação

Use `/write-tests` para iniciar. Forneça o arquivo ou função a testar,
ou descreva o comportamento que precisa de cobertura.
