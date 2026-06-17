# security-audit

Realiza uma auditoria de segurança estruturada em código, arquitetura ou configuração. Identifica vulnerabilidades com severidade, exploitabilidade e proposta de remediação — priorizadas para ação imediata.

## Princípio Central

**"Security is not a feature, it's a property."** Vulnerabilidades não aparecem em roadmaps — aparecem em postmortems. Este skill trata segurança como uma revisão sistemática, não uma lista de checklist genérico.

## Escopo do Audit

### Modo Código
Revisa arquivos ou PRs para vulnerabilidades de implementação.

### Modo Arquitetura
Revisa design técnico, fluxos de dados e modelo de ameaças.

### Modo Configuração
Revisa infraestrutura, variáveis de ambiente, permissões, dependências.

### Modo Completo
Todos os modos acima para uma feature ou módulo inteiro.

## Processo

### Fase 1 — Threat Modeling

Antes de revisar linha por linha, entenda o modelo de ameaças:

1. **Quais ativos estão em jogo?** (dados de usuários, financeiros, credenciais, IP)
2. **Quem são os possíveis atacantes?** (usuários não autenticados, usuários autenticados mal-intencionados, admins, atacantes externos)
3. **Quais são os pontos de entrada?** (APIs públicas, webhooks, uploads, formulários)
4. **Qual é o impacto máximo de um breach?** (define o nível de rigor necessário)

### Fase 2 — Revisão por Categoria OWASP

#### A01: Broken Access Control
- [ ] Todas as rotas têm verificação de autenticação?
- [ ] Autorização verifica ownership (usuário A não pode acessar dados do usuário B)?
- [ ] IDOR: IDs em URLs/params são validados contra o usuário autenticado?
- [ ] Roles e permissões são verificadas no backend (não só no frontend)?
- [ ] CORS está configurado de forma restritiva?

#### A02: Cryptographic Failures
- [ ] Dados sensíveis (senhas, tokens, PII) são criptografados em repouso?
- [ ] Comunicação usa TLS/HTTPS obrigatório?
- [ ] Algoritmos de hash adequados para senhas (bcrypt, Argon2, scrypt)?
- [ ] Chaves e secrets não estão hardcoded no código?
- [ ] Dados sensíveis não aparecem em logs?

#### A03: Injection
- [ ] SQL: uso de queries parametrizadas / ORM (sem string concatenation)?
- [ ] Command injection: input do usuário nunca vai direto para exec/system?
- [ ] LDAP, XML, NoSQL injection: inputs sanitizados antes de queries?
- [ ] Template injection: inputs do usuário não são avaliados como templates?

#### A04: Insecure Design
- [ ] Rate limiting em endpoints de autenticação e operações custosas?
- [ ] Validação de negócio no servidor (não só no cliente)?
- [ ] Fluxos críticos têm proteção anti-replay?
- [ ] Dados sensíveis são minimizados (apenas o necessário é coletado/retornado)?

#### A05: Security Misconfiguration
- [ ] Headers de segurança presentes (CSP, HSTS, X-Frame-Options, etc.)?
- [ ] Debug mode desabilitado em produção?
- [ ] Stack traces não expostos para o cliente?
- [ ] Serviços desnecessários desabilitados?
- [ ] Configuração de CORS não é `*` para endpoints autenticados?

#### A06: Vulnerable and Outdated Components
- [ ] Dependências com CVEs críticos ou altos conhecidos?
- [ ] Dependências desatualizadas com patches de segurança disponíveis?

```bash
# Verificação rápida de dependências vulneráveis
npm audit --audit-level=high
# ou
dotnet list package --vulnerable
# ou
pip-audit
# ou
cargo audit
```

#### A07: Identification and Authentication Failures
- [ ] Tokens JWT têm expiração adequada?
- [ ] Tokens não estão em query params (devem estar em headers ou cookies httpOnly)?
- [ ] Cookies têm flags Secure, HttpOnly, SameSite?
- [ ] Mecanismo de logout invalida o token/sessão no servidor?
- [ ] Proteção contra brute force (lockout, delays, CAPTCHA)?
- [ ] Senhas têm requisito mínimo de força?

#### A08: Software and Data Integrity Failures
- [ ] Atualizações automáticas de dependências têm verificação de integridade?
- [ ] Webhooks verificam assinatura/HMAC antes de processar?
- [ ] Deserialização não executa código arbitrário?

