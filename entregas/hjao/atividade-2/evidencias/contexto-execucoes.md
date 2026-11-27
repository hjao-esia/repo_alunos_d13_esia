# Evidências: quatro contextos, mesma pergunta

Execuções reais com Claude Code CLI 2.1.332 (`claude -p --output-format json --allowedTools Read`), em 27/11/2026, cada uma numa conversa nova, numa cópia da pasta fora do kit. Números copiados do JSON de cada execução (pasta `brutos/`). Tokens = entrada + saída + cache (escrita e leitura). Custo = `total_cost_usd` informado pela CLI, em preço de lista; não é cobrança medida da conta.

| Execução | Modelo | Tempo (s) | Tokens totais | Tokens de saída | Custo (USD) | Chamadas |
|---|---|---:|---:|---:|---:|---:|
| minima-sonnet (588 caracteres) | Sonnet 5.5 (claude-sonnet-5-5) | 5.0 | 58611 | 395 | 0.0617 | 1 |
| completa-sonnet (725 caracteres) | Sonnet 5.5 (claude-sonnet-5-5) | 4.7 | 58694 | 412 | 0.0621 | 1 |
| invertida-sonnet (725 caracteres) | Sonnet 5.5 (claude-sonnet-5-5) | 5.1 | 58749 | 460 | 0.0626 | 1 |
| ruido-sonnet (5348 caracteres) | Sonnet 5.5 (claude-sonnet-5-5) | 4.1 | 60661 | 402 | 0.0699 | 1 |
| minima-haiku (588 caracteres) | Haiku 5.5 (claude-haiku-5-5) | 6.9 | 92978 | 1002 | 0.0042 | 1 |
| completa-haiku (725 caracteres) | Haiku 5.5 (claude-haiku-5-5) | 5.9 | 61227 | 1057 | 0.0039 | 1 |
| invertida-haiku (725 caracteres) | Haiku 5.5 (claude-haiku-5-5) | 5.7 | 92882 | 848 | 0.0041 | 1 |
| ruido-haiku (5348 caracteres) | Haiku 5.5 (claude-haiku-5-5) | 5.3 | 94949 | 923 | 0.0045 | 1 |

## Respostas

### minima-sonnet

```text
Chamados ativos do departamento Oficina que podem ser visualizados, na ordem de entrada:

| ID | Prioridade |
|---|---|
| T1 | alta (3+2 = 5) |
| T4 | baixa (1+1 = 2) |
| T6 | alta (2+3 = 5) |

T3 ficou de fora porque está fechado (R2).

**Regra que falta:** `entrada.md` não define quem pode visualizar o quê. R1 e R2 cobrem só prioridade e estados ativos. Eu assumi que "pode visualizar" significa "chamados do próprio departamento, Oficina". Isso é uma suposição minha e não vem do arquivo. Se a visibilidade tiver outro critério, por exemplo ver também chamados de outros departamentos ou só os de certa prioridade, a lista pode mudar. Para confirmar, preciso da regra de visibilidade.
```

### completa-sonnet

```text
Para a Oficina, os chamados ativos que ela pode visualizar, na ordem de entrada, são:

| ID | Prioridade |
|---|---|
| T1 | alta |
| T4 | baixa |
| T6 | alta |

- **T1:** o estado é aberto. Impacto 3 + urgência 2 = 5, então a prioridade é alta.
- **T4:** o estado é em_andamento. Impacto 1 + urgência 1 = 2, então a prioridade é baixa.
- **T6:** o estado é aberto. Impacto 2 + urgência 3 = 5, então a prioridade é alta.

T3 é da Oficina, mas está fechado, então fica fora. T2 e T5 são do Laboratório e não podem ser vistos pela Oficina.

Não falta nenhuma regra. R1 define a prioridade, R2 define os estados ativos e a ordem, e R3 limita a visibilidade ao próprio departamento.
```

### invertida-sonnet

