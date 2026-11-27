# Histórico de mudanças

Artefato versionado: a especificação da demanda A. Os textos de cada versão estão em `v1/especificacao.md`, `v2/especificacao.md` e `v3/especificacao.md`, e também no histórico Git do repositório.

| Versão | Data e responsável | O que mudou | Por que mudou | Quem revisou | O que foi conferido depois |
|---|---|---|---|---|---|
| v1 | 07/11/2026 · rascunho C de `apoio/contingencia.md` (simulação, Plano B; aula 3 não cursada) | Versão inicial: "ativos são apenas abertos", administrador vê tudo, alta em 2h | Demanda A: "ver os chamados que ainda precisam de atenção" | crítica pelos critérios (simulação) | Devolutiva em `atividade-1/evidencias.md`: 3 "não passou" (contra R2, contra R3, prazo inventado) e 1 "não foi possível conferir" |
| v2 | 27/11/2026 · Heitor (Atividade 1) | Ativo passa a ser `aberto` ou `em_andamento` (R2). Saem o administrador e o prazo. Entram o formato de saída, o departamento (R3), os critérios C1, C2a, C2b, C3 e C4 e as Partes 1 e 2 | Devolutiva da v1 (T4 ficava fora; requisitos inventados) e revisão do Claude Code (C2 dividido; decisão A copiada) | Heitor + revisão do Claude Code | C4: `T4 baixa` aparece. Depois, a execução em pasta limpa (`verificacao.md`, coluna "Antes") deu C1 a C4 "passou" |
| v3 | 27/11/2026 · Heitor (Atividade 2) | Novo C2c (T2, soma 3 → `media`). A dúvida da lista vazia passa a dizer por que não é conferível com T1 a T6. Entra a seção "Técnica escolhida". A tabela de partes remete a `decomposicao.md` | A execução da v2 passou, mas citou a dúvida da lista vazia e confirmou que a soma 3, o limite inferior de `media`, só estava nas Partes. Era a sugestão 9 da revisão da Atividade 1, adiada por falta de espaço | Heitor; execução da v2 pelo Claude Code CLI | Mesma execução com a v3 (`verificacao.md`, coluna "Depois"): C1, C2a, C2b, **C2c** (`T2 media`), C3 e C4 passaram |

As duas revisões mudam o conteúdo. v1 → v2 corrige regras e cria os critérios. v2 → v3 acrescenta um critério e a técnica. O `diff` entre as pastas `v2/` e `v3/` mostra essas linhas.
