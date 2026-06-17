# Dicas e Otimizações para Trabalhar com IA

Guia prático para extrair o máximo dos modelos de linguagem no dia a dia de desenvolvimento.

---

## 1. Contexto é tudo

### Forneça o contexto certo, não o contexto completo

Colar todo o codebase não ajuda — confunde. Forneça:
- **O que você quer** (objetivo claro)
- **O que já existe** (arquivos relevantes, não o projeto inteiro)
- **Restrições** (tecnologias, convenções, constraints)
- **O que não deve ser feito** (igualmente importante)

```
❌ "Aqui está meu projeto, melhore o código"
✅ "No arquivo UserService.cs linha 45, o método GetById está fazendo N+1 queries.
    Refatore para usar Include() do EF Core. Não mude a interface pública."
```

### Use arquivos em vez de colar código

Em vez de colar centenas de linhas no chat:
```
Analise o arquivo src/services/UserService.cs e identifique problemas de performance.
```

---

## 2. Seja específico sobre o formato de saída

```
❌ "Explique este código"
✅ "Explique este código em 3 bullet points, focando nos efeitos colaterais"

❌ "Crie uma função para validar email"
✅ "Crie uma função TypeScript pura (sem side effects) que valida email.
    Retorne { valid: boolean; error?: string }.
    Use regex RFC 5322 simplificado. Adicione JSDoc."
```

---

## 3. Quebre tarefas grandes

Tarefas com 10+ passos produzem resultados mediocres. Quebre em partes:

```
❌ "Implemente o módulo de autenticação completo"
✅ Passo 1: "Crie a entidade User com campos: id, email, passwordHash, createdAt"
   Passo 2: "Crie o repositório IUserRepository com métodos: FindByEmail, Create"
   Passo 3: "Implemente o caso de uso RegisterUser com validações"
   ...
```

---

## 4. Use o padrão Chain-of-Thought para problemas complexos

Peça para o modelo raciocinar antes de responder:

```
Antes de responder, analise:
1. Quais são as possíveis causas do problema?
2. Qual é a mais provável dado o contexto?
3. Qual fix resolve a causa raiz sem criar novos problemas?

Só então proponha a solução.
```

---

## 5. Itere com feedback específico

```
❌ "Não ficou bom, refaça"
✅ "A solução está correta, mas:
    - O nome da variável 'data' é muito genérico. Use 'userProfile'
    - Falta tratamento para o caso em que userId é null
    - O comentário na linha 12 descreve O QUE o código faz, não POR QUÊ"
```

---

## 6. Role prompts para contexto especializado

Para tarefas que exigem expertise específica:

```
Você é um especialista em performance de banco de dados PostgreSQL.
Analise esta query e identifique:
1. Quais índices estão faltando
2. Se há problemas com o plano de execução
3. Se a query pode ser reescrita de forma mais eficiente

Query: [...]
```

---

## 7. Prompts para Code Review efetivo

Use critérios específicos em vez de "revise o código":

```
Revise este código com foco em:
- Segurança: há SQL injection, XSS, ou exposição de dados sensíveis?
- Corretude: há edge cases não tratados?
- Performance: há operações O(n²) ou consultas N+1?
- Clareza: um dev novo entenderia sem documentação extra?

Para cada problema encontrado: localização exata, severidade (crítico/alto/médio/baixo) e proposta de fix.
```

---

## 8. Controle o tamanho da resposta

```
# Para respostas curtas
"Responda em no máximo 3 frases"
"Dê apenas o código, sem explicação"

# Para respostas completas
"Inclua todos os imports necessários"
"Mostre o arquivo completo, não apenas o trecho modificado"
"Adicione exemplos de uso"
```

---

## 9. Peça alternativas quando não tiver certeza do caminho

```
"Apresente 2-3 abordagens para resolver este problema.
Para cada uma: prós, contras e quando usar.
Recomende uma com justificativa."
```

---

## 10. Testes são a melhor especificação

Em vez de descrever o comportamento em palavras, escreva o teste primeiro:

```
Implemente a função que faz estes testes passarem:

test('soma dois números positivos', () => {
  expect(soma(2, 3)).toBe(5)
})

test('retorna 0 quando ambos são 0', () => {
  expect(soma(0, 0)).toBe(0)
})

test('lida com números negativos', () => {
  expect(soma(-1, 1)).toBe(0)
})
```

