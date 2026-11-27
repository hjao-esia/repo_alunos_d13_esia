# Evidências: técnicas (caso P1 a P4)

Execuções reais com Claude Code CLI 2.1.332 (`claude -p --output-format json --allowedTools Read`), em 27/11/2026, cada uma numa conversa nova, numa cópia da pasta fora do kit. Números copiados do JSON de cada execução (pasta `brutos/`). Tokens = entrada + saída + cache (escrita e leitura). Custo = `total_cost_usd` informado pela CLI, em preço de lista; não é cobrança medida da conta.

| Execução | Modelo | Tempo (s) | Tokens totais | Tokens de saída | Custo (USD) | Chamadas |
|---|---|---:|---:|---:|---:|---:|
| A-sonnet-1 | Sonnet 5.5 (claude-sonnet-5-5) | 2.9 | 58214 | 180 | 0.0588 | 1 |
| A-sonnet-2 | Sonnet 5.5 (claude-sonnet-5-5) | 2.7 | 58274 | 240 | 0.0594 | 1 |
| B-sonnet-1 | Sonnet 5.5 (claude-sonnet-5-5) | 2.5 | 58363 | 181 | 0.0591 | 1 |
| B-sonnet-2 | Sonnet 5.5 (claude-sonnet-5-5) | 3.6 | 58321 | 139 | 0.0587 | 1 |
| C-sonnet-1 | Sonnet 5.5 (claude-sonnet-5-5) | 4.5 | 90453 | 329 | 0.0676 | 2 |
| C-sonnet-2 | Sonnet 5.5 (claude-sonnet-5-5) | 5.5 | 90408 | 283 | 0.0672 | 2 |
| A-haiku-1 | Haiku 5.5 (claude-haiku-5-5) | 3.6 | 92208 | 502 | 0.0039 | 1 |
| A-haiku-2 | Haiku 5.5 (claude-haiku-5-5) | 3.2 | 92185 | 483 | 0.0039 | 1 |
| B-haiku-1 | Haiku 5.5 (claude-haiku-5-5) | 3.6 | 92566 | 600 | 0.0039 | 1 |
| B-haiku-2 | Haiku 5.5 (claude-haiku-5-5) | 4.1 | 92596 | 670 | 0.0040 | 1 |
| C-haiku-1 | Haiku 5.5 (claude-haiku-5-5) | 5.4 | 125735 | 774 | 0.0046 | 2 |
| C-haiku-2 | Haiku 5.5 (claude-haiku-5-5) | 6.4 | 126053 | 900 | 0.0047 | 2 |

Na técnica C, tempo e tokens somam os dois pedidos. O custo é o `total_cost_usd` da segunda chamada: pela conta (1ª chamada + parte da 2ª), ele parece já acumular a sessão inteira; por isso não somei, para não contar duas vezes.

## Respostas (na C, a resposta final, após a revisão)

### A-sonnet-1

```text
Soma: P1=2 (baixa), P2=3 (media), P3=5 (alta), P4=6 (alta).

| ID | prioridade |
|---|---|
| P1 | baixa |
| P2 | media |
| P3 | alta |
| P4 | alta |
```

### A-sonnet-2

```text
| ID | prioridade |
|---|---|
| P1 | baixa |
| P2 | media |
| P3 | alta |
| P4 | alta |
```

### B-sonnet-1

```text
| ID | prioridade |
|---|---|
| P1 | baixa |
| P2 | media |
| P3 | alta |
| P4 | alta |
```

### B-sonnet-2

```text
| ID | prioridade |
|---|---|
| P1 | baixa |
| P2 | media |
| P3 | alta |
| P4 | alta |
```

### C-sonnet-1

```text
| ID | prioridade |
|---|---|
| P1 | baixa |
| P2 | media |
| P3 | alta |
| P4 | alta |
```

### C-sonnet-2

```text
| ID | prioridade |
|---|---|
| P1 | baixa |
| P2 | media |
| P3 | alta |
| P4 | alta |
```

### A-haiku-1

```text
| ID | prioridade |
|---|---|
| P1 | baixa |
| P2 | media |
| P3 | alta |
| P4 | alta |
```

### A-haiku-2

```text
| ID | prioridade |
|---|---|
| P1 | baixa |
| P2 | media |
| P3 | alta |
| P4 | alta |
```

### B-haiku-1

```text
| ID | prioridade |
|---|---|
| P1 | baixa |
| P2 | media |
| P3 | alta |
| P4 | alta |
```

### B-haiku-2

```text
| ID | prioridade |
|---|---|
| P1 | baixa |
| P2 | media |
| P3 | alta |
| P4 | alta |
```

### C-haiku-1

```text
| ID | prioridade |
|---|---|
| P1 | baixa |
| P2 | media |
| P3 | alta |
| P4 | alta |
```

### C-haiku-2

```text
ID | prioridade
--- | ---
P1 | baixa
P2 | media
P3 | alta
P4 | alta
```

