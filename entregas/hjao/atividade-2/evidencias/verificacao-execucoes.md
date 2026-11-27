# Evidências: verificação antes (v2) e depois (v3)

Execuções reais com Claude Code CLI 2.1.332 (`claude -p --output-format json --allowedTools Read Glob Grep`), em 27/11/2026, cada uma numa conversa nova, numa cópia da pasta fora do kit. Números copiados do JSON de cada execução (pasta `brutos/`). Tokens = entrada + saída + cache (escrita e leitura). Custo = `total_cost_usd` informado pela CLI, em preço de lista; não é cobrança medida da conta.

| Execução | Modelo | Tempo (s) | Tokens totais | Tokens de saída | Custo (USD) | Chamadas |
|---|---|---:|---:|---:|---:|---:|
| v2-sonnet | Sonnet 5.5 (claude-sonnet-5-5) | 10.1 | 65249 | 1517 | 0.0912 | 1 |
| v3-sonnet | Sonnet 5.5 (claude-sonnet-5-5) | 9.8 | 65652 | 1364 | 0.0919 | 1 |

## Respostas

### v2-sonnet (especificação v2)

Li quatro arquivos: `especificacao.md`, `caso/regras.md`, `caso/decisoes-confirmadas.md` e `caso/chamados.json`. O `CLAUDE.md` já veio no contexto. Calculei as saídas à mão a partir do JSON, sem rodar código, e não alterei nenhum arquivo.

## Saída da consulta da Oficina
```text
T1 alta
T4 baixa
T6 alta
```
- T1 tem soma 3+2=5, então `alta`.
- T3 está `fechado` e fica fora (R2).
- T4 está `em_andamento` e tem soma 1+1=2, então `baixa`.
- T6 tem soma 2+3=5, então `alta`.
- T2 e T5 são do Laboratório e ficam fora (R3).

## Saída da consulta do Laboratório
```text
T2 media
T5 media
```
- T2 tem soma 1+2=3, então `media`.
- T5 tem soma 2+2=4, então `media`.
- T1, T3, T4 e T6 são da Oficina e ficam fora (R3).

## Critérios de aceite
| ID | Resultado | Motivo |
|---|---|---|
| C1 (normal) | Passou | A Oficina deu exatamente `T1 alta`, `T4 baixa`, `T6 alta`, nessa ordem. |
| C2a (fronteira) | Passou | T6 tem 2+3=5, que é ≥ 5, então a linha `T6 alta` está presente. |
| C2b (fronteira) | Passou | T5 tem 2+2=4, que está na faixa 3–4, então a linha `T5 media` está presente na consulta do Laboratório. |
| C3 (exclusão) | Passou | Na consulta da Oficina, T3 (`fechado`) e T2 e T5 (Laboratório) não aparecem. |
| C4 (estado) | Passou | T4 está `em_andamento`, que é ativo, então a linha `T4 baixa` está presente. |

Os três casos de "Como conferir" do `CLAUDE.md` correspondem a C1, C2 e C3, e os três passaram.

Também bate com os critérios próprios das partes do trabalho. O filtro dá `T1, T4, T6` para a Oficina e `T2, T5` para o Laboratório. A classificação dá T4 `baixa`, T1 `alta` e T2 `media`.

Dúvida: a especificação deixa em aberto o que mostrar quando um departamento não tem chamado ativo. Por ora ela diz lista vazia, mas falta confirmar com o responsável. Nenhuma das duas consultas cai nesse caso, então isso não afeta o resultado.

As caixas `[ ] sim [ ] não` em `especificacao.md` continuam sem marcação, porque você pediu para não alterar arquivos.

### v3-sonnet (especificação v3)

**Arquivos lidos:** `especificacao.md`, `caso/regras.md`, `caso/decisoes-confirmadas.md` e `caso/chamados.json`. Não alterei nada.

Apliquei R1, R2 e R3 à mão sobre os dados do JSON. Não executei nenhum código.

## Saída da consulta da Oficina
```text
T1 alta
T4 baixa
T6 alta
```
T3 foi excluído por estar `fechado`. T2 e T5 foram excluídos por serem do Laboratório.

## Saída da consulta do Laboratório
```text
T2 media
T5 media
```

## Critérios de aceite

| ID | Resultado | Motivo |
|---|---|---|
| C1 | Passou | A Oficina deu exatamente `T1 alta`, `T4 baixa`, `T6 alta`, nessa ordem. T1 soma 3+2=5 (alta), T4 soma 1+1=2 (baixa) e T6 soma 2+3=5 (alta). |
| C2a | Passou | T6 soma 2+3=5, que é ≥ 5, então a linha `T6 alta` aparece na Oficina. |
| C2b | Passou | T5 soma 2+2=4, que está na faixa 3 ou 4, então a linha `T5 media` aparece no Laboratório. |
| C2c | Passou | T2 soma 1+2=3, que já é `media`. A saída do Laboratório é exatamente `T2 media`, `T5 media`. |
| C3 | Passou | Na Oficina, T3 (`fechado`, R2) não aparece. T2 e T5 também não aparecem, porque são do Laboratório (R3). |
| C4 | Passou | T4 está `em_andamento`, que é ativo (R2). Soma 1+1=2, então a linha `T4 baixa` está presente. |

## Os três casos do CLAUDE.md
- **Normal:** a Oficina deu `T1 alta`, `T4 baixa`, `T6 alta`. Passou.
- **Fronteira:** T6 saiu `alta` (2+3=5) e T5 saiu `media` (2+2=4). Passou.
- **Exclusão:** T3 não aparece. Na Oficina, T2 e T5 também não aparecem. Passou.

## Dúvida
Dúvida: falta a regra para o departamento sem nenhum chamado ativo. A especificação adota "lista vazia" por ora e diz que isso precisa de confirmação do responsável. T1 a T6 não permitem conferir esse caso, porque os dois departamentos têm chamados ativos. Não incluí esse caso nos critérios acima.

