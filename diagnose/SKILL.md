# diagnose

Diagnostica bugs através de investigação estruturada em seis fases, produzindo um relatório com causa raiz confirmada e proposta de fix. O `/implement` executa o fix após revisão do usuário.

## Princípio Central

**"Você diagnostica, não corrige."** O processo termina com uma proposta de fix salva como artefato. O `/implement` executa após revisão e aprovação do usuário.

**"Feedback loop antes de hipóteses."** Nunca levante hipóteses sem ter um sinal reproduzível. Um loop de 10 segundos bate qualquer raciocínio sem dados.

## Seis Fases

### Fase 1 — Intake

Entreviste o usuário sistematicamente. **Uma pergunta por vez:**

1. Qual o **comportamento esperado**?
2. Qual o **comportamento real** observado?
3. Como **reproduzir** o problema? (passos exatos)
4. Em qual **ambiente** ocorre? (local, staging, produção, específico por usuário/dado?)
5. **Quando começou**? Funcionava antes?
6. Há **mudanças recentes** no código, deploy, configuração ou dados?
7. **Qual a frequência**? Sempre acontece ou é intermitente?
8. Há **logs, stack traces ou mensagens de erro** disponíveis?

Nunca invente respostas que o usuário não forneceu.

### Fase 2 — Construir um Loop de Feedback

**Esta é a habilidade mais importante.** Estabeleça um sinal pass/fail rápido e determinístico antes de qualquer hipótese.

O loop ideal:
- Executa em < 30 segundos
- É determinístico (sempre falha quando o bug existe, sempre passa quando não existe)
- Testa exatamente o comportamento reportado

Exemplos de loops:
```bash
# Teste automatizado que falha
[framework test] --filter "NomeDoTesteFalhando"

# Requisição HTTP que reproduz o bug
curl -X POST http://localhost:PORT/endpoint \
  -H "Content-Type: application/json" \
  -d '{"dado": "que reproduz o bug"}'

# Script de reprodução
node reproduce-bug.js
python reproduce_bug.py

# Query de banco que mostra o dado errado
SELECT * FROM tabela WHERE condicao_do_bug;
```

**Refine o loop continuamente** — se não for determinístico, volte e melhore antes de avançar.

### Fase 3 — Reproduzir

Execute o loop para confirmar:
- A falha corresponde exatamente à descrição do usuário
- O bug reproduz de forma consistente
- O loop distingue claramente o estado "com bug" do "sem bug"

**Não avance para hipóteses sem reprodução confirmada.** Se não conseguir reproduzir:
- Peça mais informações ao usuário
- Tente em ambiente diferente
- Verifique se o dado de teste está correto

### Fase 4 — Hipóteses

Gere 3–5 hipóteses rankeadas por probabilidade. Cada hipótese **precisa** de uma predição testável:

```
H1: [causa suspeita]
Predição: Se [X] é a causa, então [mudar/desativar Y] fará o bug desaparecer.
Evidência a favor: [o que no código/logs/dados aponta para esta hipótese]
Confiança: Alta / Média / Baixa
```

**Exemplos de hipóteses bem formadas:**
```
H1: Cálculo ignora registros com status "pendente"
Predição: Se removermos o filtro por status na query, o total correto aparece.
Evidência: Bug surgiu após adicionar o campo status (commit abc1234)
Confiança: Alta

H2: Cache desatualizado retorna valor antigo
Predição: Se limparmos o cache (ou usarmos cache-bust), o valor correto aparece.
Evidência: Bug não ocorre imediatamente após criar o registro, só depois de alguns minutos
Confiança: Média

H3: Timezone incorreto na conversão de datas
Predição: Se forçarmos UTC na conversão, as datas do filtro se alinham com o banco.
Evidência: Bug reportado apenas por usuários em fuso UTC-3
Confiança: Baixa
```

Hipóteses sem predições são feeling, não diagnóstico.

### Fase 5 — Verificar

- Teste a hipótese de **maior confiança primeiro**
- Mude **uma variável por vez**
- Use o loop de feedback para validar cada mudança
- Se todas as hipóteses forem refutadas: volte à Fase 4 com o que aprendeu
- Se o loop não distingue as hipóteses: refine o loop primeiro

**Registre cada hipótese testada:**
```
H1 — Testada: [o que foi feito]
Resultado: Confirmada / Refutada
Observação: [output observado, o que isso descarta ou confirma]
```

### Fase 6 — Propor e Salvar

**Se causa raiz confirmada:**
Salve o relatório em `.specs/bugs/[bug-name].md` e route para `/implement`.

**Se bloqueado:**
Documente o ponto de bloqueio, o que foi descartado e o que é necessário para avançar.

## Template: Relatório de Bug

```markdown
# Diagnóstico: [Nome do Bug]

**Data:** [data]
**Reportado por:** [usuário/ambiente]
**Status:** Em Diagnóstico | Causa Raiz Identificada | Bloqueado | Resolvido
**Arquivo:** `.specs/bugs/[bug-name].md`

## Descrição

**Comportamento esperado:** [o que deveria acontecer]
**Comportamento real:** [o que acontece]
**Passos para reproduzir:**
1. [passo]
2. [passo]

**Ambiente:** [local / staging / produção / específico por dado]
**Iniciou em:** [quando / após qual mudança]
**Frequência:** [sempre / intermitente / específica condição]

## Loop de Feedback

```bash
# Comando que reproduz o bug de forma determinística
[comando]
```

**Resultado ao executar:** [output observado]
**Reprodução consistente:** Sim / Não

## Hipóteses Testadas

| # | Hipótese | Confiança | Resultado | Observação |
|---|----------|-----------|-----------|------------|
| H1 | [hipótese] | Alta | Confirmada | [observação] |
| H2 | [hipótese] | Média | Refutada | [observação] |

## Causa Raiz

**Localização:** `[arquivo:linha]`
**Descrição:** [explicação precisa da causa raiz]
**Por que acontece:** [mecanismo do bug]

## Proposta de Fix

### Mudanças Necessárias

| Arquivo | Mudança |
|---------|---------|
| `[arquivo]` | [o que mudar e por quê] |

### Teste de Verificação

```
// Teste que deve FALHAR antes do fix e PASSAR depois
[código do teste]
```

### Riscos do Fix

- [risco potencial e como mitigar]

## [Se Bloqueado]

**Ponto de bloqueio:** [onde o diagnóstico parou]
**O que foi descartado:** [hipóteses refutadas]
**O que é necessário:** [informação ou acesso necessário para continuar]
```

## Gotchas Comuns

**Verifique sempre:**
- Tags de debug (`console.log`, `fmt.Println`, `Debug.WriteLine`) adicionadas durante o diagnóstico — **remova-as do relatório final**
- Timezones: dados salvos em UTC, exibidos em horário local — filtros de data são fonte frequente de bugs
- Cache stale: dados financeiros/calculados podem estar cacheados com TTL
- Race conditions: bugs que só ocorrem sob carga ou com múltiplos usuários simultâneos
- Dados de produção diferentes dos de desenvolvimento (volumes, encoding, caracteres especiais)
- Migrações pendentes: diferença de schema entre ambientes

## Roteamento

- Fix identificado → `/implement` com o relatório como input
- Fix simples (1-2 linhas, risco baixo) → pode implementar direto após aprovação explícita do usuário
- Contexto insuficiente → `/contextualize` na área relevante primeiro

## Invocação

Use `/diagnose` para iniciar. Descreva o bug observado ou deixe o skill perguntar.
