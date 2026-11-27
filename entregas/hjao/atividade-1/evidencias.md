# Evidências (anexo)

> **SIMULAÇÃO (Plano B).** Não houve execução por colega na aula 3. A devolutiva abaixo é a crítica do rascunho C pelos critérios da atividade, como pede `apoio/contingencia.md`. Limite: analisei uma simulação e não medi a execução de um colega.

## 1. Devolutiva da v1 (simulação)

A v1 foi lida e conferida contra `caso/regras.md` e a decisão A.

| Ponto | Trecho da v1 | Tipo | Resultado |
|---|---|---|---|
| D1 | "Ativos são apenas chamados abertos." | erro de regra | **não passou**. R2 diz que ativo é `aberto` ou `em_andamento`. Com a v1, T4 (`em_andamento`, Oficina) ficaria fora da lista. |
| D2 | "Uma pessoa administradora pode consultar todas as áreas." | requisito inventado | **não passou**. Contradiz R3, e `regras.md` diz que não há administrador com acesso geral. |
| D3 | "Os de alta prioridade serão atendidos em duas horas." | requisito inventado | **não passou**. Não há regra de prazo de atendimento. |
| D4 | (ausente) formato de saída, ordem, departamento de quem consulta e cálculo da prioridade | informação ausente | **não foi possível conferir**. A v1 não tem critérios de aceite nem diz o que deve sair. |

## 2. Conferência dos critérios da v2

Método: **inspeção manual contra `regras.md`**, com o cálculo refeito por um script Python curto que lê `caso/chamados.json` e aplica R1, R2 e R3 (executado em 27/11/2026). Saída obtida:

```text
Oficina      [('T1', 5, 'alta'), ('T4', 2, 'baixa'), ('T6', 5, 'alta')]
Laboratório  [('T2', 3, 'media'), ('T5', 4, 'media')]
```

O script confere que **o resultado esperado de cada critério está certo pelas regras**. Ainda não há uma implementação que gere a saída. Por isso, "passou" abaixo significa: o critério tem entrada, resultado e forma de conferir, e o valor esperado bate com as regras.

| Critério | Esperado na v2 | Obtido pelas regras | Passou? |
|---|---|---|---|
| C1 (normal) | `T1 alta`, `T4 baixa`, `T6 alta` | T1 alta, T4 baixa, T6 alta | passou |
| C2a (fronteira) | T6 soma 5 → `T6 alta` | T6 5 alta | passou |
| C2b (fronteira) | T5 soma 4 → `T5 media` | T5 4 media | passou |
| C3 (exclusão) | sem T3, T2 e T5 na consulta da Oficina | lista da Oficina sem T2, T3 e T5 | passou |
| C4 (estado) | T4 aparece como `T4 baixa` | T4 presente, soma 2, baixa | passou |
| Parte 1 | Oficina → T1, T4, T6; Laboratório → T2, T5 | igual | passou |
| Parte 2 | T4 baixa, T1 alta, T2 media | igual | passou |

## 3. Revisão pelo Claude Code

Pedido usado, o do enunciado: "Leia especificacao-v2.md e caso/regras.md. Aponte critérios que outra pessoa não conseguiria conferir e regras que a especificação contradiz. Separe problema confirmado de sugestão. Não altere arquivos."

Resultado, resumido do que o Claude Code respondeu em 27/11/2026:

- **Regras contraditas:** nenhuma. A revisão refez as contas de T1 a T6, e os resultados esperados batem com R1, R2 e R3.
- **Problemas confirmados:**
  1. "Como vou conferir" explicava a conta, mas não dizia como comparar a saída obtida;
  2. "saída exata" sem separador ou formato fixo;
  3. C2 juntava duas consultas;
  4. a decisão A era citada sem o texto dela;
  5. faltava a grafia do departamento.
- **Sugestões:**
  6. anotar que a lista vazia não acontece com os dados de T1 a T6;
  7. citar R4;
  8. usar "ordem da lista recebida", como em R2;
  9. levar as somas 3 e 2 para os critérios.

Os pontos de 1 a 5 e o 8 foram aplicados na v2 final. As decisões sobre o 7 e o 9 estão em `historico.md`. O ponto 6 ficou só como observação: a dúvida já está registrada na v2. A conferência da seção 2 vale para a v2 final.
