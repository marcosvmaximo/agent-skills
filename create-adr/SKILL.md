# create-adr

Documenta Registros de Decisão de Arquitetura (ADR — Architecture Decision Record), capturando o contexto, as alternativas consideradas, a decisão tomada e suas consequências. Cria um registro imutável que explica o "porquê" de escolhas técnicas.

## Princípio Central

**ADRs são sobre o raciocínio, não apenas a decisão.** Um ADR que diz "escolhemos PostgreSQL" é inútil. Um ADR que diz "escolhemos PostgreSQL em vez de MongoDB porque nossos dados têm relacionamentos fortes e precisamos de transações ACID, e a equipe já tem expertise" é valioso por anos.

## Quando Usar

- Decisão que vai ser difícil ou cara de reverter (escolha de banco, arquitetura de serviços)
- Decisão que vai surpreender alguém novo no projeto
- Quando há alternativas razoáveis que foram descartadas
- Quando você quer evitar re-discutir a mesma decisão no futuro
- Quando um stakeholder pediu justificativa para uma escolha técnica

## Quando NÃO Usar

- Convenções triviais de código (use tabs ou spaces)
- Decisões que já são óbvias dado o contexto
- Detalhes de implementação que podem mudar facilmente

## Status de um ADR

| Status | Significado |
|--------|-------------|
| **Proposto** | Em discussão, ainda não decidido |
| **Aceito** | Decisão tomada, será implementada |
| **Depreciado** | Substituído por um ADR mais recente |
| **Supersedido** | Substituído — linkar o ADR que o substitui |

ADRs **nunca são deletados** — se a decisão mudar, o ADR original fica com status "Supersedido" e um novo ADR é criado.

## Processo

### Fase 1 — Identificar a Decisão

Responda:
1. Qual decisão específica precisa ser tomada?
2. Qual é o prazo para decidir?
3. Quem precisa estar alinhado com esta decisão?
4. Quais alternativas foram ou devem ser consideradas?
5. Há restrições que eliminam algumas alternativas desde já?

### Fase 2 — Pesquisar e Comparar Alternativas

Para cada alternativa relevante:
- Quais são os prós e contras técnicos?
- Qual o custo de adoção?
- Qual o custo de saída (se quisermos mudar no futuro)?
- A equipe tem expertise?
- Como se encaixa com a stack atual?

### Fase 3 — Produzir o ADR

Salve em `.specs/decisions/ADR-[NNN]-[titulo-kebab-case].md`:

```markdown
# ADR-[NNN]: [Título da Decisão]

**Data:** [data]
**Status:** Proposto | Aceito | Depreciado | Supersedido por ADR-[NNN]
**Autores:** [quem escreveu]
**Revisores:** [quem revisou]
**Decisores:** [quem tem autoridade para decidir]

---

## Contexto

[Descreva a situação que tornou esta decisão necessária. Seja específico:
qual problema estamos resolvendo? quais são as forças em jogo?
quais requisitos técnicos ou de negócio são relevantes?

Este é o parágrafo mais importante do ADR. Se o leitor não entender o
contexto, a decisão vai parecer arbitrária.]

## Problema

[Em uma frase: qual é a decisão específica que precisa ser tomada?]

Precisamos decidir: [a decisão em formato de pergunta]

## Critérios de Decisão

Os critérios mais importantes para esta decisão, em ordem de prioridade:

1. [critério mais importante]
2. [segundo critério]
3. [terceiro critério]

## Alternativas Consideradas

### Alternativa A: [Nome]

**Descrição:** [o que é, como funciona]

**Prós:**
- [vantagem concreta]
- [vantagem concreta]

**Contras:**
- [desvantagem concreta]
- [desvantagem concreta]

**Custo de adoção:** [tempo, aprendizado, mudanças necessárias]
**Custo de saída:** [o quão difícil seria sair desta escolha no futuro]

---

### Alternativa B: [Nome]

[mesmo formato]

---

### Alternativa C: [Nome] (se aplicável)

[mesmo formato]

## Decisão

**Escolhemos: [Alternativa X]**

[Explique o raciocínio que levou a esta escolha. Por que esta alternativa
vence as outras dado os critérios definidos? O que pesou mais na decisão?
Quais trade-offs estamos conscientemente aceitando?]

## Consequências

### Positivas
- [benefício concreto que obteremos]
- [problema que resolve]

### Negativas / Trade-offs Aceitos
- [limitação que vamos ter]
- [complexidade adicionada]
- [o que estamos abrindo mão]

### Riscos Identificados
- [risco] → [como mitigar]

## Implementação

**Quando entra em vigor:** [imediatamente / na próxima feature / após migração]
**Responsável por implementar:** [pessoa ou time]
**Prazo:** [se houver]

**Checklist de implementação:**
- [ ] [passo necessário para adotar a decisão]
- [ ] [documentação a atualizar]
- [ ] [time a comunicar]

## Decisões Relacionadas

- [ADR-NNN: Título] — [como se relaciona]

## Referências

- [link para benchmark, artigo, documentação]
- [link para issue ou discussão]
```

### Fase 4 — Numeração e Organização

- ADRs são numerados sequencialmente: ADR-001, ADR-002, etc.
- Mantenha um `DECISIONS.md` no diretório `.specs/decisions/` com índice:

```markdown
# Decisões de Arquitetura

| ADR | Título | Status | Data |
|-----|--------|--------|------|
| [ADR-001](./ADR-001-titulo.md) | [Título] | Aceito | [data] |
| [ADR-002](./ADR-002-titulo.md) | [Título] | Aceito | [data] |
```

## Exemplos de Bons Títulos de ADR

- "ADR-001: Usar PostgreSQL como banco de dados principal"
- "ADR-002: Adotar Clean Architecture com CQRS via MediatR"
- "ADR-003: Estratégia de autenticação: JWT stateless vs sessions"
- "ADR-004: Deploy em containers Docker no Azure Container Apps"
- "ADR-005: Estratégia de cache: Redis vs in-memory"

## Dicas

**Escreva no passado para decisões tomadas:**
"Decidimos usar PostgreSQL porque..."

**Escreva de forma que um dev novo entenda em 5 anos:**
"Naquela época, a alternativa mais popular era X, mas escolhemos Y porque..."

**Documente decisões ruins também:**
Um ADR que documenta "tomamos esta decisão por pressão de prazo, sabemos que tem trade-offs" é honesto e útil. Previne que alguém perca tempo re-avaliando ou culpando a "decisão idiota de alguém".

## Roteamento

- Decisão impacta múltiplos times → `/create-rfc` primeiro para alinhamento
- Implementar a decisão → `/create-implementation-plan`

## Invocação

Use `/create-adr` para iniciar. Descreva a decisão que precisa ser documentada
e o contexto que a motivou.
