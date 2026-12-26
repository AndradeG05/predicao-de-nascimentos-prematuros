# Predição de nascimentos prematuros na Paraíba

## Objetivo

Comparar o desempenho de uma rede neural e de uma árvore de decisão na previsão de nascimentos antes de 37 semanas de gestação.

## Dados

A análise usa dados de 2024 sobre nascidos vivos de mães residentes na Paraíba, disponíveis no [Sistema de Informações sobre Nascidos Vivos (SINASC) do Ministério da Saúde](https://dadosabertos.saude.gov.br/dataset/sistema-de-informacao-sobre-nascidos-vivos-sinasc/resource/61145247-d2bb-463a-befc-01dd5a86ff34).

- [sinasc_pb_2024.csv](sinasc_pb_2024.csv) contém as 16 colunas que o notebook usa para preparar os dados.
- [sinasc_pb_2024_modelo.csv](sinasc_pb_2024_modelo.csv) contém uma cópia da tabela após a limpeza e a criação da variável `PREMATURO`.

## Como executar

Com o Python 3.12.10 instalado, execute os comandos abaixo no terminal.

```bash
git clone https://github.com/AndradeG05/predicao-de-nascimentos-prematuros.git
cd predicao-de-nascimentos-prematuros
python -m pip install jupyterlab==4.5.7 ipykernel==7.2.0 numpy==2.4.4 pandas==3.0.1 matplotlib==3.10.9 scikit-learn==1.8.0 tensorflow==2.21.0
python -m jupyterlab prematuridade_sinasc_2024.ipynb
```

No JupyterLab, execute todas as células do [notebook](prematuridade_sinasc_2024.ipynb) em ordem.
