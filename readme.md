# 🤖 Python IA - Previsão de Score de Crédito

Projeto desenvolvido em Python para criar um modelo de Inteligência Artificial capaz de prever automaticamente o score de crédito de clientes de um banco.

---

## 🎯 Objetivo

Analisar informações dos clientes e classificar o score de crédito em:

- ✅ Good (Bom)
- 🟡 Standard (Ok)
- 🔴 Poor (Ruim)

---

## 🛠 Tecnologias utilizadas

- Python
- Pandas
- Scikit-learn
- Jupyter Notebook
- VS Code

---

## 📂 Estrutura do projeto

```
PythonIA/
│
├── clientes.csv            # Base de dados para treinamento
├── novos_clientes.csv      # Clientes para previsão
├── inicial.ipynb           # Notebook com todo o projeto
├── readme.md
```

---

## 🚀 Como utilizar o projeto

### 1. Clone o repositório

```bash
git clone https://github.com/SEU-USUARIO/PythonIA.git
```

### 2. Entre na pasta

```bash
cd PythonIA
```

### 3. Instale as dependências

```bash
pip install pandas scikit-learn notebook
```

### 4. Abra o projeto

Abra o arquivo:

```
inicial.ipynb
```

utilizando o VS Code ou o Jupyter Notebook.

### 5. Execute as células

O notebook irá:

- carregar a base `clientes.csv`;
- treinar os modelos de Machine Learning;
- avaliar os resultados;
- realizar previsões utilizando `novos_clientes.csv`.

---

## 📊 Etapas do projeto

- Importação da base de dados.
- Tratamento de variáveis categóricas com LabelEncoder.
- Separação dos dados em treino e teste.
- Criação dos modelos Random Forest e KNN.
- Treinamento dos modelos.
- Avaliação dos modelos.
- Previsão do score de novos clientes.

---

## 📚 Principais aprendizados

- Pré-processamento de dados.
- Codificação de variáveis categóricas.
- Treinamento de modelos de classificação.
- Comparação entre algoritmos.
- Geração de previsões com Machine Learning.

## 📋 Requisitos

- Python 3.10 ou superior
- Pandas
- Scikit-learn
- Jupyter Notebook