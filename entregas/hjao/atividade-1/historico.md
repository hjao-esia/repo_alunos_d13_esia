# Histórico de mudanças

| Versão | Data e responsável | O que mudou | Por que mudou | Quem revisou | O que foi conferido depois |
|---|---|---|---|---|---|
| v1 | 07/11/2026 · rascunho C (simulação, Plano B) | Versão inicial: "ativos são apenas abertos", administrador vê tudo, alta em 2h | Demanda A: "ver os chamados que ainda precisam de atenção" | crítica pelos critérios (simulação) | Devolutiva D1 a D4 em `evidencias.md`: 3 "não passou" e 1 "não foi possível conferir" |
| v2 | 27/11/2026 · hjao | **Ativo passa a ser `aberto` ou `em_andamento` (R2), com o novo critério C4 (T4 aparece).** Saem o administrador e o prazo. Entram o formato de saída, o departamento de quem consulta (R3), os critérios C1 a C4 e as Partes 1 e 2. | Devolutiva D1 (T4 ficava fora, contra R2), D2 e D3 (requisitos inventados) e D4 (nada conferível) | hjao + revisão do Claude Code | C4 conferido: T4 aparece como `T4 baixa` (soma 2). C1 a C3 e as Partes 1 e 2 também passaram. Tudo calculado pelas regras sobre `chamados.json` (`evidencias.md`, seção 2) |

A v1 está guardada em `especificacao-v1.md`, e o controle de versão do repositório guarda os textos anteriores.

## Sugestões da revisão pelo Claude Code
Revisão feita com o pedido do enunciado. Ela não achou nenhuma regra contradita pela v2.

- **Aceita:** dividir o C2 em C2a (Oficina, T6 soma 5) e C2b (Laboratório, T5 soma 4).
  - Motivo: o C2 juntava duas consultas numa só linha. Se uma passasse e a outra falhasse, não daria para marcar passou ou não passou.
  - Conferido antes de aceitar: as duas somas pela R1 (5 → `alta`, 4 → `media`).
  - Também aceitei: trocar "ordem de entrada" por "ordem da lista recebida" (expressão de R2), copiar o texto da decisão A, fixar a grafia do departamento e o formato da linha, e dizer como comparar a saída obtida.
- **Rejeitada:** citar R4 nas entradas.
  - Motivo: R4 trata de testes e documentação. Esta especificação define uma consulta, e os critérios já citam R1, R2 e R3 diretamente. Seria texto a mais sem mudar nenhuma conferência.
  - Também deixei de fora: levar as somas 3 e 2 para os critérios de aceite. Elas já estão no critério da Parte 2, e repetir ocuparia espaço do limite de 2 páginas.
