# NichoRadar: dados e código do estudo piloto

Material de apoio do relatório técnico **"NichoRadar: um Radar de Oportunidades para Nichos de SaaS a partir de Demanda e Saturação em Dados Públicos"**, do Projeto Integrador da Especialização em Ciência de Dados da UTFPR.

O piloto ordena 10 categorias de SaaS por um **score de oportunidade**, que favorece as categorias com muita demanda e pouca saturação. Os dados vêm de duas fontes públicas: a API GraphQL do Product Hunt e a API de Pageviews da Wikimedia.

## Arquivos

| Arquivo | O que é |
|---|---|
| `Piloto_NichoRadar.ipynb` | Algoritmo do piloto, com as saídas da execução usada no relatório: coleta, métricas, score, quadrante, mapa e limitações. |
| `raw_coleta.csv` | Dados brutos coletados das duas APIs, um registro por categoria. Serve de cache da coleta. |
| `categorias_oportunidade.csv` | Resultado final: métricas, z-scores, score e indicação de quadrante. Corresponde à Tabela 2 do relatório. |
| `mapa_demanda_saturacao.png` | Mapa de demanda × saturação. Corresponde à Figura 1 do relatório. |

## Método em resumo

- **Saturação:** número estimado de lançamentos da categoria no Product Hunt durante o período. Como a API devolve cerca de 20 posts por página e limita a cota de consultas, mede-se a densidade de lançamentos por dia nas páginas mais recentes e multiplica-se pelo número de dias do período. A coluna `dias_amostra` informa quantos dias a amostra cobriu, de 3 a 7.
- **Tração e demanda:** média de upvotes por lançamento no Product Hunt. É o proxy de demanda usado no score. As visualizações mensais da Wikipedia (coluna `demanda`) ficam como proxy de comparação.
- **Score:** `score = z(log10(demanda)) − z(log10(saturação))`.
- **Oportunidade:** a categoria precisa ter demanda acima da mediana e saturação abaixo da mediana. O score só ordena as categorias dentro de cada grupo.

## Limitações conhecidas

- A saturação é uma extrapolação de poucos dias de amostra para o período inteiro.
- *artificial-intelligence*, *productivity* e *developer-tools* bateram no teto de 18 páginas da coleta antes de cobrir os cinco dias previstos. Os valores de saturação delas (43.800, 43.800 e 32.850) são pisos, não medições.
- O público do Product Hunt é formado por early adopters de tecnologia e não representa o mercado como um todo.
- O resultado muda conforme o proxy de demanda. Com a Wikipedia no lugar da tração, quem entra no quadrante é *health-and-fitness*, e não *analytics*.

## Como reproduzir

Requisitos: Python 3.11 ou mais novo e as bibliotecas de `requirements.txt`.

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

**Para só rever a análise, não é preciso token.** Com o `raw_coleta.csv` nesta pasta e `FORCAR_COLETA = False`, o notebook usa esse cache e não chama as APIs:

```bash
jupyter nbconvert --to notebook --execute --inplace Piloto_NichoRadar.ipynb
```

O período é calculado a partir da data de execução, por isso uma nova execução mostra datas diferentes das do relatório. As métricas vêm do cache e continuam as mesmas.

**Para coletar de novo:**

1. Defina a variável de ambiente `PH_API_TOKEN` com o seu token da API do Product Hunt. Outra opção é criar um arquivo `.env` com `developer_token=...`.
2. Defina `NICHORADAR_CONTATO` com um contato seu. A Wikimedia pede contato no User-Agent.
3. Mude `FORCAR_COLETA = True` na célula de configuração e execute o notebook.

A coleta trata o limite de cota do Product Hunt, que fica em torno de 6.250 pontos de complexidade a cada 15 minutos. Quando a cota acaba, ela espera o tempo de reset indicado pela API.
