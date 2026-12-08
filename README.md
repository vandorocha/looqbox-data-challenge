# Looqbox Data Challenge — SQL e Python sobre dados de varejo

Solução do desafio técnico da Looqbox para Analista de Dados: consultas SQL em um banco MySQL de varejo, uma função Python para consultas com filtros opcionais e visualizações com pandas, Matplotlib e Seaborn.

![Total de vendas por área de negócio — 1º trimestre de 2019](imagens/vendas_area_1t2019.png)

## O desafio e a solução

O enunciado é público, no repositório [looqbox/data-challenge](https://github.com/looqbox/data-challenge) (versão de 2023, resolvida em outubro de 2025).

| Parte | Pergunta | Solução | Resultado |
|---|---|---|---|
| SQL 1 | Quais são os 10 produtos mais caros? | `ORDER BY PRODUCT_VAL DESC LIMIT 10` em `data_product` | [`top10_produtos.csv`](OUTPUTS/top10_produtos.csv) |
| SQL 2 | Quais seções pertencem aos departamentos BEBIDAS e PADARIA? | `SELECT DISTINCT` com filtro `IN` | [`bebidas_padaria.csv`](OUTPUTS/bebidas_padaria.csv) |
| SQL 3 | Qual o total de vendas de cada área de negócio no 1º trimestre de 2019? | `JOIN` entre vendas e cadastro de lojas, `SUM` e `GROUP BY` | [`vendas_area.csv`](OUTPUTS/vendas_area.csv) e gráfico acima |
| Case 1 | Função para consultar `data_product_sales` com filtros variáveis | `retrieve_data(product_code, store_code, date_range)`, com filtros opcionais e parâmetros | Testada com 4 combinações de filtros |
| Case 2 | Ticket médio (TM) por loja e categoria, de out. a dez. de 2019, usando as consultas do cliente sem alterá-las | Consultas executadas como enviadas; filtro de período e cálculo em pandas | Tabela e gráfico de barras |
| Case 3 | Visualização livre com a tabela `IMDB_movies` | Média da nota IMDB por gênero, filmes a partir de 2000 | Gráfico com os 10 gêneros de maior média |

### Resultado da consulta 3

| Área de negócio | Total de vendas (US$) |
|---|---:|
| Farma | 81.776.691,73 |
| Varejo | 81.032.347,65 |
| Atacado | 80.384.884,60 |
| Proximidade | 80.171.122,80 |
| Posto | 32.072.326,40 |

As quatro primeiras áreas ficam próximas de US$ 80 milhões no trimestre; Posto vende cerca de 40% disso.

## Decisões técnicas

- **Credenciais fora do código:** a conexão lê as variáveis de `database.env`, que está no `.gitignore`.
- **Função com parâmetros:** `retrieve_data()` monta a consulta só com os filtros informados e passa os valores como parâmetros, sem concatenar texto na SQL. Isso evita SQL injection e permite que outras equipes usem a função sem conhecer a consulta.
- **Consultas do cliente intactas (Case 2):** o enunciado proíbe alterar as consultas; o filtro de período (2019-10-01 a 2019-12-31) é aplicado em pandas depois da leitura.
- **Ticket médio:** soma do valor vendido dividida pela soma da quantidade, por loja e categoria.
- **Gráfico de barras horizontais (SQL 3):** facilita comparar poucas categorias com nomes longos.

## Tecnologias

Python 3 · MySQL (`mysql-connector-python`) · pandas · Matplotlib · Seaborn · python-dotenv · Jupyter

## Estrutura

```
PYTHON/script_desafio.ipynb   notebook com todas as partes
OUTPUTS/                      resultados das consultas SQL (CSV)
imagens/                      gráfico usado neste README
requirements.txt
```

## Como rodar

O banco do desafio pertence à Looqbox e as credenciais são enviadas aos candidatos por e-mail; sem elas, o notebook não executa. Com acesso:

```bash
git clone https://github.com/vandorocha/looqbox-data-challenge.git
cd looqbox-data-challenge
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Crie o arquivo `database.env` na raiz do repositório:

```
DB_HOST=...
DB_USER=...
DB_PASSWORD=...
DB_NAME=...
DB_PORT=3306
```

Abra e execute `PYTHON/script_desafio.ipynb`. Os CSVs são gravados em `OUTPUTS/`.

## Situação

- As consultas SQL foram executadas em outubro de 2025; os resultados estão em `OUTPUTS/`.
- Em dezembro de 2026, o notebook foi revisado: inclusão das consultas do cliente no Case 2, cálculo do ticket médio, consulta parametrizada no Case 1 e ordem de fechamento da conexão. Essa revisão não foi reexecutada, porque o acesso ao banco do desafio é temporário.

## Sobre os dados

Base de varejo fornecida pela Looqbox para o desafio técnico. Nenhum dado de cliente ou de empregador.
