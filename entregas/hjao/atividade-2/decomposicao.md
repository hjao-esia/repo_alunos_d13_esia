# Dividir o trabalho

Objetivo do conjunto: entregar a lista de chamados ativos do departamento de quem consulta, com prioridade, conferida pelos critérios de `especificacao.md` (demanda A).

> Aula 4 não cursada, e a prática dela usava a demanda D. Esta decomposição foi escrita na Atividade 2 para a mesma tarefa da especificação, para que as partes se liguem aos critérios C1 a C4.

| Unidade | Entrada | Saída | Critério de aceite | Depende de | Quem confere |
|---|---|---|---|---|---|
| U1 Filtrar | `caso/chamados.json` + departamento (`Oficina` ou `Laboratório`) | `u1-saida.md`: IDs ativos do departamento, um por linha, na ordem da lista recebida | Oficina → `T1, T4, T6`; Laboratório → `T2, T5`. T3 (`fechado`) nunca aparece (R2, R3) | nenhuma | quem escreveu a especificação, por inspeção contra a tabela de `caso/regras.md` |
| U2 Classificar | `u1-saida.md` + impacto e urgência de cada ID em `chamados.json` | `u2-saida.md`: linhas `ID prioridade`, na mesma ordem de `u1-saida.md` | T4 (1+1=2) → `baixa`; T2 (1+2=3) → `media`; T5 (2+2=4) → `media`; T1 e T6 (soma 5) → `alta` (R1) | U1 | revisor: refaz as somas de R1 à mão |
| U3 Conferir | `u2-saida.md` + critérios C1 a C4 de `especificacao.md` | `verificacao.md`: cada critério marcado como passou ou não passou, com o motivo | todos os critérios marcados; cada "não passou" aponta a linha da saída que falhou | U2 | responsável pela entrega, que assina a verificação |

## Passagem entre unidades
- U1 → U2: o arquivo `u1-saida.md`, só com IDs, um por linha. U2 não refiltra: se um ID não estiver ali, ele não entra.
- U2 → U3: o arquivo `u2-saida.md`, no formato final da especificação (`ID prioridade`, separados por um espaço). U3 compara esse arquivo, sem recalcular nada.

## Decisão humana
**Dúvida:** o que U1 entrega quando o departamento não tem nenhum chamado ativo. A especificação adota "lista vazia" por ora. Quem decide é o responsável pela fila (decisão A, em `caso/decisoes-confirmadas.md`). Os dados T1 a T6 não exercitam esse caso.

## Teste do corte
Não houve outro grupo, porque a aula 4 não foi cursada. Como substituto, a verificação executou a especificação inteira num diretório limpo, com o Claude Code CLI e o Sonnet 5.5 (`verificacao.md`).
- O modelo produziu as saídas intermediárias das Partes 1 e 2 e as conferiu pelos critérios próprios: Oficina `T1, T4, T6`, Laboratório `T2, T5`, e T4 `baixa`, T2 `media`, T1 `alta`.
- Não apontou nenhuma lacuna de passagem, só a dúvida da lista vazia acima.

**Limite:** quem executou as duas unidades foi a mesma execução, não uma pessoa ou um grupo diferente. Por isso o teste mostra que o conteúdo basta, mas não que a passagem entre pessoas funciona.
