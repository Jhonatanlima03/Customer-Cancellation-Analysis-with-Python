# 📊 Análise de Cancelamento de Clientes com Python

## 📌 Sobre o Projeto

Este projeto foi desenvolvido para analisar o comportamento de cancelamento de clientes (churn analysis) utilizando Python e técnicas de análise de dados.

O objetivo da análise é identificar os principais fatores que levam clientes a cancelarem um serviço e propor soluções estratégicas para reduzir a taxa de cancelamento.

O projeto envolve:

* 📂 Importação e manipulação de dados
* 🧹 Limpeza e tratamento dos dados
* 📊 Análise Exploratória de Dados (EDA)
* 📈 Visualização de dados com gráficos
* 🧠 Geração de insights de negócio
* 🚀 Tomada de decisão baseada em dados

---

## 🧠 Stack & Habilidades Demonstradas

* 🐍 Python
* 📊 Pandas (manipulação e análise de dados)
* 📉 Plotly Express (visualizações interativas)
* 🧹 Limpeza e pré-processamento de dados
* 📈 Análise Exploratória de Dados (EDA)
* 🧠 Conceitos de Business Intelligence
* 📂 Manipulação de arquivos CSV
* 🛠️ Resolução de problemas e pensamento analítico

---

## ⚡ Principais Resultados

Por meio da análise, foi possível identificar as principais causas de cancelamento dos clientes e simular estratégias de melhoria.

### 📉 Taxa Inicial de Cancelamento

* Taxa de cancelamento de clientes: **56%**

### ✅ Melhorias Identificadas

Após aplicar filtros estratégicos e análises:

| Problema Identificado                 | Solução Proposta                            | Nova Taxa de Cancelamento |
| ------------------------------------- | ------------------------------------------- | ------------------------- |
| Contratos mensais                     | Incentivar planos anuais e trimestrais      | 46%                       |
| Mais de 4 ligações para o call center | Criar alertas de suporte ao cliente         | 26%                       |
| Atrasos de pagamento acima de 20 dias | Entrar em contato com os clientes mais cedo | 18%                       |

🚀 Resultado Final:
A taxa de cancelamento foi reduzida de **56% para 18%** através de insights orientados por dados.

---

## ⚙️ Funcionalidades do Projeto

✅ Importação de dados a partir de arquivo CSV
✅ Limpeza e pré-processamento dos dados
✅ Tratamento de valores nulos
✅ Análise exploratória de dados
✅ Geração de gráficos interativos
✅ Análise de comportamento dos clientes
✅ Cálculo da taxa de cancelamento
✅ Geração de insights estratégicos

---

## 🗂️ Estrutura do Projeto

```plaintext
📁 customer-churn-analysis
│
├── analysis.py
├── cancelamentos.csv
└── README.md
```

---

## 🔄 Fluxo do Projeto

### 🔹 1. Importação dos Dados

O conjunto de dados é importado utilizando Pandas:

```python
tabela = pd.read_csv("cancelamentos.csv")
```

---

### 🔹 2. Limpeza dos Dados

Processo de tratamento dos dados:

* Remoção de colunas desnecessárias
* Remoção de valores nulos
* Verificação dos tipos de dados

```python
tabela = tabela.drop(columns="CustomerID")
tabela = tabela.dropna()
```

---

### 🔹 3. Análise Exploratória de Dados

Análise inicial para entender o comportamento de cancelamento dos clientes:

```python
tabela["cancelou"].value_counts(normalize=True)
```

---

### 🔹 4. Gráficos Interativos

Os gráficos foram gerados utilizando Plotly Express para identificar padrões e relações entre as variáveis.

```python
grafico = px.histogram(
    tabela,
    x=coluna,
    color="cancelou",
    text_auto=True
)
```

---

### 🔹 5. Insights Estratégicos

A análise identificou fatores críticos diretamente relacionados ao cancelamento de clientes:

📌 Contratos mensais aumentam o risco de cancelamento
📌 Alta demanda no call center indica insatisfação
📌 Atrasos de pagamento possuem forte relação com churn

---

## 📊 Tecnologias Utilizadas

| Tecnologia     | Finalidade                |
| -------------- | ------------------------- |
| Python         | Linguagem principal       |
| Pandas         | Manipulação de dados      |
| Plotly Express | Visualizações interativas |
| CSV            | Armazenamento de dados    |

---

## 📈 Exemplos de Insights

### 📌 Clientes com Contratos Mensais

Clientes com contratos mensais apresentaram uma taxa de cancelamento significativamente maior.

### 📌 Uso Excessivo do Call Center

Clientes que entraram em contato com o call center mais de 4 vezes tiveram maior probabilidade de cancelar.

### 📌 Atrasos de Pagamento

Clientes com atraso superior a 20 dias apresentaram forte relação com cancelamento.

---

## 📉 Visualização de Dados

O projeto utiliza histogramas interativos para comparar o comportamento entre clientes ativos e cancelados.

Exemplos:

* Duração do contrato
* Número de ligações para suporte
* Dias de atraso no pagamento
* Análise do perfil dos clientes

---

## 💡 Possíveis Melhorias

🚀 Melhorias futuras para o projeto:

* Criar dashboards com Power BI ou Streamlit
* Utilizar Machine Learning para previsão de churn
* Automatizar relatórios
* Integrar com bancos de dados
* Construir sistemas de monitoramento em tempo real
* Aplicar modelos de análise preditiva

---

## 🧑‍💻 Objetivo do Projeto

Este projeto foi desenvolvido com o objetivo de:

* Praticar análise de dados com Python
* Desenvolver habilidades de análise de negócio
* Entender padrões de comportamento dos clientes
* Gerar insights estratégicos através de dados
* Melhorar habilidades analíticas e resolução de problemas

---

## 📈 Aplicações Reais

Esse tipo de análise pode ser aplicado em:

* 📞 Telecomunicações
* 💳 Serviços financeiros
* 🛒 E-commerce
* 📺 Plataformas por assinatura
* 🏢 Estratégias de retenção de clientes
* 📊 Projetos de Business Intelligence

---

## 🚀 Como Executar o Projeto

### 1️⃣ Instale as bibliotecas

```bash
pip install pandas plotly
```

---

### 2️⃣ Execute o script

```bash
python analysis.py
```

---

## ⚠️ Observações

❗ Certifique-se de que o arquivo CSV esteja no mesmo diretório do script
❗ Os gráficos interativos podem abrir no navegador
❗ Valide o conjunto de dados antes da análise

---

## 🏁 Conclusão

Este projeto demonstra como a análise de dados pode ser utilizada para identificar problemas de negócio, gerar insights estratégicos e apoiar a tomada de decisão.

Utilizando Python, Pandas e Plotly, foi possível transformar dados brutos em informações valiosas capazes de reduzir o cancelamento de clientes e melhorar os resultados do negócio.

---

## 👨‍💻 Autor

Desenvolvido por Jhonatan Fagundes Pires de Lima 🚀
Estudante de Engenharia de Software com foco em Python, Análise de Dados, Automação e Inteligência Artificial.

Projeto desenvolvido para aprendizado e evolução profissional na área de tecnologia e dados.

---
