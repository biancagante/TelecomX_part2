# Telecom X - Parte 2: Previsão de Evasão de Clientes (Churn)
![Static Badge](https://img.shields.io/badge/Notebook%20-%20Google%20Colab%20-%20%23FF3800?style=for-the-badge)![Static Badge](https://img.shields.io/badge/Language%20-%20Python%20-%20%23FEBE10?style=for-the-badge)![Static Badge](https://img.shields.io/badge/Alura-%20Data%20Science%20-%20%23228B22?style=for-the-badge)![Static Badge](https://img.shields.io/badge/Oracle%20ONE%20-%20G8%20-%20%23E44D2E?style=for-the-badge)


## 📌 Propósito do Projeto
O objetivo principal desta análise é **prever o churn de clientes** de uma empresa de telecomunicações com base em variáveis relevantes, identificando fatores que mais influenciam a decisão de cancelamento e oferecendo **insights estratégicos de retenção**.

---

## 📂 Base de dados
A base de dados utilizada foi a do Desafio Telecom X - parte 1.

---

## 🔧 Preparação dos Dados

1. **Classificação das variáveis**
   - **Categóricas**: tipo de contrato, método de pagamento, serviços adicionais.  
   - **Numéricas**: tenure (tempo de contrato), charges (cobranças mensais e totais).  

2. **Pré-processamento**
   - Codificação de variáveis categóricas usando **One-Hot Encoding**.  
   - Normalização das variáveis numéricas para melhor performance de alguns modelos.  

3. **Divisão dos dados**
   - Separação em **treino (70%)** e **teste (30%)**.  
   - Justificativa: manter amostra suficiente para aprendizado e avaliação justa da performance.  

---

## 🤖 Modelagem
Foram aplicados e comparados diferentes algoritmos de Machine Learning:
- **Regressão Logística** → interpretação clara dos coeficientes.  
- **KNN (K-Nearest Neighbors)** → análise baseada em proximidade entre clientes.  
- **Árvore de Decisão** → interpretabilidade via regras de decisão.  
- **Random Forest** → análise robusta de importância das variáveis.  

---

## 📊 Análise Exploratória (EDA)

Exemplos de insights obtidos:
- Clientes com **contrato mensal** apresentam maior probabilidade de evasão.  
- O método de pagamento **Electronic Check** está fortemente associado ao churn.  
- Clientes mais antigos (**tenure alto**) tendem a permanecer.  
- E muito mais insights no Relatório Final!


**🚀 Bibliotecas Utilizadas**
- Pandas
- Numpy
- Matplotlib
- Seaborn
- Plotly
- Sklearn 
    > compose, preprocessing, model_selection, dummy, metrics, tree, ensemble, neighbors
- Imblearn (over_sampling)

🎯 Conclusão
O projeto permitiu aplicar e comparar diferentes algoritmos de Machine Learning, destacando as variáveis mais relevantes para prever churn e oferecendo insights úteis para estratégias de retenção em empresas de telecomunicações.

## 📌 Créditos

Este projeto foi desenvolvido como parte do meu processo de aprendizado em **Ciência de Dados e Machine Learning**, com base em conteúdos e trilhas de estudo das seguintes instituições:

- 🎓 **Oracle Academy**
- 📊 **Alura - Data Science**

### Sobre mim
👩‍💻 Desenvolvedora em formação, com foco em **desenvolvimento de software** e aprendizado contínuo.

🔗 **LinkedIn:** [Bianca Agante](https://www.linkedin.com/in/bianca-agante-tiene)  
🔗 **GitHub:** [biancagante](https://github.com/biancagante)
