# implement

Implementa tarefas de código — features, fixes ou melhorias — de forma estruturada, com TDD e ciclo de validação explícito. Funciona a partir de artefatos de especificação ou diretamente a partir de uma descrição da tarefa.

## Princípio Central

**Uma fase por invocação.** Nunca implemente múltiplas fases simultaneamente. Ao terminar uma fase, faça commit, atualize o estado e aguarde confirmação para continuar.

## Dois Modos de Operação

### Modo Feature
Executa contra artefatos em `.specs/[feature-slug]/`:
- `IMPLEMENTATION-PLAN.md` (fonte primária)
- `TECHNICAL-DESIGN.md` (arquitetura e contratos)
- `PRODUCT-REQUIREMENTS.md` (critérios de aceite)

Quando artefatos não existem, inicie pelo `/contextualize` para reunir o contexto necessário, depois use `/create-implementation-plan` para estruturar o trabalho.

### Modo Fix
Executa contra relatório de diagnóstico em `.specs/bugs/[bug-name].md` gerado pelo `/diagnose`.
Ao concluir, atualiza o status do relatório para "Resolvido".

## Roteamento

Antes de implementar, verifique:
- Sem requisitos claros → `/create-prd`
- Sem design técnico → `/create-technical-design`
- Sem plano de fases → `/create-implementation-plan`
- Investigando um bug → `/diagnose`
- Precisa entender o codebase primeiro → `/contextualize`

## Processo (4 Etapas)

### Etapa 1 — Contexto e Estado

1. Leia os artefatos seletivamente — extraia apenas o que é relevante para a **fase atual**
2. Crie ou atualize `.specs/[slug]/IMPLEMENTATION-STATE.md`:

```markdown
# Estado de Implementação: [Feature]

**Última atualização:** [data/hora]
**Branch:** [nome da branch]

## Fases

| Fase | Status | Tarefas Completas | Observações |
|------|--------|------------------|-------------|
| Fase 1 | Em Progresso | 3/9 | |
| Fase 2 | Pendente | 0/6 | Depende de Fase 1 |

## Decisões Tomadas

| Tarefa | Decisão | Justificativa |
|--------|---------|---------------|
| [tarefa] | [decisão] | [por quê] |

## Ambiguidades e Bloqueadores

| # | Descrição | Impacto | Status |
|---|-----------|---------|--------|
| 1 | [ambiguidade] | [impacto] | Aberto/Resolvido |
```

3. Identifique exatamente quais tarefas da fase atual estão pendentes

### Etapa 2 — Ciclo Red-Green-Refactor

Para cada tarefa da fase, execute estritamente:

**Red (Teste Falhando):**
- Escreva um teste para **um comportamento** antes de qualquer código de produção
- O teste deve falhar e compilar/executar sem erros de sintaxe
- Nenhum código de produção antes do Red estar estabelecido

**Green (Mínimo para Passar):**
- Escreva o mínimo de código para o teste passar
- Não antecipe requisitos futuros
- Não adicione abstrações não exigidas pelo teste atual

**Refactor (Melhore com Testes Verdes):**
- Elimine duplicação
- Melhore nomes e estrutura
- Todos os testes devem permanecer verdes após cada refactor

#### Convenções Universais

**Nomenclatura de teste:**
```
[Método]_[Cenário]_[ResultadoEsperado]
// Exemplos:
GetById_WhenUserNotFound_ReturnsNotFound
ProcessPayment_WithInsufficientBalance_ThrowsDomainException
ValidateEmail_WithInvalidFormat_ReturnsFalse
```

**Estrutura do teste (AAA):**
```
// Arrange — setup do estado inicial
// Act — execução do que está sendo testado
// Assert — verificação do resultado
// (sem comentários explícitos se os nomes já descrevem)
```

**Onde escrever testes:**
- Unitários: ao lado do arquivo testado ou em `tests/unit/`
- Integração: em `tests/integration/`
- E2E: em `tests/e2e/` ou `cypress/`

### Etapa 3 — Validação

Execute a suite completa antes de declarar a fase concluída:

```bash
# Execute os testes da fase
[comando de test do projeto]

# Verifique lint/tipos
[comando de lint/typecheck do projeto]

# Build deve estar limpo
[comando de build do projeto]
```

Checklist de validação:
- [ ] Todos os testes da fase passam
- [ ] Nenhum teste existente foi quebrado
- [ ] Lint e type checking sem erros
- [ ] Cada critério de aceite da fase tem pelo menos um teste correspondente
- [ ] Nenhum segredo ou dado sensível hardcoded
- [ ] Sem dependências circulares introduzidas
- [ ] Imports desnecessários removidos

### Etapa 4 — Commit e Resumo

**Convenção de commit (Conventional Commits):**
```
feat(escopo): descrição curta em inglês

feat(auth): add JWT refresh token rotation
fix(payments): correct partial payment balance calculation
refactor(users): extract email validation to domain service
test(orders): add integration tests for order cancellation
```

**Ao concluir a fase:**
1. Marque todas as tarefas da fase como completas no `IMPLEMENTATION-STATE.md`
2. Liste decisões tomadas e suas justificativas
3. Liste ambiguidades encontradas e como foram resolvidas
4. Faça commit com mensagem clara seguindo a convenção do projeto
5. Informe o usuário que a fase está completa e **pergunte se deve continuar para a próxima**

**Nunca continue para a próxima fase sem confirmação explícita do usuário.**

## Bloqueadores

Pare a implementação imediatamente se:
- Um teste não pode ser feito passar sem violar a arquitetura
- Requisito contraditório nos artefatos
- Dependência externa ausente ou quebrada
- Ambiguidade que impede escolher a implementação correta

Para cada bloqueador: documente no `IMPLEMENTATION-STATE.md` e informe o usuário com:
1. Descrição precisa do bloqueador
2. O que foi tentado
3. O que o usuário precisa decidir ou fornecer

## Diretrizes de Contexto

**Leia seletivamente:**
- Extraia apenas o que é necessário para a tarefa atual
- Prefira ler interfaces/contratos antes de implementações
- Descarte contexto de fases já concluídas

**Não adicione:**
- Funcionalidades não previstas nos artefatos (scope creep)
- Abstrações prematuras ("vai ser útil no futuro")
- Logging excessivo ou comentários óbvios
- Tratamento de erros para cenários impossíveis

## Invocação

Use `/implement` para iniciar. Informe qual feature/fase deseja implementar,
ou deixe o skill ler o estado atual do `IMPLEMENTATION-STATE.md`.
