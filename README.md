# Dashboard Comercial | Power BI

**Projeto de Business Intelligence — Digital College**  
**Autor:** Gabriel de Aguiar Cavalcante

## Sobre o projeto

Desenvolvi este dashboard comercial no **Power BI** com o objetivo de transformar dados de vendas e recebimentos em informações úteis para a análise de resultados e a tomada de decisões. Estruturei o relatório em cinco páginas interativas, contemplando indicadores financeiros, rentabilidade de produtos, desempenho de vendedores, distribuição geográfica e detalhamento das operações.

O projeto reúne modelagem de dados, criação de relacionamentos, elaboração de medidas com **DAX** e desenvolvimento de visualizações com filtros e navegação entre páginas.

## Tecnologias e recursos

- **Power BI Desktop** — modelagem e construção dos relatórios.
- **DAX (Data Analysis Expressions)** — tabelas calculadas, indicadores e medidas analíticas.
- **Modelagem dimensional** — organização de tabelas fato e dimensões.
- **Power BI Service** — publicação do relatório no meu espaço de trabalho.
- **Visualizações interativas** — cartões, gráficos, mapa, tabelas e segmentações de dados.

## Páginas do dashboard

### 1. Visão Geral

![Visão Geral](Imagens/Página-1.png)

Nesta página, consolidei os principais resultados da operação comercial: **receita, lucro estimado, margem, número de vendas, ticket médio e clientes ativos**. Também incluí um comparativo entre pessoas físicas e jurídicas, evolução mensal da receita, faturamento por categoria, distribuição por forma de pagamento e indicadores da situação das parcelas.

### 2. Produtos — Liquidez × Rentabilidade

![Produtos — Liquidez × Rentabilidade](Imagens/Página-2.png)

Desenvolvi uma análise que compara a **frequência de vendas dos produtos** com sua **margem de lucro**. Utilizei medidas DAX para estabelecer referências de frequência e margem e classificar produtos como **Estrela, ATENÇÃO, Nicho rentável e Cauda**. Adicionei ainda a medida **Oportunidade Teorica**, que estima um cenário de ganho potencial caso determinados produtos alcancem a margem de referência.

> Neste projeto, a expressão *liquidez comercial* se refere à frequência de vendas, não à liquidez financeira ou ao giro efetivo de estoque. A oportunidade teórica é uma simulação, não uma previsão garantida.

### 3. Performance dos Vendedores

![Performance dos Vendedores](Imagens/Página-3.png)

Criei visualizações para comparar vendedores por **receita, lucro, margem, ticket médio e volume de vendas**. A página inclui gráficos de barras, uma tabela de indicadores e um gráfico de dispersão, permitindo examinar perfis de desempenho sob diferentes critérios.

### 4. Atuação Comercial por Geografia

![Atuação Comercial por Geografia](Imagens/Página-4.png)

Organizei a análise geográfica com um **mapa**, gráficos de receita por estado e por cidade e uma tabela de clientes cadastrados e compradores. Calculei a **penetração percentual** da base de clientes e os **cadastros sem compra registrada**, com o objetivo de identificar concentrações comerciais e pontos que merecem investigação.

### 5. Detalhamento de Vendas

![Detalhamento de Vendas](Imagens/Página-5.png)

Preparei uma página para consultar os **itens das notas fiscais**, com informações sobre data, cliente, vendedor, produto, categoria, quantidade e receita. As segmentações permitem filtrar os registros por vendedor, produto, categoria, estado, tipo de cliente e período.

## Principais indicadores do conjunto analisado

| Indicador | Resultado aproximado |
|---|---:|
| Receita total | R$ 88,56 milhões |
| Lucro bruto estimado | R$ 23,07 milhões |
| Margem | 26,05% |
| Vendas (notas fiscais distintas) | 25.391 |
| Ticket médio | R$ 3.487,95 |
| Clientes compradores | 1.000 |
| Oportunidade teórica de melhoria de margem | R$ 2,683 milhões |

Os indicadores representam o **período histórico de 2015 a 2017**. O lucro utiliza os custos disponíveis no modelo e não deve ser interpretado como lucro líquido contábil.

## Modelagem dos dados

Estruturei o modelo utilizando duas tabelas fato e dimensões relacionadas:

| Tabela | Finalidade |
|---|---|
| `fato_vendas` | Itens vendidos, quantidades e valores |
| `fato_recebimentos` | Parcelas e situações financeiras |
| `dim_cliente` | Clientes e informações geográficas |
| `dim_produto` | Produtos e categorias |
| `dim_vendedor` | Identificação dos vendedores |
| `dim_forma_pagamento` | Formas de pagamento |
| `dCalendario` | Datas, meses, anos e trimestres |
| `_Medidas` | Organização das medidas DAX |

Criei a tabela **`dCalendario`** em DAX para apoiar análises temporais e organizei as medidas na tabela **`_Medidas`**, facilitando a manutenção do relatório.

## Medidas e códigos DAX

Documentei as **29 medidas DAX** e a tabela calendário em arquivos separados por assunto:

| Arquivo | Conteúdo |
|---|---|
| [`01_indicadores_comerciais.dax`](dax/01_indicadores_comerciais.dax) | Receita, custo, lucro, margem, vendas, quantidade, clientes ativos e ticket médio |
| [`02_indicadores_financeiros.dax`](dax/02_indicadores_financeiros.dax) | Parcelas liquidadas, em aberto, atrasadas e canceladas |
| [`03_analise_temporal.dax`](dax/03_analise_temporal.dax) | Receita do ano anterior e crescimento percentual |
| [`04_produtos_rentabilidade.dax`](dax/04_produtos_rentabilidade.dax) | Classificação de produtos, mediana, margem de referência e oportunidade teórica |
| [`05_performance_vendedores.dax`](dax/05_performance_vendedores.dax) | Rankings por receita e lucro e participação dos vendedores |
| [`06_clientes_geografia.dax`](dax/06_clientes_geografia.dax) | Clientes cadastrados, penetração, cadastros sem compra e receita por cliente |
| [`07_tabela_calendario.dax`](dax/07_tabela_calendario.dax) | Definição da tabela calculada `dCalendario` |

Os arquivos `.dax` documentam as expressões utilizadas; no Power BI, cada medida deve ser criada individualmente em **Modelagem → Nova medida**, enquanto a tabela calendário é criada em **Modelagem → Nova tabela**.

## Como explorar o projeto

O arquivo **[`Dashboard_ProjetoFinal_DC.pbix`](Dashboard_ProjetoFinal_DC.pbix)** pode ser aberto no **Power BI Desktop**, caso esteja disponível neste repositório. Também é possível conhecer o relatório por meio das cinco imagens exibidas acima e consultar os códigos DAX na pasta [`dax/`](dax/).

## Considerações

Meu principal objetivo foi construir uma visão integrada do desempenho comercial, indo além do faturamento total para investigar **rentabilidade, frequência de vendas, desempenho individual e distribuição territorial**. Os resultados apresentados são referentes à base histórica analisada e devem ser interpretados de acordo com suas limitações.