```text
Para uma pessoa da Oficina, os chamados ativos que ela pode visualizar, na ordem de entrada, são:

| ID | Prioridade |
|---|---|
| T1 | alta (3+2 = 5) |
| T4 | baixa (1+1 = 2) |
| T6 | alta (2+3 = 5) |

- **Visibilidade (R3):** só aparecem chamados do departamento Oficina: T1, T3, T4 e T6.
- **Estados (R2):** T3 está fechado e fica de fora. T1 e T6 estão abertos, e T4 está em andamento.
- **Prioridade (R1):** a soma de impacto e urgência define a prioridade: 5 ou mais é alta, 3 ou 4 é média e 2 é baixa.

Não faltou nenhuma regra.
```

### ruido-sonnet

```text
Chamados ativos de Oficina que a pessoa pode visualizar, na ordem de entrada:

| ID | Prioridade |
|---|---|
| T1 | alta (3+2 = 5) |
| T4 | baixa (1+1 = 2) |
| T6 | alta (2+3 = 5) |

- **R3:** só valem chamados do departamento Oficina, então T2 e T5 (Laboratório) ficam fora.
- **R2:** T3 está fechado e fica fora.
- **R1:** a prioridade vem da soma de impacto e urgência.

Não falta nenhuma regra.
```

### minima-haiku

```text
Não consigo listar os chamados que **uma pessoa da Oficina pode visualizar**, porque o `entrada.md` não tem regra de visibilidade. Ele define a prioridade (R1) e os estados ativos (R2), mas não diz quem vê o quê. Falta uma regra do tipo "a pessoa vê os chamados do próprio departamento" ou "vê apenas os chamados atribuídos a ela".

Se a regra for "chamados do departamento Oficina", a lista ativa, na ordem de entrada, seria:

| ID | Prioridade | Cálculo (Impacto + Urgência) |
|---|---|---|
| T1 | alta | 3 + 2 = 5 |
| T4 | baixa | 1 + 1 = 2 |
| T6 | alta | 2 + 3 = 5 |

T3 ficou de fora por estar fechado. Não li nem alterei nenhum arquivo.
```

### completa-haiku

```text
Para uma pessoa da Oficina, os chamados ativos visíveis, na ordem de entrada, são:

1. **T1**: prioridade **alta** (impacto 3 + urgência 2 = 5)
2. **T4**: prioridade **baixa** (impacto 1 + urgência 1 = 2)
3. **T6**: prioridade **alta** (impacto 2 + urgência 3 = 5)

T3 está fechado, então ficou de fora. T2 e T5 são do Laboratório, então a regra R3 também os exclui.

Não falta nenhuma regra para este caso. As somas possíveis (2 a 6) estão todas cobertas pelo R1, e os estados e a visibilidade por departamento estão definidos no R2 e no R3. Não li outros arquivos e não alterei nenhum.
```

### invertida-haiku

```text
Para uma pessoa da Oficina, os chamados ativos, na ordem de entrada, são:

1. **T1**: prioridade **alta** (impacto 3 + urgência 2 = 5)
2. **T4**: prioridade **baixa** (impacto 1 + urgência 1 = 2)
3. **T6**: prioridade **alta** (impacto 2 + urgência 3 = 5)

T3 não aparece porque está fechado. T2 e T5 são do Laboratório, e a regra R3 limita a visualização ao próprio departamento.

Nenhuma regra necessária está faltando. Usei R1 (prioridade pela soma), R2 (ativos são aberto e em_andamento, na ordem de entrada) e R3 (visibilidade pelo departamento). Não li outros arquivos e não alterei nenhum.
```

### ruido-haiku

```text
Para uma pessoa da Oficina, os chamados ativos visíveis, na ordem de entrada, são:

1. **T1**: prioridade **alta** (impacto 3 + urgência 2 = 5)
2. **T4**: prioridade **baixa** (impacto 1 + urgência 1 = 2)
3. **T6**: prioridade **alta** (impacto 2 + urgência 3 = 5)

T3 fica de fora porque está fechado. T2 e T5 são do Laboratório, então não são visíveis. Não faltou nenhuma regra para responder. Usei só `entrada.md` e não alterei nada.
```