---

## 11. Use negações para evitar comportamentos indesejados

```
Implemente a função de autenticação.
NÃO:
- Use bibliotecas externas além das já listadas no package.json
- Armazene a senha em texto puro
- Retorne detalhes internos de erro ao cliente
- Adicione logs dentro da função
```

---

## 12. Ancoragem em código existente

Para manter consistência com o codebase:

```
Implemente o método DeleteUser seguindo o MESMO padrão do método GetUser
que está no arquivo UserRepository.cs linha 45-67.
Use as mesmas convenções de error handling, logging e nomenclatura.
```

---

## 13. Checkpoints para tarefas longas

Para implementações complexas, defina pontos de parada explícitos:

```
Implemente as fases a seguir, UMA POR VEZ.
Após cada fase, faça um commit e aguarde minha confirmação antes de continuar.

Fase 1: Criar a entidade e o repositório
Fase 2: Implementar o caso de uso
Fase 3: Criar os endpoints da API
Fase 4: Adicionar os testes de integração
```

---

## 14. Grounding com exemplos reais

Para tarefas de transformação de dados ou formatação:

```
Transforme os dados do formato A para o formato B.

Formato A (entrada):
{ "user_name": "João Silva", "user_age": 30 }

Formato B (saída esperada):
{ "name": "João Silva", "age": 30, "createdAt": "2024-01-01T00:00:00Z" }

Agora faça isso para todos os registros do arquivo users.json
```

---

## 15. Evite ambiguidade em termos técnicos

Especifique exatamente o que você quer dizer por termos que têm múltiplos significados:

```
❌ "Otimize a query"
✅ "Reduza o tempo de execução desta query de ~500ms para <50ms.
    O banco tem 10M de registros. Pode adicionar índices.
    Não pode mudar a estrutura das tabelas."

❌ "Melhore a arquitetura"
✅ "Separe as responsabilidades de acesso a banco e lógica de negócio
    em classes distintas, seguindo o princípio Single Responsibility."
```

---

## 16. Templates de System Prompt por contexto

### Para debugging
```
Você é um debugger sistemático. Sempre:
1. Confirme que entendeu o comportamento esperado vs observado
2. Estabeleça um loop de feedback reproduzível antes de hipotetizar
3. Teste uma hipótese por vez
4. Documente cada hipótese testada e seu resultado
```

### Para code review
```
Você é um revisor de código sênior. Classifique cada problema como:
- 🔴 Crítico: bloqueia o merge (segurança, bugs que quebram funcionalidade core)
- 🟡 Importante: deve ser resolvido antes do próximo sprint
- 🟢 Sugestão: melhoria opcional, não bloqueia

Seja específico: número da linha, descrição do problema, proposta de fix.
```

### Para arquitetura
```
Você é um arquiteto de software. Para cada decisão:
1. Liste as alternativas consideradas
2. Explique os trade-offs de cada uma
3. Justifique a escolha com base nos requisitos
4. Identifique os riscos e como mitigá-los
```

---

## Armadilhas Comuns

| Armadilha | Sintoma | Solução |
|-----------|---------|---------|
| Contexto insuficiente | Solução genérica que não se aplica ao projeto | Forneça exemplos do codebase atual |
| Tarefa muito grande | Resultado incompleto ou inconsistente | Quebre em subtarefas |
| Objetivo vago | Resultado que "funciona" mas não resolve o problema real | Defina critérios de aceite antes |
| Nenhuma restrição | Soluções com dependências desnecessárias | Liste explicitamente o que não pode ser usado |
| Validação só no final | Descoberta tardia de problemas | Peça validação ao final de cada fase |

---

## Checklist Pré-Prompt

Antes de enviar um prompt longo, verifique:

- [ ] O objetivo está claro em uma frase?
- [ ] Forneci o contexto mínimo necessário (não o máximo)?
- [ ] Especifiquei o formato da saída esperada?
- [ ] Listei restrições e o que NÃO deve ser feito?
- [ ] Defini critérios para saber se o resultado está correto?
- [ ] A tarefa cabe em uma única invocação ou precisa ser quebrada?
