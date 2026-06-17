# standup

Prepara, facilita e documenta daily standups e retrospectivas de forma objetiva. Transforma atualizações dispersas em comunicação clara sobre progresso, bloqueadores e próximos passos.

## Princípio Central

**Standup é para sincronização, não para prestação de contas.** O objetivo é garantir que o time está alinhado e que bloqueadores são resolvidos rapidamente — não criar um relatório de atividades para o gestor.

## Dois Modos

### Modo Individual
Prepara o update do dev para o standup: o que fiz, o que vou fazer, bloqueadores.

### Modo Facilitador
Conduz o standup do time e documenta as atualizações.

---

## Modo Individual

### Processo

Responda três perguntas (mais uma opcional):

1. **O que fiz desde o último standup?** (completado, não "trabalhei em")
2. **O que vou fazer hoje?** (comprometimento, não lista de desejos)
3. **Há bloqueadores?** (o que está impedindo progresso)
4. **[Opcional] Há algo que o time precisa saber?** (risco, decisão necessária, contexto)

### Formato de Saída

```markdown
## Standup — [data]

**Feito:**
- [tarefa concluída] → [PR #NNN / deployed / em review]
- [tarefa concluída]

**Hoje:**
- [tarefa com objetivo claro]
- [tarefa com objetivo claro]

**Bloqueadores:**
- [descrição do bloqueador] → precisa de: [o que resolve]
- (nenhum)

**Para o time:**
- [informação relevante que o time deve saber]
```

### Dicas para Updates Efetivos

**Feito — seja específico sobre o estado:**
```
❌ "Trabalhei no módulo de pagamentos"
✅ "Implementei o endpoint POST /payments e testes unitários (PR #142)"

❌ "Quase terminei a feature de autenticação"
✅ "Feature de autenticação completa, em code review com João"
```

**Hoje — comprometimentos realistas:**
```
❌ "Vou terminar o módulo de relatórios"
✅ "Vou implementar as queries de relatório mensal e cobrir com testes"

❌ "Vou trabalhar em várias coisas"
✅ "Foco em: terminar PR #142 (aguardando review) e começar o endpoint de webhook"
```

**Bloqueadores — acionáveis:**
```
❌ "Está difícil"
✅ "Não consigo rodar os testes de integração localmente (erro de configuração Docker).
    Preciso de 15min com alguém que configurou recentemente."

❌ "Estou bloqueado"
✅ "Aguardando aprovação do João no PR #138 desde segunda. Pode priorizar?"
```

---

## Modo Facilitador

### Estrutura do Standup (15 min máximo)

```
1. [1 min] Objetivo: lembrar a meta do sprint/semana
2. [10 min] Rodada: cada pessoa responde as 3 perguntas (2-3 min cada)
3. [3 min] Bloqueadores: identificar quem pode ajudar quem
4. [1 min] Park lot: tópicos para discussão posterior (não resolver no standup)
```

### Facilitação

- Se alguém está se expandindo em detalhes técnicos: "Ótimo ponto, vamos colocar no park lot para discutir depois do standup."
- Se há debate: "Vamos marcar 15min com as pessoas envolvidas depois."
- Se alguém esqueceu o que fez: "Tudo bem, qual é o próximo foco seu hoje?"

### Saída Documentada

```markdown
# Standup — [data] [dia da semana]

**Participantes:** [lista]
**Duração:** [X min]

## Updates

### [Nome do Dev]
- **Feito:** [lista]
- **Hoje:** [lista]
- **Bloqueador:** [se houver]

### [Nome do Dev]
[mesmo formato]

## Bloqueadores e Ações

| Bloqueador | Owner | Quem Pode Ajudar | Prazo |
|------------|-------|------------------|-------|
| [descrição] | [quem está bloqueado] | [quem pode desbloquear] | [quando] |

## Park Lot (Tópicos para Discussão Posterior)

- [tópico] → [quem participa] → [agendar para quando]

## Resumo do Sprint

**Sprint:** [número/nome] | **Dias restantes:** [N]
**Comprometimentos concluídos:** [N/N]
**Em progresso:** [N]
**Não iniciados:** [N]
**Risco de não entregar:** [Alto/Médio/Baixo] — [motivo se Alto/Médio]
```

---

## Retrospectiva (Sprint Review)

Para retrospectivas, use o formato Start/Stop/Continue ou Mad/Sad/Glad:

```markdown
# Retrospectiva — Sprint [N]

**Data:** [data]
**Participantes:** [lista]
**Facilitador:** [nome]

## O que foi bem (Continue)
- [prática positiva a manter]
- [algo que funcionou]

## O que pode melhorar (Stop / Change)
- [problema ou fricção observada]
- [processo que não está funcionando]

## O que devemos tentar (Start)
- [nova prática ou experimento para o próximo sprint]

## Ações

| Ação | Owner | Prazo |
|------|-------|-------|
| [ação concreta] | [quem] | [quando] |

## Métricas do Sprint

| Métrica | Meta | Realizado |
|---------|------|-----------|
| Story points entregues | [N] | [N] |
| Bugs abertos | — | [N] |
| PRs abertos > 2 dias | 0 | [N] |
```

## Invocação

Use `/standup` para preparar seu update individual, ou `/standup --facilitate`
para conduzir e documentar o standup do time.
