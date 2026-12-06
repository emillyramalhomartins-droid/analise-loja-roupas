# Análise de dados de uma loja de roupas online

**Participante:** Emilly Ramalho Martins

## Objetivo
Analisar pedidos de uma loja de roupas online, investigando o faturamento por canal, o desempenho mensal e a diferença entre os valores médios de pedidos com e sem utilização de cupom.

## Perguntas investigadas
1. Qual canal de venda apresenta o maior faturamento?
2. Em qual mês ocorreu o maior faturamento?
3. O valor médio dos pedidos de clientes que utilizaram cupom é diferente do valor médio dos pedidos de clientes que não utilizaram cupom?

## Arquivos
- `dados/loja_roupas_online.csv`: planilha original, preservada sem alterações.
- `analise_loja_roupas.ipynb`: notebook com preparação, análises, gráficos, teste de hipótese, análise de sensibilidade e conclusões.

## Como executar
Abra o notebook no Google Colab ou Jupyter. Mantenha a pasta `dados` no mesmo diretório do notebook e execute as células em ordem.

## Observações sobre os dados
A base original possui 428 linhas e 8 colunas. O notebook identifica 8 linhas totalmente duplicadas e as remove apenas da cópia utilizada nas análises. Valores ausentes na coluna de avaliação são mantidos como ausentes. Dois pedidos acima de R$ 1.000,00 são investigados em uma análise de sensibilidade, sem alteração da planilha original.
