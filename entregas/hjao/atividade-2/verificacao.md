# Nova conferência após uma mudança

Mudança: especificação v2 → v3 (critério C2c de fronteira inferior, dúvida da lista vazia detalhada e seção da técnica). `CLAUDE.md`, pedido e modelo iguais nas duas execuções. Data: 27/11/2026.

| Caso | Esperado segundo a regra | Antes (v2) | Depois (v3) | Evidência e decisão |
|---|---|---|---|---|
| Normal | Oficina: exatamente `T1 alta`, `T4 baixa`, `T6 alta` (R1, R2, R3) | `T1 alta`, `T4 baixa`, `T6 alta`; C1 passou | igual; C1 passou | saída idêntica à esperada, linha a linha. Mantido |
| Fronteira | T6 (2+3=5) → `alta`; T5 (2+2=4) → `media`; na v3, também T2 (1+2=3) → `media` | `T6 alta` e `T5 media`; C2a e C2b passaram. A soma 3 não era critério de aceite | `T6 alta`, `T5 media` e `T2 media`; C2a, C2b e C2c passaram | a v3 passa a cobrir os dois limites de `media` (3 e 4). Mantido |
| Exclusão | Oficina sem T3 (`fechado`, R2) e sem T2 e T5 (Laboratório, R3) | T2, T3 e T5 ausentes; C3 passou | igual; C3 passou | procurei T2, T3 e T5 na saída da Oficina e não estão lá. Mantido |

**Pedido** (igual antes e depois): "Siga as instruções deste projeto. Execute especificacao.md para a consulta da Oficina e para a consulta do Laboratório. Mostre a saída de cada consulta e marque cada critério de aceite como passou ou não passou, com o motivo. Diga quais arquivos leu. Não altere arquivos."

**Saída:** a resposta completa das duas execuções está em `evidencias/verificacao-execucoes.md`, e o JSON de cada uma está em `evidencias/brutos/`.
- A v2 levou 10,1 s, usou 65.249 tokens e custou 0,0912 USD.
- A v3 levou 9,8 s, usou 65.652 tokens e custou 0,0919 USD (preço de lista informado pela CLI).

**Montagem:** a pasta limpa ficou fora do kit, com `CLAUDE.md`, `especificacao.md` e `caso/` (`regras.md`, `chamados.json`, `decisoes-confirmadas.md`). Os dois runs leram os mesmos 4 arquivos, e o `CLAUDE.md` veio carregado automaticamente.

Origem dos resultados: execução observada, com Claude Code CLI 2.1.332 em `claude -p`, e minha conferência manual de cada linha contra `caso/regras.md`.

Modelo e versão visíveis: `claude-sonnet-5-5`, segundo o campo `modelUsage` do JSON.

Assistência da IA e contribuição pessoal: o Claude Code (sessão de trabalho) ajudou a escrever a v3, os scripts de execução e as tabelas de evidência. Eu escolhi a tarefa, os casos e a técnica, decidi o que entra na v3 e conferi cada resultado contra as regras. As execuções medidas foram feitas por um Claude Code separado, em pasta limpa.

Limite da conferência:
- foi 1 execução por versão, sem medir variação;
- o modelo calculou "à mão" sobre o JSON. Não há programa implementado: a conferência mostra que a especificação é seguida e conferível, e não que um código está correto;
- o caso da lista vazia não foi coberto, porque os dados não o têm;
- não foi testado o modelo B (Haiku) na verificação.
