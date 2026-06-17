# Agent Skills

Coleção de skills reutilizáveis para o Claude Code, projetados para os fluxos mais comuns do desenvolvimento de software.

## Skills Disponíveis

### Engenharia

| Skill | Descrição |
|-------|-----------|
| [`contextualize`](./contextualize/) | Mapeia o codebase antes de começar qualquer trabalho |
| [`implement`](./implement/) | Implementa features com TDD e práticas modernas |
| [`diagnose`](./diagnose/) | Diagnostica bugs com investigação estruturada |
| [`code-review`](./code-review/) | Revisa código com foco em segurança, performance e corretude |
| [`refactor`](./refactor/) | Refatora código com segurança e objetivo claro |
| [`write-tests`](./write-tests/) | Escreve testes para código existente ou novo |
| [`security-audit`](./security-audit/) | Auditoria de segurança com foco em OWASP Top 10 |
| [`performance-audit`](./performance-audit/) | Identifica gargalos e propõe otimizações mensuráveis |

### Produto / Especificação

| Skill | Descrição |
|-------|-----------|
| [`create-prd`](./create-prd/) | Gera Documentos de Requisitos de Produto estruturados |
| [`create-technical-design`](./create-technical-design/) | Produz especificações técnicas e de arquitetura |
| [`create-implementation-plan`](./create-implementation-plan/) | Quebra o trabalho em fases com dependências e marcos |
| [`create-adr`](./create-adr/) | Documenta Registros de Decisão de Arquitetura |
| [`create-rfc`](./create-rfc/) | Rascunha RFC para alinhamento em mudanças significativas |

### Gestão / Processo

| Skill | Descrição |
|-------|-----------|
| [`estimate`](./estimate/) | Estima esforço e complexidade de tarefas |
| [`standup`](./standup/) | Prepara e documenta daily standup |

### Templates

| Arquivo | Descrição |
|---------|-----------|
| [`instructions/CLAUDE.md`](./instructions/CLAUDE.md) | Template de CLAUDE.md para novos projetos |
| [`instructions/CLAUDE-api.md`](./instructions/CLAUDE-api.md) | Template para projetos de API/backend |
| [`instructions/CLAUDE-frontend.md`](./instructions/CLAUDE-frontend.md) | Template para projetos frontend |
| [`TIPS.md`](./TIPS.md) | Dicas e otimizações para trabalhar com IA |

## Pipeline de Trabalho

```
contextualize → create-prd → create-technical-design → create-implementation-plan → implement
                                                   ↕
                                      create-rfc / create-adr (a qualquer momento)
                                                   ↕
                                 diagnose → implement (para bugs)
                                                   ↕
                          code-review / security-audit / performance-audit (pós-implementação)
```

Não é obrigatório seguir o pipeline completo. Entre em qualquer etapa que faça sentido para a tarefa atual. Skills upstream são opcionais — quando ausentes, o skill reúne o contexto necessário inline.

## Instalação

```bash
# Instalar todos os skills globalmente
npx skills add --global marcosmaximo/agent-skills

# Instalar um skill específico
npx skills add marcosmaximo/agent-skills/implement

# Instalar no projeto atual
npx skills add marcosmaximo/agent-skills
```

## Princípios de Design

- **Uma fase por invocação** — nunca implemente múltiplas fases em um único chamado
- **Artefatos persistidos** — cada skill salva output em arquivos rastreáveis
- **Roteamento explícito** — cada skill indica quando redirecionar para outro
- **Contexto mínimo** — leia apenas o que é relevante para a tarefa atual
- **Confirmação antes de continuar** — nunca avance de fase sem aprovação do usuário

## Licença

MIT
