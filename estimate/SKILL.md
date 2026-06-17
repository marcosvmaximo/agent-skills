# estimate

Estima esforço, complexidade e risco de tarefas de desenvolvimento de forma estruturada. Produz estimativas com justificativa e faixas de confiança — não números mágicos sem contexto.

## Princípio Central

**Estimativa é comunicação de incerteza, não previsão.** Uma estimativa honesta inclui o que é conhecido, o que é incerto e quais suposições foram feitas. "3 dias" sem contexto é inútil. "3-5 dias, assumindo que a integração com X já está funcionando e não há mudanças de schema" é útil.

## Quando Usar

- Planejamento de sprint ou release
- Discussão de priorização com produto
- Quando stakeholders pedem "quanto tempo leva?"
- Antes de decompor uma feature em tarefas

## Processo

### Fase 1 — Entender o Escopo

Antes de estimar, confirme que você entende:

1. **O que precisa ser construído?** (seja específico — vague scope → vague estimate)
2. **O que está incluído?** (frontend, backend, testes, docs, deploy?)
3. **O que não está incluído?** (limites de escopo explícitos)
4. **Quais são as dependências?** (o que precisa existir antes?)
5. **Qual é a definição de "pronto"?** (code review? testes? staging?)

### Fase 2 — Decomposição

Quebre a tarefa em subtarefas estimáveis:

```
Feature: Autenticação com Google OAuth

Subtarefas:
1. Configurar Google OAuth credentials e environment variables (1h)
2. Instalar e configurar biblioteca OAuth (1-2h)
3. Criar endpoint de callback e exchange de tokens (2-3h)
4. Integrar com sistema de usuários existente (criar ou vincular conta) (3-4h)
5. Frontend: botão "Login com Google" e fluxo de redirect (2-3h)
6. Testes unitários (2-3h)
7. Testes de integração / manual testing (2-3h)
8. Code review e ajustes (1-2h)
─────────────────────────────────────────
Total: 14-21h = 2-3 dias de dev
```

### Fase 3 — Avaliar Fatores de Risco

Para cada subtarefa, avalie:

| Fator | Baixo | Médio | Alto |
|-------|-------|-------|------|
| **Familiaridade** | Já fiz antes | Já vi, nunca fiz | Novo para mim |
| **Clareza** | Requisito claro | Algumas dúvidas | Muita ambiguidade |
| **Dependências** | Zero dependências | Depende de algo estável | Depende de algo incerto |
| **Complexidade** | Straightforward | Algumas partes complexas | Altamente complexo |

Cada "Alto" adiciona 30-50% à estimativa base.

### Fase 4 — Estimar com Faixas

Use faixas em vez de pontos:

**Método das três estimativas:**
```
Otimista (O): tudo corre bem, sem surpresas
Realista (R): condições normais, algumas pequenas surpresas
Pessimista (P): várias surpresas, dependências causam atraso

Estimativa = (O + 4R + P) / 6  ← fórmula PERT
```

**Níveis de confiança:**
```
Alta confiança (±20%): trabalho bem compreendido, sem deps externas, já fiz antes
Média confiança (±50%): algumas incógnitas, deps moderadas
Baixa confiança (±100%): muitas incógnitas, nova tecnologia, deps não testadas
```

### Fase 5 — Produzir a Estimativa

```markdown
# Estimativa: [Nome da Feature/Tarefa]

**Data:** [data]
**Estimador:** [quem estimou]
**Confiança:** Alta / Média / Baixa

## Resumo

**Estimativa:** [X-Y] [horas/dias]
**Complexidade:** Baixa / Média / Alta / Muito Alta
**Risco principal:** [o que mais pode afetar a estimativa]

## Decomposição

| Tarefa | Otimista | Realista | Pessimista | PERT |
|--------|----------|----------|------------|------|
| [tarefa 1] | [O]h | [R]h | [P]h | [PERT]h |
| [tarefa 2] | [O]h | [R]h | [P]h | [PERT]h |
| **Total** | **[O]h** | **[R]h** | **[P]h** | **[PERT]h** |

## Suposições

Esta estimativa assume:
- [ ] [suposição que, se falsa, invalida a estimativa]
- [ ] [dependência que precisa estar pronta antes]
- [ ] [decisão técnica que já foi tomada]

## Fatores de Risco

| Risco | Probabilidade | Impacto na Estimativa |
|-------|---------------|----------------------|
| [risco] | Alta/Média/Baixa | +X horas/dias |

## O que NÃO está incluído

- [item que parece relacionado mas não está no escopo]
- [fase futura]

## Perguntas que Precisam de Resposta

1. [pergunta cuja resposta pode mudar a estimativa significativamente]
2. [decisão técnica pendente]
```

## Guia de Referência por Tipo de Tarefa

| Tipo de Tarefa | Estimativa Típica | Quando vai mais longe |
|----------------|-------------------|----------------------|
| Endpoint CRUD simples | 0.5-1 dia | Validações complexas, auth |
| Feature de produto média | 3-5 dias | Integração externa, migração |
| Feature de produto grande | 1-2 semanas | Múltiplos módulos, novas decisões |
| Bugfix simples | 1-4h | Causa raiz não identificada |
| Bugfix complexo | 1-3 dias | Intermitente, concorrência |
| Refactor de módulo | 2-5 dias | Sem testes, acoplamento alto |
| Integração com API externa | 1-3 dias | API sem boa documentação |
| Migração de dados | 0.5-2 dias | Volume grande, sem downtime |

## Sinais de Que a Estimativa Está Errada

- A tarefa não pode ser decomposta em subtarefas de < 1 dia (muito vaga)
- Mais da metade das subtarefas tem confiança baixa (precisa de spike/POC)
- A estimativa pessimista é > 3x a otimista (muita incerteza — investigue antes)

## Roteamento

- Tarefa muito incerta → `/contextualize` + spike de 1 dia antes de re-estimar
- Tarefa pronta para implementar → `/create-implementation-plan`

## Invocação

Use `/estimate` para iniciar. Descreva a feature ou tarefa a estimar.
