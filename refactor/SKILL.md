# refactor

Refatora código de forma segura com objetivo claro, testes verdes em cada passo e zero alteração de comportamento observável. Documenta as decisões e valida o resultado antes de declarar conclusão.

## Princípio Central

**"Mude a estrutura, preserve o comportamento."** Refactoring sem testes é reescrita disfarçada. Se não há testes cobrindo a área, comece pelo `/write-tests` antes de refatorar.

## Quando Usar

- Código difícil de entender (alta complexidade ciclomática, funções longas)
- Duplicação que vai crescer se não tratada agora
- Violação de convenções do projeto
- Preparação para uma nova feature que precisa de melhor estrutura
- Dívida técnica que está bloqueando velocidade

## Quando NÃO Usar (use `/implement` em vez disso)

- Quando há mudança de comportamento necessária
- Quando não há testes e o prazo é curto
- Quando o código funciona e ninguém vai tocá-lo

## Processo

### Fase 1 — Definir Objetivo e Escopo

Antes de tocar uma linha de código, responda:

1. **Qual é o problema exato?** (nomes ruins, função longa, duplicação, acoplamento?)
2. **Qual é o resultado esperado?** (código mais legível, mais testável, mais performático?)
3. **Quais são os limites do refactor?** (quais arquivos são in-scope? quais são intocáveis?)
4. **A interface pública muda?** (se sim, isso não é refactor — é redesign)

Formalize em um objetivo:
```
OBJETIVO: Extrair a lógica de cálculo de [X] da classe [Y] para uma classe
          dedicada [Z], reduzindo a responsabilidade de [Y] e tornando
          o cálculo testável de forma isolada.
ESCOPO: Arquivos [A, B, C]. Interface pública de [Y] permanece idêntica.
VALIDAÇÃO: Todos os testes existentes passam. Novo teste isolado para [Z].
```

### Fase 2 — Estabelecer Safety Net

Antes de refatorar:

```bash
# Execute os testes existentes e confirme que todos passam
[comando de test]

# Se cobertura for insuficiente, escreva os testes faltantes primeiro
# → use /write-tests
```

**Não prossiga se houver testes falhando antes do refactor.**

Documente a cobertura atual:
```
Cobertura antes: [X]%
Testes existentes: [N] passando, [M] falhando (deve ser 0)
```

### Fase 3 — Executar em Passos Atômicos

**Regra dos micro-passos:** cada passo deve ser um commit separado, com os testes passando antes de avançar.

Passos comuns de refactoring:

**Rename (mais seguro):**
```
1. Renomeie em todos os locais usando a IDE ou ferramenta de busca/replace
2. Execute os testes
3. Commit: "refactor: rename [old] to [new] for clarity"
```

**Extract Function/Method:**
```
1. Identifique o bloco a ser extraído
2. Crie a nova função com os parâmetros necessários
3. Substitua o bloco original pela chamada
4. Execute os testes
5. Commit: "refactor: extract [nome] from [origem]"
```

**Move (mover código entre classes/módulos):**
```
1. Crie o novo local
2. Copie o código (não mova ainda)
3. Adapte imports e referencias
4. Execute os testes com código duplicado
5. Substitua as chamadas originais pelas novas
6. Execute os testes novamente
7. Remova o código original
8. Execute os testes — commit
```

**Extract Interface/Abstract:**
```
1. Crie a interface com os métodos necessários
2. Implemente a interface na classe existente
3. Atualize os pontos de uso para depender da interface
4. Execute os testes
5. Commit
```

**Inline (inverso de extract — quando abstração não vale mais):**
```
1. Encontre todos os usos da função/variável
2. Substitua cada uso pelo conteúdo inlineado
3. Remova a função/variável original
4. Execute os testes
5. Commit
```

### Fase 4 — Validação Final

Após o refactor:

```bash
# Todos os testes passam?
[comando de test]

# Nenhum warning novo de lint?
[comando de lint]

# Comportamento externo preservado?
[smoke test manual ou e2e se aplicável]
```

Checklist:
- [ ] Todos os testes existentes passam (zero regressões)
- [ ] Cobertura não caiu
- [ ] Interface pública inalterada (se era o objetivo)
- [ ] Nenhuma funcionalidade foi adicionada ou removida silenciosamente
- [ ] Complexidade ciclomática média reduziu (ou o objetivo foi atingido)
- [ ] Sem imports não utilizados

### Fase 5 — Documentar

Para refactors significativos, documente no commit ou em um ADR:

```
refactor(módulo): [o que foi feito]

Por quê: [o problema que o código apresentava]
Como: [técnica usada — extract method, move, etc.]
Impacto: [o que muda para quem usa este código]
```

## Técnicas Rápidas de Referência

| Técnica | Quando usar | Risco |
|---------|-------------|-------|
| Rename | Nome enganoso ou inconsistente com convenções | Baixo |
| Extract Method | Função > 20 linhas ou lógica reutilizável | Baixo |
| Extract Class | Classe com múltiplas responsabilidades | Médio |
| Move Method | Método usa mais dados de outra classe | Médio |
| Inline | Abstração não agrega valor, dificulta leitura | Baixo |
| Replace Condition with Polymorphism | Switch/if-else longo por tipo | Alto |
| Introduce Parameter Object | Função com 4+ parâmetros relacionados | Baixo |
| Pull Up / Push Down | Comportamento em hierarquia de herança | Médio |

## Anti-Padrões a Evitar

- **Big Bang Refactor**: reescrever tudo de uma vez sem passos intermediários validados
- **Refactor + Feature**: nunca misture mudança de comportamento com refactor no mesmo commit
- **Sem testes**: refatorar código sem cobertura de testes é arriscado — escreva os testes antes
- **Scope creep**: "já que estou aqui, vou melhorar aquilo também" — mantenha o escopo definido

## Roteamento

- Cobertura de testes insuficiente → `/write-tests` antes de refatorar
- Mudança de comportamento necessária → `/implement` (não é refactor)
- Decisão arquitetural envolvida → `/create-adr` após o refactor

## Invocação

Use `/refactor` para iniciar. Descreva o código a refatorar e o objetivo pretendido.
