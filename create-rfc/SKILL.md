# create-rfc

Rascunha um Request for Comments (RFC) para mudanças significativas que precisam de alinhamento com múltiplos stakeholders antes de serem implementadas. Estrutura o contexto, a proposta e as perguntas abertas para facilitar uma discussão produtiva.

## Princípio Central

**RFC é para alinhar, não para convencer.** Um RFC bem escrito apresenta o problema objetivamente, explora alternativas honestamente e define claramente quais perguntas precisam de resposta. Não é um documento de venda — é um convite para colaboração.

## Quando Usar

- Mudança que afeta a API pública ou contratos entre serviços
- Mudança de arquitetura que impacta múltiplos times
- Introdução de nova dependência significativa (framework, banco, serviço externo)
- Mudança em processo de desenvolvimento (CI/CD, branching strategy, padrão de código)
- Qualquer coisa que, se errada, custaria caro para desfazer

## Diferença entre RFC e ADR

| RFC | ADR |
|-----|-----|
| Antes da decisão | Depois da decisão |
| Pede feedback | Documenta o raciocínio |
| Tem prazo para comentários | É imutável |
| Pode ser rejeitado | Registra o que foi decidido |

Um RFC bem-sucedido frequentemente resulta em um ADR.

## Processo

### Fase 1 — Definir o Escopo

Antes de escrever:

1. **Qual mudança você está propondo?** (em uma frase)
2. **Por que agora?** (qual problema está sendo resolvido)
3. **Quem precisa estar alinhado?** (times, pessoas-chave, stakeholders)
4. **Qual é o prazo para decisão?** (RFC sem prazo não tem urgência)
5. **Há um caminho de não fazer nada?** (qual o custo de manter o status quo)

### Fase 2 — Pesquisar Alternativas

Um RFC que apresenta apenas uma opção é um comunicado, não um RFC. Pelo menos duas alternativas precisam ser exploradas honestamente, incluindo "não fazer nada".

### Fase 3 — Produzir o RFC

Salve em `.specs/rfcs/RFC-[NNN]-[titulo-kebab-case].md`:

```markdown
# RFC-[NNN]: [Título]

**Data:** [data de criação]
**Autor(es):** [quem escreveu]
**Status:** Aberto para Comentários | Aceito | Rejeitado | Supercedido
**Prazo para comentários:** [data]
**Decisores:** [quem tem a palavra final]

---

## Resumo

[2-3 frases: o que está sendo proposto e por quê. Deve ser suficiente para
alguém decidir se precisa ler o documento completo.]

## Motivação

[Descreva o problema que esta mudança resolve. Seja específico:
- Qual é a dor atual?
- Com que frequência ocorre?
- Quem é afetado?
- Qual é o custo de não resolver?

Não mencione a solução ainda. Apenas o problema.]

## Situação Atual

[Descreva como as coisas funcionam hoje. Diagramas, exemplos de código ou
fluxos são bem-vindos. Um leitor que não conhece o sistema deve conseguir
entender o status quo.]

## Proposta Detalhada

[Descreva a mudança proposta em detalhes suficientes para avaliar:
- O que vai mudar?
- Como vai funcionar após a mudança?
- Quais são os passos de implementação?
- Há uma estratégia de migração?]

### Exemplo / Diagrama

[Se aplicável: exemplo de código, fluxo, ou diagrama que ilustra a proposta]

## Alternativas Consideradas

### Alternativa 1: [Nome da proposta principal — repita aqui para comparação]

**Como funciona:** [resumo]
**Prós:** [lista]
**Contras:** [lista]

### Alternativa 2: [Nome]

**Como funciona:** [resumo]
**Prós:** [lista]
**Contras:** [lista]

### Alternativa 3: Não fazer nada (manter status quo)

**Como funciona:** Manter o sistema como está.
**Prós:** [o que ganharíamos em não mudar]
**Contras:** [o custo de não mudar]

## Impacto

### Quem é Afetado

| Stakeholder | Como é afetado | Ação necessária |
|-------------|----------------|-----------------|
| [time/pessoa] | [impacto] | [o que precisam fazer] |

### Breaking Changes

[Liste mudanças que quebram compatibilidade com sistemas ou clientes existentes.
Se não houver: "Nenhuma breaking change."]

### Plano de Migração

[Se houver dados ou sistemas a migrar: como será feito?
Qual a janela de tempo? Como garantir backward compatibility durante a transição?]

### Riscos

| Risco | Probabilidade | Impacto | Mitigação |
|-------|---------------|---------|-----------|
| [risco] | Alta/Média/Baixa | Alto/Médio/Baixo | [como mitigar] |

## Perguntas em Aberto

[Liste explicitamente as perguntas que este RFC precisa que o time responda.
Estas são as questões que motivam o pedido de feedback.]

1. **[Pergunta]:** [Contexto da pergunta. Por que isso importa para a decisão?]

2. **[Pergunta]:** [Contexto]

3. **[Pergunta]:** [Contexto]

## Critérios de Aceitação do RFC

Este RFC será considerado aceito quando:
- [ ] [critério específico — ex: "time de plataforma aprovou o plano de migração"]
- [ ] [critério específico — ex: "SLA de indisponibilidade durante migração < 5min"]
- [ ] [critério específico]

## Feedback Recebido

[Esta seção é preenchida durante o período de comentários]

| Data | Autor | Ponto levantado | Status |
|------|-------|-----------------|--------|
| | | | Aberto/Resolvido |

## Decisão Final

[Preenchida pelo decisor ao fechar o RFC]

**Decisão:** Aceito / Rejeitado / Aceito com modificações

**Justificativa:** [por quê esta decisão]

**Modificações em relação à proposta original:** [se houver]

**Próximos passos:** [quem faz o quê, até quando]

**ADR gerado:** [ADR-NNN se houver]
```

### Fase 4 — Distribuição e Acompanhamento

1. Compartilhe o RFC com os stakeholders identificados
2. Defina um canal claro para feedback (PR comments, issue, meeting)
3. Acompanhe as perguntas em aberto
4. Atualize a seção "Feedback Recebido" conforme os comentários chegam
5. Ao fechar: preencha "Decisão Final" e crie o ADR correspondente

## Dicas

**Seja específico nas perguntas em aberto:**
"O que vocês acham?" não gera feedback útil.
"Qual time pode garantir o SLA de rollback < 15 min?" gera ação.

**Reconheça as desvantagens da sua própria proposta:**
Um RFC que só vê vantagens parece tendencioso. Identifique os trade-offs honestamente — demonstra maturidade técnica e cria mais confiança no processo.

**Inclua um prazo:**
RFC sem prazo para comentários cria limbo. Defina uma data razoável (1-2 semanas para a maioria dos casos).

## Roteamento

- Após aprovação → `/create-adr` para documentar a decisão
- Aprovação com design técnico necessário → `/create-technical-design`

## Invocação

Use `/create-rfc` para iniciar. Descreva a mudança proposta e quem são os
stakeholders afetados.
