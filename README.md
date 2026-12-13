# Análise da violência contra a mulher no Brasil com Business Intelligence

![Python](https://img.shields.io/badge/Python-informational?style=flat-square) ![Jupyter](https://img.shields.io/badge/Jupyter-informational?style=flat-square) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-informational?style=flat-square) ![Apache Superset](https://img.shields.io/badge/Apache%20Superset-informational?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-informational?style=flat-square)

Trabalho da disciplina de **Sistemas de Apoio à Decisão (SIAD)** do curso de Sistemas de Informação da UFMS.

## Sobre
Estudo sobre ocorrências de violência contra a mulher no Brasil usando técnicas de **Business Intelligence**: os dados públicos foram tratados em Python, carregados num banco PostgreSQL e explorados em dashboards no Apache Superset. O artigo completo está em [`Trabalho_2_de_Siad.pdf`](Trabalho_2_de_Siad.pdf).

## Arquitetura
1. **Extração e transformação:** `scripts/transform_ocorrencias.ipynb` (pandas)
2. **Carga:** PostgreSQL em Docker (`postgres/`)
3. **Visualização:** Apache Superset em Docker (`superset/`) com a consulta em `scripts/sql/`

## Como executar
```bash
# banco de dados
cd postgres && docker-compose up -d

# Superset
cd ../superset
docker-compose -f docker-compose-non-dev.yml pull
docker-compose -f docker-compose-non-dev.yml up -d

# ETL
cd ../scripts
pip install -r requirements.txt
# coloque o CSV de ocorrências em scripts/dados/ocorrencias/ e rode o notebook
```
Documentação do Superset: https://superset.apache.org/docs/installation/installing-superset-using-docker-compose/

---

Feito por **Gabriel Cardoso** · [LinkedIn](https://www.linkedin.com/in/gabriel-cardoso-b970a71a2)

