# Decisão de contexto

Tarefa: para uma pessoa da Oficina, listar os chamados ativos que ela pode ver, com ID e prioridade, na ordem de entrada. É a pergunta fixa de `apoio/protocolo-contexto.md`.

Modelo/configuração: Claude Code CLI 2.1.332, `claude -p --output-format json --allowedTools Read`. Modelo A = `claude-sonnet-5-5`; modelo B = `claude-haiku-5-5`. Execuções em 27/11/2026.

> Aula 5 não cursada. As 8 execuções foram feitas na Atividade 2, seguindo o protocolo da aula: uma cópia da pasta fora do kit e uma conversa nova por condição. As notas Q1 a Q4 são minhas, dadas contra `caso/regras.md`.

| Item | Incluí ou retirei? | Posição | Motivo |
|---|---|---|---|
| R1 (prioridade) | incluí | 1º | sem ela não há prioridade (Q3) |
| R2 (estados ativos e ordem) | incluí | 2º | sem ela T3 e T4 ficam errados (Q2) |
| R3 (visibilidade) | incluí | 3º | sem ela a tarefa fica incompleta: na `minima`, os dois modelos pararam para pedir a regra (Q4 = 0) |
| Dados T1 a T6 | incluí | por último, depois das regras | é sobre eles que as regras são aplicadas |
| 24 notas sem relação | retirei | — | não mudaram a qualidade, aumentaram o tamanho do arquivo 7 vezes e o custo no Sonnet subiu de 0,0621 para 0,0699 USD |

## Evidência

Mesma pergunta e mesmos critérios Q1 a Q4. Qualidade vai de 0 a 4. O tamanho é o do `entrada.md`, segundo `experimentos/tamanhos.md`. Tempo, tokens e custo foram copiados do JSON de cada execução (`evidencias/contexto-execucoes.md`). O custo é o preço de lista informado pela CLI, não a cobrança da conta.

| Condição | Tamanho (caracteres) | Modelo | Qualidade | Concluída? | Tempo (s) | Tokens totais | Custo (USD) |
|---|---:|---|---:|---|---:|---:|---:|
| minima | 588 | A | 3 | não | 5,0 | 58.611 | 0,0617 |
| completa | 725 | A | 4 | sim | 4,7 | 58.694 | 0,0621 |
| invertida | 725 | A | 4 | sim | 5,1 | 58.749 | 0,0626 |
| ruido | 5.348 | A | 4 | sim | 4,1 | 60.661 | 0,0699 |
| minima | 588 | B | 3 | não | 6,9 | 92.978 | 0,0042 |
| completa | 725 | B | 4 | sim | 5,9 | 61.227 | 0,0039 |
| invertida | 725 | B | 4 | sim | 5,7 | 92.882 | 0,0041 |
| ruido | 5.348 | B | 4 | sim | 5,3 | 94.949 | 0,0045 |

**Minima:** os dois modelos apontaram a falta de R3, o que vale Q1. Depois, mostraram uma lista *supondo* "chamados do próprio departamento" e avisaram que era suposição. Pelo protocolo, uma suposição não conta como regra: Q4 = 0 e a tarefa fica incompleta.

**Completa, invertida e ruido:** os dois modelos deram `T1 alta`, `T4 baixa`, `T6 alta`.

## Escolha e limite

**Escolha:** o contexto `completa`, com R1, R2 e R3 seguidos dos dados. É o menor contexto que concluiu a tarefa nos dois modelos.
- **Fica:** R3. Sem ela, a tarefa não se conclui.
- **Sai:** as notas sem relação. Não melhoraram a qualidade e aumentaram o tamanho e o custo.
- **Ordem:** a ordem dos blocos não mudou o resultado aqui, porque a `invertida` teve a mesma qualidade. Mantenho as regras antes dos dados porque assim fica mais fácil de ler e de revisar.

**Limites:**
- foi 1 execução por condição e modelo, ou seja, 8 pontos: é uma tendência local, sem medir variação;
- a maior parte dos tokens vem do contexto fixo da própria CLI (cerca de 58 mil no Sonnet), e não do `entrada.md`. Por isso a diferença de 4.600 caracteres entre `completa` e `ruido` aparece pequena nos tokens;
- o tempo inclui a rede, porque é a duração informada pela CLI;
- o custo é preço de lista, e o caso é pequeno e fácil.

Não posso concluir que o ruído é inofensivo em tarefas maiores.
