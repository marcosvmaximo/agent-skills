# contextualize

Mapeia um codebase ou problema de forma estruturada antes de iniciar qualquer trabalho de especificação, design ou implementação. Produz um documento de contexto persistido que todos os outros skills podem referenciar.

## Princípio Central

**"Entenda antes de agir."** Um contexto mal compreendido gera specs erradas, designs inadequados e implementações que precisam ser refeitas. Invista aqui para economizar em todas as etapas seguintes.

## Quando Usar

- Início de uma nova feature em codebase existente
- Antes de um refactor significativo
- Onboarding em projeto desconhecido
- Quando outro skill pedir contexto que você não tem

## Processo

### Fase 1 — Intake

Entreviste o usuário para entender o objetivo:

1. **O que** precisa ser feito? (feature, bug, refactor, análise)
2. **Por que** agora? (qual o valor de negócio ou problema que resolve)
3. **Qual o escopo** estimado? (arquivo único, módulo, sistema inteiro)
4. **Existem restrições** técnicas, de tempo ou de negócio que já são conhecidas?
5. **Há artefatos existentes** a considerar? (PRDs, designs, ADRs, tickets)

Faça perguntas **uma por vez** até ter clareza suficiente para mapear o codebase.

### Fase 2 — Mapeamento do Codebase

Explore o codebase de forma cirúrgica. Não leia tudo — identifique o que é relevante:

#### 2.1 Estrutura geral
```bash
# Entenda a organização de alto nível
ls -la
cat package.json / *.csproj / go.mod / pyproject.toml / Cargo.toml
cat README.md
```

#### 2.2 Convenções e padrões
```bash
# Busque convenções existentes
cat .editorconfig CLAUDE.md .cursorrules
cat CONTRIBUTING.md
```

#### 2.3 Área de interesse
Para cada área relevante ao objetivo:
- Leia os arquivos de entrada (controllers, handlers, endpoints)
- Leia os modelos/entidades envolvidos
- Leia os testes — eles documentam o comportamento esperado
- Identifique dependências externas (libs, serviços, APIs)

#### 2.4 Padrões recorrentes
Identifique como o projeto faz:
- Tratamento de erros
- Validação de entrada
- Autenticação/autorização
- Logging e observabilidade
- Testes (unit, integration, e2e)
- Configuração e segredos

### Fase 3 — Produzir o Documento de Contexto

Salve em `.specs/context-[slug].md`:

```markdown
# Contexto: [Nome da Feature/Problema]

**Data:** [data]
**Objetivo:** [o que precisa ser feito em uma frase]
**Autor:** [quem solicitou]

## Visão Geral do Projeto

**Stack:** [linguagens, frameworks, banco de dados, infraestrutura]
**Arquitetura:** [monolito / microservices / serverless / etc.]
**Padrões principais:** [DDD, CQRS, MVC, etc.]

## Área Relevante

**Módulos/pacotes envolvidos:**
- `[caminho]` — [responsabilidade]
- `[caminho]` — [responsabilidade]

**Arquivos-chave:**
- `[arquivo:linha]` — [por que é relevante]
- `[arquivo:linha]` — [por que é relevante]

**Entidades/modelos envolvidos:**
- `[entidade]` — [campos e relacionamentos relevantes]

## Como o Projeto Faz X

**Tratamento de erros:** [padrão observado]
**Validação:** [padrão observado]
**Testes:** [framework, localização, convenções de nomenclatura]
**Commits:** [convenção de mensagem]

## Dependências Relevantes

| Dependência | Versão | Uso |
|-------------|--------|-----|
| [lib] | [versão] | [para quê] |

## Comportamento Atual

[O que o sistema faz HOJE na área de interesse. Seja descritivo e preciso.]

## Gaps e Pontos de Atenção

- [algo que está faltando ou pode ser problemático]
- [dívida técnica relevante na área]
- [ambiguidade que precisa ser resolvida antes de avançar]

## Decisões Arquiteturais Relevantes

Links para ADRs ou explicação inline de decisões que afetam o escopo.

## Próximo Passo Recomendado

[Qual skill invocar com qual contexto]
```

### Fase 4 — Roteamento

Com o contexto mapeado, indique o próximo passo:

- **Feature nova** → `/create-prd` com este documento como input
- **Refactor** → `/refactor` com o documento de contexto
- **Bug** → `/diagnose` com o documento de contexto
- **Segurança** → `/security-audit` na área mapeada
- **Performance** → `/performance-audit` na área mapeada
- **Implementação direta** (escopo claro, sem PRD necessário) → `/implement`

## Diretrizes

**Leia seletivamente:**
- Prefira ler interfaces antes de implementações
- Prefira testes antes de código de produção (testes documentam intenção)
- Ignore arquivos gerados, dependências (node_modules, .nuget, etc.)

**Não assuma:**
- Se uma convenção não estiver documentada, procure no código existente
- Se encontrar inconsistências, documente-as — não resolva silenciosamente

**Documente incertezas:**
- Um gap identificado agora evita surpresas na implementação

## Invocação

Use `/contextualize` para iniciar. Forneça o objetivo da tarefa ou deixe o skill perguntar.
