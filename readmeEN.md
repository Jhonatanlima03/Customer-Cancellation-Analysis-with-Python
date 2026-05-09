# 📊 Customer Churn Analysis with Python

## 📌 About the Project

This project was developed to analyze customer cancellation behavior (churn analysis) using Python and data analysis techniques.

The objective of the analysis is to identify the main factors that lead customers to cancel a service and propose strategic solutions to reduce the churn rate.

The project involves:

* 📂 Data import and manipulation
* 🧹 Data cleaning and treatment
* 📊 Exploratory Data Analysis (EDA)
* 📈 Data visualization with graphs
* 🧠 Business insights generation
* 🚀 Strategic decision-making based on data

---

## 🧠 Tech Stack & Skills Demonstrated

* 🐍 Python
* 📊 Pandas (data manipulation and analysis)
* 📉 Plotly Express (interactive visualizations)
* 🧹 Data Cleaning & Preprocessing
* 📈 Exploratory Data Analysis (EDA)
* 🧠 Business Intelligence Concepts
* 📂 CSV Data Handling
* 🛠️ Problem Solving & Analytical Thinking

---

## ⚡ Main Results

Through the analysis, it was possible to identify the main causes of customer cancellations and simulate improvement strategies.

### 📉 Initial Churn Rate

* Customer cancellation rate: **56%**

### ✅ Improvements Identified

After applying strategic filters and analysis:

| Problem Identified            | Proposed Solution                    | New Churn Rate |
| ----------------------------- | ------------------------------------ | -------------- |
| Monthly contracts             | Encourage annual and quarterly plans | 46%            |
| More than 4 call center calls | Create customer support alerts       | 26%            |
| Payment delays above 20 days  | Contact customers earlier            | 18%            |

🚀 Final Result:
The churn rate was reduced from **56% to 18%** through data-driven insights.

---

## ⚙️ Project Features

✅ Data import from CSV file
✅ Data cleaning and preprocessing
✅ Null value treatment
✅ Exploratory data analysis
✅ Interactive graph generation
✅ Customer behavior analysis
✅ Churn rate calculation
✅ Strategic insights generation

---

## 🗂️ Project Structure

```id="ly6i0o"
📁 customer-churn-analysis
│
├── analysis.py
├── cancelamentos.csv
└── README.md
```

---

## 🔄 Project Workflow

### 🔹 1. Data Import

The dataset is imported using Pandas:

```python id="q1iq1f"
tabela = pd.read_csv("cancelamentos.csv")
```

---

### 🔹 2. Data Cleaning

Data treatment process:

* Removing unnecessary columns
* Removing null values
* Checking data types

```python id="d8az7w"
tabela = tabela.drop(columns="CustomerID")
tabela = tabela.dropna()
```

---

### 🔹 3. Exploratory Data Analysis

Initial analysis to understand customer cancellation behavior:

```python id="m4m5gx"
tabela["cancelou"].value_counts(normalize=True)
```

---

### 🔹 4. Interactive Graphs

Charts were generated using Plotly Express to identify patterns and relationships between variables.

```python id="f61zga"
grafico = px.histogram(
    tabela,
    x=coluna,
    color="cancelou",
    text_auto=True
)
```

---

### 🔹 5. Strategic Insights

The analysis identified critical factors directly related to customer churn:

📌 Monthly contracts increase cancellation risk
📌 High call center demand indicates dissatisfaction
📌 Payment delays strongly correlate with churn

---

## 📊 Technologies Used

| Technology     | Purpose                    |
| -------------- | -------------------------- |
| Python         | Main programming language  |
| Pandas         | Data manipulation          |
| Plotly Express | Interactive visualizations |
| CSV            | Data storage               |

---

## 📈 Example Insights

### 📌 Customers with Monthly Contracts

Customers using monthly contracts showed a significantly higher cancellation rate.

### 📌 Excessive Call Center Usage

Customers who contacted the call center more than 4 times had a much higher probability of canceling.

### 📌 Payment Delays

Customers with payment delays greater than 20 days were highly associated with churn behavior.

---

## 📉 Data Visualization

The project uses interactive histograms to compare customer behavior between canceled and active users.

Example:

* Contract duration
* Number of support calls
* Payment delay
* Customer profile analysis

---

## 💡 Possible Improvements

🚀 Future improvements for the project:

* Create dashboards with Power BI or Streamlit
* Use Machine Learning for churn prediction
* Automate reports
* Integrate with databases
* Build real-time monitoring systems
* Apply predictive analytics models

---

## 🧑‍💻 Project Goal

This project was developed with the purpose of:

* Practicing data analysis with Python
* Developing business analysis skills
* Understanding customer behavior patterns
* Generating strategic insights through data
* Improving analytical and problem-solving skills

---

## 📈 Real-World Applications

This type of analysis can be applied in:

* 📞 Telecommunications
* 💳 Financial services
* 🛒 E-commerce
* 📺 Subscription platforms
* 🏢 Customer retention strategies
* 📊 Business Intelligence projects

---

## 🚀 How to Run the Project

### 1️⃣ Install the libraries

```bash id="5e32m0"
pip install pandas plotly
```

---

### 2️⃣ Run the script

```bash id="4r77aa"
python analysis.py
```

---

## ⚠️ Notes

❗ Make sure the CSV file is in the same directory as the script
❗ Interactive charts may open in your browser
❗ Validate the dataset before analysis

---

## 🏁 Conclusion

This project demonstrates how data analysis can be used to identify business problems, generate strategic insights, and support decision-making.

Using Python, Pandas, and Plotly, it was possible to transform raw data into valuable information capable of reducing customer churn and improving business performance.

---

## 👨‍💻 Author

Developed by Jhonatan Fagundes Pires de Lima 🚀
Software Engineering student focused on Python, Data Analysis, Automation, and Artificial Intelligence.

Project developed for learning and professional growth in technology and data analysis.

---
