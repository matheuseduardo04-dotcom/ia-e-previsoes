# Projeto de IA para Score de Credito

Este projeto usa Python e machine learning para prever o score de credito de clientes de um banco com base em dados historicos. A analise foi feita em notebook, usando `pandas` para tratamento dos dados e `scikit-learn` para treinamento dos modelos.

## Objetivo

Criar um modelo capaz de classificar o score de credito de um cliente em uma das categorias abaixo:

- `Good`
- `Standard`
- `Poor`

O fluxo do projeto segue estas etapas:

1. Importacao da base de clientes.
2. Tratamento das colunas categoricas.
3. Separacao entre dados de treino e teste.
4. Treinamento de modelos de classificacao.
5. Escolha do melhor modelo.
6. Previsao do score para novos clientes.

## Arquivos do projeto

- `gabarito.ipynb`: notebook principal com todo o passo a passo da analise e do treinamento.
- `clientes.csv`: base historica usada para treinar e testar os modelos.
- `novos_clientes.csv`: base com novos clientes para gerar as previsoes finais.

## Tecnologias usadas

- Python
- Pandas
- Scikit-learn
- Jupyter Notebook

## Como o projeto funciona

### 1. Leitura dos dados

O notebook carrega a base `clientes.csv`, que contem os dados dos clientes e a coluna alvo `score_credito`.

### 2. Pre-processamento

As colunas categoricas abaixo sao transformadas em numeros com `LabelEncoder`:

- `profissao`
- `mix_credito`
- `comportamento_pagamento`

Depois disso, a coluna `score_credito` vira o alvo da previsao, e a coluna `id_cliente` e removida das variaveis de entrada.

### 3. Modelos treinados

Foram comparados dois modelos:

- `RandomForestClassifier`
- `KNeighborsClassifier`

### 4. Resultado

No notebook salvo neste repositorio, os resultados exibidos foram:

- `RandomForestClassifier`: `0.8304` de acuracia
- `KNeighborsClassifier`: `0.74412` de acuracia

Com isso, o modelo escolhido para a previsao final foi o `RandomForestClassifier`.

### 5. Previsao para novos clientes

As previsoes mostradas no notebook para os registros de `novos_clientes.csv` foram:

```python
['Poor', 'Poor', 'Standard']
```

## Como executar

1. Instale as dependencias:

```bash
pip install pandas scikit-learn jupyter
```

2. Inicie o Jupyter Notebook:

```bash
jupyter notebook
```

3. Abra o arquivo `gabarito.ipynb`.
4. Execute as celulas em ordem.

## Estrutura do repositorio

```text
.
├── clientes.csv
├── gabarito.ipynb
├── novos_clientes.csv
└── README.md
```

## Observacao

Os valores de acuracia podem variar entre execucoes porque o notebook original nao fixa uma semente (`random_state`) na separacao treino/teste nem na criacao do modelo `RandomForestClassifier`.
