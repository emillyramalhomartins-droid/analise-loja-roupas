# Análise de dados de uma loja de roupas online

**Participante:** Emilly Ramalho Martins

## Objetivo
Analisar os dados de pedidos de uma loja de roupas online, investigando o faturamento por canal, o desempenho mensal e a diferença entre os valores médios de pedidos com e sem utilização de cupom.

## Perguntas investigadas
1. Qual canal de venda apresenta o maior faturamento?
2. Em qual mês ocorreu o maior faturamento?
3. O valor médio dos pedidos de clientes que utilizaram cupom é diferente do valor médio dos pedidos de clientes que não utilizaram cupom?

## Arquivos
- `dados/loja_roupas_online.csv`: base original, preservada sem alterações.
- `analise_loja_roupas.ipynb`: notebook com carregamento, preparação, análises, gráficos, teste de hipótese e conclusões.

## Como executar
Abra `analise_loja_roupas.ipynb` no Google Colab ou Jupyter. Preserve a pasta `dados` no mesmo diretório do notebook e execute todas as células em ordem.

## Observações sobre os dados
A base original possui 428 linhas e 8 colunas. O notebook identifica 8 linhas totalmente duplicadas e as remove apenas da cópia utilizada nas análises. Valores ausentes em avaliações são mantidos como ausentes. Dois pedidos com valores acima de R$ 1.000,00 são investigados em uma análise de sensibilidade, sem alteração da base original.
