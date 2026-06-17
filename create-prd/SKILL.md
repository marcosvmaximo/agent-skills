# create-prd

Gera Documentos de Requisitos de Produto (PRD) estruturados que servem como fonte única de verdade para uma feature, do problema à validação. Produz um artefato que o `/create-technical-design` e o `/implement` podem usar diretamente.

## Princípio Central

**Problema antes de solução.** Um bom PRD define QUAL problema resolve e COMO sabemos que resolvemos, antes de descrever O QUE construir. Specs que começam pela solução ignoram alternativas melhores e produzem software que não resolve o problema real.

## Quando Usar

- Início de uma nova feature com alguma complexidade
- Quando há múltiplos stakeholders com visões diferentes
- Quando a feature vai levar mais de 1 sprint para implementar
- Quando precisa de alinhamento antes de investir em design técnico

## Processo

### Fase 1 — Intake

Entreviste o usuário para entender o problema. **Uma pergunta por vez:**

1. **Qual problema você está resolvendo?** (para o usuário final, não para a empresa)
2. **Para quem?** (qual segmento de usuário, qual persona)
3. **Como você sabe que esse é um problema real?** (dados, feedback, evidências)
4. **O que acontece hoje sem essa feature?** (workaround atual)
5. **Qual o impacto esperado?** (métrica que vai mover)
6. **Quais são os limites do escopo?** (o que definitivamente NÃO é parte disso)
7. **Há dependências técnicas conhecidas?** (integração com sistema X, migração de dados, etc.)
8. **Qual o prazo ou urgência?** (se houver)

### Fase 2 — Explorar e Validar

Antes de escrever o PRD:

- Leia tickets/issues relacionados se disponíveis
- Verifique se há decisões de arquitetura (ADRs) que afetam esta feature
- Identifique features similares já existentes no produto (evite inconsistência)
- Confirme com o usuário se há restrições técnicas já conhecidas

### Fase 3 — Produzir o PRD

Salve em `.specs/[feature-slug]/PRODUCT-REQUIREMENTS.md`:

```markdown
# PRD: [Nome da Feature]

**Data:** [data]
**Autor:** [quem solicitou]
**Status:** Rascunho | Em Revisão | Aprovado
**Última atualização:** [data]

## Problema

**Quem sofre o problema:** [persona ou segmento de usuário]
**Qual o problema:** [descrição precisa do problema, não da solução]
**Evidências:** [dados, feedbacks, tickets, frequência]
**Impacto atual (sem a feature):** [o que o usuário faz hoje? qual o custo?]

## Objetivo

**O que estamos construindo:** [uma frase clara]
**Por que agora:** [urgência ou oportunidade]
**O que NÃO estamos fazendo:** [limites explícitos de escopo]

## Métricas de Sucesso

| Métrica | Baseline | Meta | Prazo |
|---------|----------|------|-------|
| [métrica] | [valor atual] | [valor alvo] | [quando medir] |

**Como mediremos:** [método de coleta de dados]

## Usuários e Personas

**Persona primária:** [nome/descrição]
- Contexto de uso: [quando e onde usa]
- Nível técnico: [leigo / intermediário / avançado]
- Objetivo principal: [o que quer realizar]

**Personas secundárias (se houver):** [quem mais é afetado]

## Requisitos Funcionais

### Fluxo Principal

Descrição step-by-step do fluxo que o usuário mais vai usar:

1. [ação do usuário]
2. [resposta do sistema]
3. [próxima ação]
...

### Critérios de Aceite

Formato: "Dado [contexto], quando [ação], então [resultado esperado]"

**RF-01: [nome]**
- Dado que [contexto]
- Quando [ação]
- Então [resultado]
- E [resultado adicional se necessário]

**RF-02: [nome]**
...

### Fluxos Alternativos

**Cenário de erro mais comum:**
- [o que acontece e como o sistema responde]

**Edge cases relevantes:**
- [caso especial e comportamento esperado]

## Requisitos Não Funcionais

| Categoria | Requisito |
|-----------|-----------|
| Performance | [tempo de resposta esperado, throughput] |
| Segurança | [nível de autenticação, dados sensíveis] |
| Disponibilidade | [uptime, comportamento offline] |
| Acessibilidade | [WCAG level, leitores de tela] |
| Internacionalização | [idiomas, fusos horários, moedas] |

## Fora do Escopo (Explicitamente)

- [item que parece relacionado mas não é parte desta feature]
- [melhoria futura que pode ser confundida com o escopo atual]

## Dependências

| Dependência | Tipo | Status | Owner |
|-------------|------|--------|-------|
| [sistema/time/feature] | Técnica / Produto / Negócio | Confirmada / Pendente | [quem] |

## Perguntas em Aberto

| # | Pergunta | Impacto | Responsável | Prazo |
|---|----------|---------|-------------|-------|
| 1 | [pergunta] | [impacto se não resolvida] | [quem decide] | [quando] |

## Histórico de Revisões

| Data | Versão | Mudança | Autor |
|------|--------|---------|-------|
| [data] | 1.0 | Versão inicial | [autor] |
```

### Fase 4 — Validação do PRD

Antes de considerar o PRD pronto, verifique:

- [ ] Cada critério de aceite é testável? (resposta "sim/não" clara)
- [ ] Alguém que não conhece o problema consegue entender lendo sozinho?
- [ ] Os limites de escopo estão explícitos?
- [ ] As métricas de sucesso são mensuráveis?
- [ ] As perguntas em aberto têm owner e prazo?
- [ ] Há conflitos entre requisitos?

### Fase 5 — Roteamento

Com o PRD aprovado:

- Feature simples (1-2 devs, < 1 sprint) → `/create-implementation-plan` diretamente
- Feature complexa (múltiplos módulos, decisões arquiteturais) → `/create-technical-design` primeiro
- Mudança que afeta outros times → `/create-rfc` para alinhamento

## Dicas para PRDs Melhores

**Escreva critérios de aceite antes dos requisitos:** Se você não consegue escrever os testes de aceite, você não entendeu o requisito bem o suficiente.

**"O que NÃO é" é tão importante quanto "O que é":** Limites de escopo explícitos evitam scope creep durante a implementação.

**Métricas de sucesso definem se o trabalho valeu a pena:** Sem elas, você nunca sabe se resolveu o problema ou apenas construiu o que foi pedido.

**Evite soluções técnicas no PRD:** Se o PRD menciona "usar Redis para cache" ou "adicionar uma tabela X", você está no design técnico, não nos requisitos.

## Invocação

Use `/create-prd` para iniciar. Descreva a feature ou problema em poucas palavras
e o skill conduzirá o processo de detalhamento.
