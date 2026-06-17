# CLAUDE.md — Template Geral

> Copie este arquivo para a raiz do seu projeto e ajuste conforme necessário.
> O CLAUDE.md é lido automaticamente pelo Claude Code a cada sessão.

---

# [Nome do Projeto]

[Uma frase descrevendo o propósito do sistema.]

## Stack

- **Backend:** [linguagem/framework/versão]
- **Frontend:** [framework/versão]
- **Banco de dados:** [banco/versão]
- **Cache:** [se houver]
- **Infraestrutura:** [cloud/containers/CI]

## Arquitetura

[2-3 frases sobre a arquitetura: padrão principal (MVC, Clean Architecture, etc.),
como os módulos estão organizados, principais camadas.]

## Convenções de Código

### Nomenclatura
- Classes/Tipos: `PascalCase`
- Funções/métodos: `camelCase` ou `snake_case` (escolha um)
- Constantes: `UPPER_SNAKE_CASE`
- Arquivos: `kebab-case.ts` ou `PascalCase.cs` (siga o padrão do projeto)
- Testes: `[Método]_[Cenário]_[ResultadoEsperado]`

### Idioma
- Código (variáveis, funções, classes): [inglês / português]
- Documentação e comentários: [inglês / português]
- Commits: [inglês / português]

### Commits (Conventional Commits)
```
feat(escopo): descrição curta
fix(escopo): descrição curta
refactor(escopo): descrição curta
test(escopo): descrição curta
docs(escopo): descrição curta
```

## Estrutura de Diretórios

```
[cole aqui a estrutura relevante, não o projeto inteiro]
src/
  [módulo]/
    [padrão de organização]
tests/
  [estrutura de testes]
```

## Onde as Coisas Ficam

- Especificações e designs: `.specs/[feature-slug]/`
- Decisões de arquitetura: `.specs/decisions/`
- Relatórios de bug: `.specs/bugs/`
- Documentação: `docs/`

## Como Rodar

```bash
# Setup
[comando de setup]

# Desenvolvimento
[comando de dev]

# Testes
[comando de teste]

# Build
[comando de build]
```

## Testes

- **Framework:** [xUnit / Jest / pytest / etc.]
- **Localização:** [onde ficam os testes]
- **Rodar todos:** `[comando]`
- **Rodar um específico:** `[comando com filtro]`
- **Coverage:** `[comando]`

## Variáveis de Ambiente

Variáveis necessárias para desenvolvimento (nunca commitar os valores reais):
```
DATABASE_URL=
REDIS_URL=
[OUTRA_VAR]=
```

Copie `.env.example` para `.env` e preencha os valores.

## Skills Disponíveis

Este projeto usa [agent-skills](https://github.com/[usuario]/agent-skills):

```bash
/contextualize   # Mapear o codebase antes de começar
/implement       # Implementar features com TDD
/diagnose        # Diagnosticar bugs
/code-review     # Revisar código
/create-prd      # Criar requisitos de produto
```

## Regras Importantes

- [regra crítica específica do projeto]
- [convenção não óbvia]
- [o que nunca deve ser feito]
