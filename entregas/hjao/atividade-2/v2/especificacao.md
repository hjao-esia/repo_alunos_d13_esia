# Especificação curta

Responsável: Heitor Jose Andrade de Oliveira · Versão: v2 · Data: 27/11/2026

## Necessidade e objetivo
Uma pessoa de um departamento (Oficina ou Laboratório) quer ver os chamados que ainda precisam de atenção. Objetivo: listar os chamados **ativos do próprio departamento**, mantendo a ordem da lista recebida, com ID e prioridade.

## Entradas e fonte da verdade
- `caso/chamados.json`, com os registros T1 a T6;
- o departamento de quem consulta, escrito exatamente como no JSON: `Oficina` ou `Laboratório`;
- regras R1, R2 e R3 de `caso/regras.md`;
- decisão A de `caso/decisoes-confirmadas.md`: "listar os chamados ativos do departamento de quem consulta, mantendo a ordem de entrada, com ID e prioridade". Ela combina R1, R2 e R3, sem nova regra.

## Limites e dúvidas
- **Confirmado:**
  - ativo é `aberto` ou `em_andamento`, e `fechado` fica fora (R2);
  - só aparecem chamados do departamento de quem consulta (R3);
  - prioridade por R1;
  - as entradas são válidas.
- **Fora do escopo:** prazo de atendimento, administrador com acesso geral, e-mail, banco de dados e autenticação. Não há regra para nenhum deles (`regras.md`).
- **Dúvida:** o que mostrar quando o departamento não tem nenhum chamado ativo. Por ora: lista vazia. Falta confirmar com o responsável.

## Saída esperada
Uma linha por chamado, no formato `ID prioridade`, separados por um espaço, na ordem da lista recebida. Sem cabeçalho e sem linhas extras. A prioridade é `alta`, `media` (sem acento) ou `baixa`. Exemplo de formato:

```text
T1 alta
T4 baixa
```

## Critérios de aceite
Como conferir: execute a tarefa com a entrada indicada, compare a saída obtida linha a linha com o "Deve acontecer" e marque o resultado.

| ID | Dada esta entrada | Deve acontecer | Como vou conferir | Passou? |
|---|---|---|---|---|
| C1 (normal) | `chamados.json`, consulta da Oficina | exatamente `T1 alta`, `T4 baixa`, `T6 alta`, nessa ordem | comparar com o esperado (R1, R2, R3) | [ ] sim [ ] não |
| C2a (fronteira) | consulta da Oficina, com T6 (impacto 2 + urgência 3 = 5) | linha `T6 alta` | R1: soma ≥ 5 é `alta`; procurar a linha de T6 | [ ] sim [ ] não |
| C2b (fronteira) | consulta do Laboratório, com T5 (2 + 2 = 4) | linha `T5 media` | R1: soma 3 ou 4 é `media`; procurar a linha de T5 | [ ] sim [ ] não |
| C3 (exclusão) | consulta da Oficina | T3 (`fechado`), T2 e T5 (Laboratório) não aparecem | R2 e R3; procurar T2, T3 e T5 na saída | [ ] sim [ ] não |
| C4 (estado) | consulta da Oficina, com T4 em `em_andamento` | linha `T4 baixa` presente | R2: `em_andamento` é ativo; procurar T4 | [ ] sim [ ] não |

## Partes do trabalho
| Parte | Entrada | Saída | Depende de | Critério próprio |
|---|---|---|---|---|
| 1. Filtrar | `chamados.json` + departamento de quem consulta | lista de IDs ativos do departamento, na ordem da lista recebida | nada | consulta da Oficina → `T1, T4, T6`; consulta do Laboratório → `T2, T5` (R2 e R3) |
| 2. Classificar | IDs da Parte 1 + impacto e urgência de cada um | linhas `ID prioridade` na mesma ordem | Parte 1 | T4 (1+1=2) → `baixa`; T1 (3+2=5) → `alta`; T2 (1+2=3) → `media` (R1) |
