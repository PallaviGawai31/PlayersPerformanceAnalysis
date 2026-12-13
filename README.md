# 🏏 IPL Players Performance Analysis

A data analytics and machine learning project that explores Indian Premier League (IPL) player performance using historical cricket statistics, data visualization, and machine learning techniques.

## 📌 Project Overview

This project focuses on analyzing cricket player performance, identifying statistical patterns, and understanding the relationship between different batting and bowling parameters.

The project demonstrates data preprocessing, exploratory data analysis (EDA), feature selection, machine learning, and model evaluation.

## 🎯 Objectives

- Analyze IPL player performance using historical data.
- Identify top-performing players.
- Handle missing values and inconsistencies.
- Visualize batting and bowling statistics.
- Analyze relationships between performance metrics.
- Estimate total runs using Linear Regression.
- Classify high-scoring players using Logistic Regression.

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Programming Language |
| Pandas | Data Manipulation |
| NumPy | Numerical Computation |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Machine Learning |
| Jupyter Notebook | Development Environment |

## 📊 Dataset Information

The cleaned dataset contains 605 player records with 11 attributes.

| Attribute | Description |
|-----------|-------------|
| player | Player Name |
| matches | Matches Played |
| runs | Total Runs Scored |
| balls_faced | Total Balls Faced |
| boundaries | Total Boundaries |
| batting_avg | Batting Average |
| batting_strike_rate | Batting Strike Rate |
| wickets | Total Wickets |
| balls_bowled | Total Balls Bowled |
| bowling_avg | Bowling Average |
| bowling_economy | Bowling Economy Rate |

## ⚙️ Project Workflow

1. Data Collection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Data Visualization
5. Feature Selection
6. Model Training
7. Model Evaluation
8. Results and Insights

## 🤖 Machine Learning Models

### 1. Linear Regression

Used to estimate the total runs scored by a player.

**Input Features**

- Balls Faced
- Boundaries
- Batting Strike Rate
- Matches Played

**Target Variable**

- Total Runs

### 2. Logistic Regression

Used to classify players based on their scoring performance.

- High Scorer — More than 500 runs
- Other Players — 500 runs or fewer

## 📈 Model Performance

| Model | Evaluation Metric | Result |
|-------|-------------------|--------|
| Linear Regression | Mean Squared Error | 1307.81 |
| Linear Regression | R² Score | 1.00 (rounded) |
| Logistic Regression | Accuracy | 100% |

These results are recorded in Internship2.ipynb.

> **Model Limitation:** Batting strike rate is calculated using runs and balls faced. Including these features introduces target leakage, which contributes to the high evaluation scores. Further validation is required for future performance prediction.

## 📉 Data Analysis and Visualization

- Top-performing batsmen
- Batting average vs strike rate
- Player performance comparison
- Statistical analysis
- Classification report
- Confusion matrix

## 📂 Project Structure

```text
PlayersPerformanceAnalysis/
│
├── Internship2.ipynb
├── InternshipProject.ipynb
├── Untitled.ipynb
├── players.csv
├── cleaned_ipl_player_performance.csv
└── README.md
```

## 🚀 Installation and Execution

### Step 1 — Clone the Repository

```bash
git clone https://github.com/PallaviGawai31/PlayersPerformanceAnalysis.git
```

### Step 2 — Navigate to the Project Directory

```bash
cd PlayersPerformanceAnalysis
```

### Step 3 — Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn notebook
```

### Step 4 — Start Jupyter Notebook

```bash
jupyter notebook
```

### Step 5 — Run the Project

Open `Internship2.ipynb` and execute the cells sequentially.

## 💡 Key Insights

- Players with higher total runs do not always have higher strike rates.
- Batting strike rate helps measure scoring efficiency.
- Comparing multiple performance metrics provides a broader understanding of player performance.
- Feature selection plays an important role in reliable machine learning evaluation.

## 🧠 Skills Demonstrated

- Data Analytics
- Data Cleaning
- Exploratory Data Analysis
- Data Visualization
- Statistical Analysis
- Feature Engineering
- Supervised Machine Learning
- Regression and Classification
- Model Evaluation

## 🔮 Future Enhancements

- Develop an interactive Streamlit dashboard.
- Implement Random Forest and XGBoost models.
- Perform season-wise player analysis.
- Eliminate target leakage.
- Predict future player performance using historical features.
- Develop a player recommendation system.

## 👩‍💻 Author

**Pallavi Gawai**

B.E. Computer Engineering (2026)

Savitribai Phule Pune University

🔗 [GitHub Profile](https://github.com/PallaviGawai31)

---

⭐ If you find this project useful, consider giving it a star!
