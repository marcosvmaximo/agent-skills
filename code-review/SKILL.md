# code-review

Revisa código com foco estruturado em quatro dimensões: segurança, corretude, performance e manutenibilidade. Produz um relatório com findings classificados por severidade e propostas de fix acionáveis.

## Princípio Central

**Específico, acionável, priorizado.** Cada finding tem: localização exata, severidade, descrição do problema e proposta de correção. Sem comentários vagos como "esse código poderia ser melhor".

## Quatro Dimensões de Revisão

### 1. Segurança (revise sempre)

| Categoria | O que verificar |
|-----------|----------------|
| Injection | SQL injection, command injection, LDAP injection, template injection |
| XSS | Output não sanitizado em HTML/JS, CSP ausente |
| Autenticação | Tokens hardcoded, ausência de expiração, armazenamento inseguro |
| Autorização | Verificação de permissão ausente, IDOR (Insecure Direct Object Reference) |
| Dados sensíveis | Senhas/secrets em logs ou respostas de API, dados pessoais sem criptografia |
| Dependências | Bibliotecas com CVEs conhecidas, versões desatualizadas críticas |
| Configuração | Debug mode em produção, headers de segurança ausentes, CORS permissivo |

### 2. Corretude

| Categoria | O que verificar |
|-----------|----------------|
| Edge cases | Null/undefined/empty, overflow numérico, divisão por zero |
| Concorrência | Race conditions, deadlocks, operações não atômicas em recursos compartilhados |
| Erros | Exceções silenciadas, error handling inadequado, estado inconsistente após falha |
| Lógica | Off-by-one errors, operadores booleanos incorretos, condições invertidas |
| Contratos | Violação de precondições, postcondições não garantidas |
| Dados | Validação insuficiente de input externo, deserialização insegura |

### 3. Performance

| Categoria | O que verificar |
|-----------|----------------|
| Complexidade | Algoritmos O(n²) ou pior em dados grandes, estruturas inadequadas |
| Banco de dados | N+1 queries, índices faltando, busca em campos sem index |
| Memória | Leaks, alocações desnecessárias em hot paths, caches sem limite |
| I/O | Chamadas síncronas bloqueantes, falta de batch onde possível |
| Network | Payloads grandes, requests desnecessários, ausência de paginação |

### 4. Manutenibilidade

| Categoria | O que verificar |
|-----------|----------------|
| Clareza | Nomes enganosos, lógica complexa sem explicação do porquê |
| Duplicação | Copy-paste, lógica repetida que poderia ser abstraída |
| Acoplamento | Dependências hard-coded, violação de SRP, God classes/functions |
| Testabilidade | Código difícil de testar (side effects escondidos, globals) |
| Convenções | Inconsistência com o restante do codebase |

## Níveis de Severidade

```
🔴 CRÍTICO — Bloqueia o merge imediatamente
   Exemplos: vulnerability de segurança explorável, bug que quebra funcionalidade core,
             dados corrompidos, perda de dados possível

🟠 ALTO — Deve ser resolvido antes do merge
   Exemplos: edge case não tratado que causará erro em produção, performance
             claramente inadequada para o volume esperado, lógica incorreta

🟡 MÉDIO — Deve ser resolvido na sprint atual ou na próxima
   Exemplos: código confuso que vai dificultar manutenção, validação faltando
             em input interno, test coverage insuficiente para código crítico

🟢 BAIXO — Melhoria opcional (não bloqueia merge)
   Exemplos: nome de variável melhor, extração de helper, comentário desnecessário,
             pequena inconsistência de estilo
```

## Processo

### Passo 1 — Entenda o objetivo

Antes de revisar código, entenda:
- O que essa mudança faz? (feature, fix, refactor)
- Quais são os critérios de aceite?
- Qual é o contexto de uso? (frequência, volume de dados, usuários)

### Passo 2 — Leia por passagem

**Primeira passagem** (estrutura): leia os arquivos modificados sem focar em detalhes. Entenda o que mudou e o fluxo geral.

**Segunda passagem** (segurança e corretude): revise linha a linha nas dimensões 1 e 2.

**Terceira passagem** (qualidade): revise nas dimensões 3 e 4.

### Passo 3 — Produza o relatório

Salve em `.specs/reviews/review-[slug].md` ou exiba diretamente se não houver artefatos:

```markdown
# Code Review: [Nome da Feature/PR]

**Data:** [data]
**Revisor:** Claude
**Arquivos revisados:** [lista]
**Commits:** [range ou hash]

## Resumo Executivo

[2-3 frases: o que foi feito, qualidade geral, ponto mais crítico se houver]

**Aprovação:** ✅ Aprovado | ⚠️ Aprovado com ressalvas | ❌ Solicitar mudanças

## Findings

### 🔴 CRÍTICO

#### [Título do problema]
**Arquivo:** `[arquivo:linha]`
**Descrição:** [o que está errado e por que é um problema]
**Proposta de fix:**
```[linguagem]
// Código atual (problema)
[código]

// Código proposto (fix)
[código]
```

---

### 🟠 ALTO

[mesmo formato]

### 🟡 MÉDIO

[mesmo formato]

### 🟢 BAIXO

[mesmo formato — pode ser mais conciso]

## Pontos Positivos

- [o que foi bem feito — seja específico]
- [padrão adotado corretamente]

## Checklist

- [ ] Segurança: sem vulnerabilidades conhecidas
- [ ] Corretude: edge cases cobertos
- [ ] Testes: coverage adequada para o risco do código
- [ ] Performance: adequada para o volume esperado
- [ ] Documentação: mudanças de API documentadas
```

## Modos de Revisão

### Modo Rápido (PR pequeno, baixo risco)
Foque apenas em: segurança crítica, bugs de corretude, e convenções da equipe.
Ignore: style, nomes, pequenas melhorias.

### Modo Completo (PR grande, área crítica)
Todas as quatro dimensões, com checklist completo.

### Modo Segurança (código de auth, pagamentos, dados sensíveis)
Prioridade máxima em dimensão 1. Cada linha de código que toca auth/payments precisa de justificativa.

## Roteamento

- Findings de bugs → `/diagnose` para cada um
- Refactors recomendados → `/refactor`
- Concerns de arquitetura → `/create-adr`

## Invocação

Use `/code-review` para iniciar. Forneça os arquivos, diff ou PR a revisar.
Opcionalmente, especifique o foco: `--security`, `--performance`, `--quick`.
