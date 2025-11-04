# Análise Estratégica de Gêneros na Steam
**Projeto de Análise de Dados - Luciano Andrade**

Este projeto é uma análise do mercado de jogos na Steam, desenvolvido para demonstrar o ciclo completo de vida de um projeto de dados.

## A Pergunta Principal (O Objetivo)

> "Qual é o perfil de um gênero de 'sucesso' na Steam? Analisando a relação entre a saturação do mercado (quantidade), o preço (valor) e a satisfação do jogador (avaliações)

## Tecnologias Utilizadas
* **Linguagem:** Python
* **Análise e Limpeza:** Pandas
* **Banco de Dados:** SQLite (para simulação de pipeline e consultas SQL)
* **Visualização:** Seaborn e Matplotlib
* **Versionamento:** Git e GitHub

## O Processo
A análise seguiu um pipeline de ETL (Extração, Transformação, Carga) e Análise em 4 etapas:

1.  **Extração:** Carregamento do dataset `steam.csv`.

2.  **Transformação (Limpeza):** Esta foi a etapa mais crítica.
    * **Limpeza de Gêneros:** A coluna `genres` (ex: "Action;Indie") foi transformada usando `pandas.explode()`, criando uma linha para cada gênero de cada jogo.
    * **Filtro de Relevância:** Foram removidas categorias que não são gêneros de jogos (ex: "Web Publishing", "Animation & Modeling") e tags de conteúdo muito explicitas (ex: "Nudity", "Gore") para garantir a integridade da análise.

3.  **Carga (Load):** O DataFrame limpo foi carregado em um banco de dados SQLite (`steam_analysis.db`).

4.  **Análise (Query):** Todas as perguntas foram respondidas usando consultas SQL (`GROUP BY`, `HAVING`, `AVG`) e cálculos estatísticos (Mediana) com Pandas.

## Análise e insights

A análise foi dividida em três partes para responder à pergunta principal.

### 1: Saturação do Mercado (Quais gêneros são mais frequentes?)

* **Pergunta:** Onde está a maior competição?
* **Insight:** "Indie", "Action" e "Casual" dominam a plataforma, respondendo pela vasta maioria dos jogos disponíveis.

![Gráfico de Frequência de Gêneros](images/grafico_01_frequencia.png)

### 2: Satisfação do jogador (Quais gêneros tem maior proporção de avaliações positivas?)

* **Insight:** Após filtrar por gêneros com volume estatístico relevante (usando `HAVING COUNT > 100`), "Casual", "Indie" e "Adventure" são os gêneros com as maiores taxas de aprovação média, mostrando que, apesar da saturação, eles entregam qualidade.

![Gráfico de Qualidade Média](images/grafico_02_qualidade.png)

### 3: Valor percebido (Qual o preço dos gêneros?)

* **Pergunta:** Qual o perfil de preço de um gênero?
* **Insight:** Para evitar outliers, foi usado um Boxplot para analisar a mediana. Gêneros como "Sports" e "Action" têm um preço mediano significativamente mais alto, enquanto "Indie" e "Casual" se concentram na faixa de preço mais baixa.

![Gráfico de Distribuição de Preços](images/grafico_03_preco_boxplot.png)

## Conclusão:

O gráfico final (um Scatter Plot) une as três análises e responde à nossa pergunta principal.

* **Eixo Y:** Qualidade (proporção de avaliações positivas)
* **Eixo X:** Valor (Preço Mediano)
* **Tamanho da Bolha:** Saturação (Volume de Jogos)

![Gráfico de Dispersão Final](images/grafico_04_final_scatter.png)

### Insights Finais:
1.  **Mercado de Custo-Benefício (Topo-Esquerda):** "Casual" e "Indie" são os pilares da Steam. São baratos, têm um volume gigantesco e as maiores taxas de aprovação média.
2.  **Mercado um pouco mais caro (Meio-Direita):** Gêneros como "RPG", "Strategy" e "Simulation", apesar de terem um preço mediano visivelmente mais elevado, conseguem manter uma taxa de aprovação muito alta, entregando uma qualidade satisfatória para seus jogadores.
3.  **O Ponto Fora da Curva (Baixo-Direita):** "Massively Multiplayer" (MMO) se destaca negativamente, apresentando um dos preços medianos mais altos e, ao mesmo tempo, a menor taxa de satisfação média entre os gêneros analisados.