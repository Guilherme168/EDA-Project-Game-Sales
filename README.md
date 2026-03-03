#  Análise Exploratória de Vendas Globais de Jogos
Projeto de análise exploratória utilizando Python (Pandas) e Power BI com o objetivo de identificar padrões de vendas por região, plataforma, gênero e evolução temporal no mercado global de jogos.

------- 

## Contexto
O mercado de jogos eletronicos passou por diversas transformações ao longo das últimas décadas. Este projeto busca analisar dados históricos de vendas globais para compreender padões regionais, desempenho por gênero e evolução ao longo do tempo.

-------

## Dataset
- Fonte: Kaggle
- Período: 1980-2016
- Registros; ~16000
- Principais variáveis:
  - Nome do jogo
  - Plataforma
  - Ano de lançamento
  - Gênero
  - Vendas por região (NA, EU, JP)
  - Vendas globais

Link do dataset no Kaggle: https://www.kaggle.com/datasets/gregorut/videogamesales

-------

## Processo de análise
1. Exploração inicial dos dados;
2. Conversão de tipos e limpeza;
3. Tratamento de valores nulos (colunas Year e Publisher);
4. Análise exploratória por:
   - Região
   - Gênero
   - Plataforma
   - Evolução temporal
5. Exportação de dataset tratado;
6. Construção de dashboard no Power BI.

-------

## Principais insights
- O gênero Action é o mais popular e lidera as vendas globais
- O mercado atingiu seu pico de vendas entre 2004 e 2008
- A América do Norte apresenta a maior parcela do mercado

-------

## Tecnologias
- Python
- Pandas
- MatplotLib
- Power BI
- Jupyter notebook (Google colab)

-------

## Estrutura do Projeto
/data -> Kaggle dataset videogamesales
/notebook -> análise exploratória
/output -> dataset tratado
/dasboard -> arquivo .pbix

-------

## Conclusão
O projeto permitiu conslidar práticas de análise exploratória, tratamento de dados e construção de visualizações analíticas, reforçando a importancia da interpretação estruturada para apoio à tomada de decisão.
