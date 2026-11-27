# Especificação curta

Responsável: Heitor Jose Andrade de Oliveira · Versão: v3 · Data: 27/11/2026

## Necessidade e objetivo
Uma pessoa de um departamento (Oficina ou Laboratório) quer ver os chamados que ainda precisam de atenção. Objetivo: listar os chamados **ativos do próprio departamento**, mantendo a ordem da lista recebida, com ID e prioridade.

## Entradas e fonte da verdade
- `caso/chamados.json`, com os registros T1 a T6;
- o departamento de quem consulta, escrito exatamente como no JSON: `Oficina` ou `Laboratório`;
- regras R1, R2 e R3 de `caso/regras.md`;
- decisão A de `caso/decisoes-confirmadas.md`: "listar os chamados ativos do departamento de quem consulta, mantendo a ordem de entrada, com ID e prioridade".

## Limites e dúvidas
- **Confirmado:**
  - ativo é `aberto` ou `em_andamento`, e `fechado` fica fora (R2);
  - só aparecem chamados do próprio departamento (R3);
  - prioridade por R1;
  - as entradas são válidas.
- **Fora do escopo:** prazo de atendimento, administrador com acesso geral, e-mail, banco de dados e autenticação. Não há regra para nenhum deles.
- **Dúvida:** o que mostrar quando o departamento não tem nenhum chamado ativo. Por ora: lista vazia.
  - Isso não pode ser conferido com T1 a T6, porque os dois departamentos têm chamados ativos.
  - Para conferir, seria preciso uma entrada diferente de `chamados.json`, e a resposta precisa de confirmação do responsável.

## Saída esperada
Uma linha por chamado, no formato `ID prioridade`, separados por um espaço, na ordem da lista recebida. Sem cabeçalho e sem linhas extras. A prioridade é `alta`, `media` (sem acento) ou `baixa`.

```text
T1 alta
T4 baixa
```

## Critérios de aceite
Como conferir: execute a tarefa com a entrada indicada, compare a saída obtida linha a linha com o "Deve acontecer" e marque o resultado.

| ID | Dada esta entrada | Deve acontecer | Como vou conferir | Passou? |
|---|---|---|---|---|
| C1 (normal) | consulta da Oficina | exatamente `T1 alta`, `T4 baixa`, `T6 alta`, nessa ordem | comparar com o esperado (R1, R2, R3) | [ ] sim [ ] não |
| C2a (fronteira de `alta`) | consulta da Oficina, T6 (2+3=5) | linha `T6 alta` | R1: soma ≥ 5 é `alta` | [ ] sim [ ] não |
| C2b (fronteira de `media`) | consulta do Laboratório, T5 (2+2=4) | linha `T5 media` | R1: soma 4 ainda é `media` | [ ] sim [ ] não |
| C2c (fronteira de `media`) | consulta do Laboratório, T2 (1+2=3) | linha `T2 media`; a saída do Laboratório é exatamente `T2 media`, `T5 media` | R1: soma 3 já é `media`, não `baixa` | [ ] sim [ ] não |
| C3 (exclusão) | consulta da Oficina | T3 (`fechado`), T2 e T5 (Laboratório) não aparecem | R2 e R3; procurar T2, T3 e T5 | [ ] sim [ ] não |
| C4 (estado) | consulta da Oficina, T4 em `em_andamento` (1+1=2) | linha `T4 baixa` presente | R2: `em_andamento` é ativo; R1: soma 2 é `baixa` | [ ] sim [ ] não |

## Partes do trabalho
O detalhe de cada parte está em `decomposicao.md`.

| Parte | Entrada | Saída | Depende de | Critério próprio |
|---|---|---|---|---|
| 1. Filtrar | `chamados.json` + departamento | IDs ativos do departamento, em ordem | nada | Oficina → `T1, T4, T6`; Laboratório → `T2, T5` |
| 2. Classificar | IDs da Parte 1 + impacto e urgência | linhas `ID prioridade` | Parte 1 | T4 → `baixa`, T2 → `media`, T1 → `alta` |

## Técnica escolhida
**Pedido direto (técnica A).**

**Resultado que motivou a escolha:** no caso P1 a P4, houve 12 execuções reais em 27/11/2026, 2 por técnica em cada modelo (Sonnet 5.5 e Haiku 5.5).
- As três técnicas acertaram 4 de 4 em todas as tentativas.
- O pedido direto fez 1 chamada. A revisão (C) precisou de 2.
- Os exemplos (B) não aumentaram os acertos e, no Haiku, geraram mais tokens de saída (600 e 670, contra 502 e 483 do A).
- Com o mesmo acerto, escolho a técnica mais barata. Os números estão em `evidencias/tecnicas.md`.

**Quando não ajuda:** quando o formato exato importa e ninguém confere a resposta depois.
- Na tentativa A-Sonnet-1, o pedido dizia "responda somente com tabela", mas o modelo acrescentou uma linha "Soma: …" antes da tabela.
- O pedido direto não impediu esse texto extra. Por isso, na verificação, a saída ainda passa pelos critérios acima.
- A revisão (C) tem um segundo passo de conferência, que pode remover esse texto.
