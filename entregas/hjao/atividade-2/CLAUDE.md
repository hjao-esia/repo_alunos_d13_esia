# Instruções do projeto Fila Clara

## Finalidade
Listar os chamados que uma pessoa pode ver e classificar a prioridade deles, para as áreas Oficina e Laboratório. Dados fictícios.

## Fontes e convenções
- A fonte das regras é `caso/regras.md` (R1 a R4). As decisões do responsável estão em `caso/decisoes-confirmadas.md`. Os dados estão em `caso/chamados.json`. O que a tarefa pede está em `especificacao.md`.
- Prioridade (R1): soma de impacto + urgência; ≥ 5 é `alta`, 3 ou 4 é `media` e 2 é `baixa`. Escreva `media` sem acento.
- Ativo (R2): estado `aberto` ou `em_andamento`. Mantenha a ordem da lista recebida.
- Visibilidade (R3): cada pessoa vê só os chamados do próprio departamento. Use os nomes como no JSON: `Oficina` e `Laboratório`.
- Formato da saída: uma linha `ID prioridade` por chamado.

## Como conferir
Antes de entregar, confira estes três casos com `caso/chamados.json`:
1. Normal: a consulta da Oficina dá exatamente `T1 alta`, `T4 baixa`, `T6 alta`.
2. Fronteira: T6 (2+3=5) sai `alta`, e T5 (2+2=4) sai `media`.
3. Exclusão: T3 (`fechado`) não aparece. Na consulta da Oficina, também não aparecem T2 nem T5, que são do Laboratório.

Diga quais arquivos leu e o resultado de cada caso.

## Limites
- Não altere nada em `caso/`.
- Não crie regra nova: não há prazo de atendimento, administrador com acesso geral, e-mail, banco de dados nem autenticação.
- Não leia arquivos fora desta pasta. Não use dados reais de pessoas ou clientes.

## Quando faltar informação
Escreva "Dúvida:" e diga qual regra falta. Não suponha. Uma sugestão sua deve aparecer como "Sugestão:", separada do que as regras exigem.

## Manutenção
Responsável: Heitor Jose Andrade de Oliveira. Revise este arquivo quando `caso/regras.md` mudar ou quando um dos três casos de "Como conferir" falhar.