#### A09: Security Logging and Monitoring Failures
- [ ] Eventos de segurança são logados (login, logout, falhas de auth, mudanças de permissão)?
- [ ] Logs não contêm dados sensíveis (senhas, tokens, PII)?
- [ ] Logs têm timestamps e identificação de usuário/sessão?

#### A10: Server-Side Request Forgery (SSRF)
- [ ] Inputs que aceitam URLs validam contra allowlist de domínios?
- [ ] Requisições para IPs internos são bloqueadas?

### Fase 3 — Revisão de Código (modo código)

Para cada arquivo no escopo:

1. **Pontos de entrada de dados:** onde dados externos entram no sistema?
2. **Fluxo de dados sensíveis:** como senhas, tokens e PII fluem pelo código?
3. **Saídas:** onde dados são enviados para fora (response, logs, banco, third-party)?

Procure por padrões suspeitos:
```bash
# Secrets hardcoded
grep -rn "password\s*=\|secret\s*=\|api_key\s*=\|token\s*=" --include="*.{ts,js,cs,py,go}"

# SQL potencialmente vulnerável
grep -rn "\"SELECT\|\"INSERT\|\"UPDATE\|\"DELETE" --include="*.{ts,js,cs,py}"

# Exec de comandos
grep -rn "exec(\|system(\|spawn(\|Process.Start\|subprocess" --include="*.{ts,js,cs,py}"

# Eval
grep -rn "eval(" --include="*.{ts,js}"
```

### Fase 4 — Produzir o Relatório

Salve em `.specs/security/audit-[slug]-[data].md`:

```markdown
# Auditoria de Segurança: [Escopo]

**Data:** [data]
**Escopo:** [arquivos, módulos, feature auditados]
**Auditor:** Claude
**Modelo de ameaça:**
- Ativos: [lista]
- Atacantes: [lista]
- Pontos de entrada: [lista]

## Resumo Executivo

[2-3 frases: resultado geral, número de findings por severidade, ação mais urgente]

**Distribuição de findings:**
- 🔴 Crítico: [N]
- 🟠 Alto: [N]
- 🟡 Médio: [N]
- 🟢 Baixo: [N]

---

## Findings

### 🔴 CRÍTICO: [Título]

**Categoria:** [OWASP A0X / categoria]
**Localização:** `[arquivo:linha]`
**Exploitabilidade:** [como um atacante exploraria isso]
**Impacto:** [o que acontece se explorado]

**Código vulnerável:**
```[linguagem]
[trecho do código com o problema]
```

**Remediação:**
```[linguagem]
[trecho corrigido]
```

**Referência:** [OWASP, CVE, CWE se aplicável]

---

[Repita para cada finding]

## Configurações Recomendadas

[Se aplicável: headers de segurança, configurações de cookie, etc.]

## Dependências com Vulnerabilidades Conhecidas

| Dependência | Versão | CVE | Severidade | Fix |
|-------------|--------|-----|------------|-----|
| [lib] | [versão] | [CVE] | [severidade] | [atualizar para X] |

## Checklist de Remediação

- [ ] 🔴 [finding crítico] — [ação]
- [ ] 🟠 [finding alto] — [ação]
- [ ] 🟡 [finding médio] — [ação]

## Próxima Auditoria Recomendada

[Quando rever? Quais áreas ficaram fora do escopo?]
```

## Níveis de Severidade

```
🔴 CRÍTICO — Exploração imediata possível, impacto grave
   (SQL injection, auth bypass, dados de usuários expostos)
   → Bloquear deploy, corrigir em horas

🟠 ALTO — Exploração possível com esforço, impacto significativo
   (XSS persistente, IDOR parcial, CSRF em ações sensíveis)
   → Corrigir na sprint atual

🟡 MÉDIO — Condições específicas para explorar, impacto moderado
   (informação leak, brute force sem rate limit, cookies sem flags)
   → Corrigir no próximo sprint

🟢 BAIXO — Melhoria de hardening, risco baixo no contexto
   (headers opcionais, logs melhoráveis, validação defensiva extra)
   → Backlog
```

## Roteamento

- Findings críticos → corrigir antes do merge; use `/implement` para o fix
- Findings de arquitetura → `/create-adr` para documentar a decisão de remediação
- Dependências vulneráveis → atualizar no `package.json`/`.csproj`/etc. antes do merge

## Invocação

Use `/security-audit` para iniciar. Especifique o escopo:
- `/security-audit` — audit do código atual no contexto
- `/security-audit --architecture` — foco em design e fluxos
- `/security-audit --config` — foco em configuração e infra
