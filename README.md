# 📈 Gold Price Prediction Model

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-yellowgreen?logo=scikit-learn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

A machine learning regression project that predicts **gold prices (GLD ETF)** based on correlated financial market indicators. This model leverages the relationships between gold and global financial assets — including stock indices, oil prices, silver, and currency exchange rates — to forecast gold price movements.

---

## 📌 Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Methodology](#methodology)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [Results](#results)
- [Disclaimer](#disclaimer)
- [Author](#author)

---

## Overview

Gold is one of the most watched financial assets in the world, widely used as a hedge against inflation and economic uncertainty. Predicting its price movement is a valuable problem in quantitative finance and algorithmic trading.

This project builds a **supervised regression model** to predict the closing price of the **SPDR Gold Shares ETF (GLD)** using historical data from correlated financial instruments. The full pipeline covers data exploration, feature correlation analysis, preprocessing, model training, and evaluation.

---

## Dataset

The project uses a historical financial dataset (`gld_price_data.csv`) containing daily closing prices of several market instruments.

| Property   | Details                        |
|------------|--------------------------------|
| File       | `gld_price_data.csv`           |
| Samples    | ~2,290 trading days            |
| Target     | `GLD` — Gold ETF closing price |
| Task Type  | Regression                     |

### Feature Description

| Feature   | Description                                                  |
|-----------|--------------------------------------------------------------|
| `Date`    | Trading date                                                 |
| `SPX`     | S&P 500 Index — US stock market benchmark                   |
| `GLD`     | SPDR Gold Shares ETF closing price *(prediction target)*    |
| `USO`     | United States Oil Fund ETF — crude oil price proxy          |
| `SLV`     | iShares Silver Trust ETF — silver price                     |
| `EUR/USD` | Euro to US Dollar exchange rate                             |

> Gold prices are historically influenced by all of these factors — equity market performance, oil prices, silver (a correlated precious metal), and USD strength.

---

## Project Structure

```
Gold_Price_Prediction_Model/
│
├── Gold_Price_Prediction_Model.ipynb   # Main Jupyter Notebook (EDA + Modeling)
├── gld_price_data.csv                  # Historical financial dataset
└── README.md                           # Project documentation
```

---

## Methodology

The notebook follows a structured machine learning pipeline:

1. **Exploratory Data Analysis (EDA)**
   - Time-series visualization of GLD and correlated assets
   - Correlation heatmap to identify feature relationships
   - Statistical summary of all features

2. **Data Preprocessing**
   - Parsing and sorting by date
   - Dropping non-numeric columns (Date)
   - Checking for null/missing values
   - Train-test split

3. **Model Training**
   - Regression model trained to predict continuous GLD price values

4. **Evaluation**
   - R² Score (coefficient of determination)
   - Mean Absolute Error (MAE)
   - Actual vs. Predicted price visualization

---

## Technologies Used

- **Python 3.8+**
- **Jupyter Notebook**
- **pandas** — Data loading and manipulation
- **NumPy** — Numerical operations
- **Matplotlib / Seaborn** — Data visualization and correlation plots
- **scikit-learn** — Model training and evaluation metrics

---

## Getting Started

### Prerequisites

Install the required Python packages:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### Running the Project

1. Clone the repository:

```bash
git clone https://github.com/AliRaza-Dev678/Gold_Price_Prediction_Model.git
cd Gold_Price_Prediction_Model
```

2. Launch Jupyter Notebook:

```bash
jupyter notebook
```

3. Open `Gold_Price_Prediction_Model.ipynb` and run all cells sequentially.

---

## Results

The model was evaluated on a held-out test set. Key performance metrics:

| Metric              | Score         |
|---------------------|---------------|
| R² Score            | ~0.98+        |
| Mean Absolute Error | Low (varies)  |

> The high R² score reflects strong linear correlations between GLD and the selected financial indicators (especially SLV and SPX). Full metric outputs are available inside the notebook.

---

## Disclaimer

> ⚠️ This project is intended **for educational and research purposes only**. The predictions made by this model are based on historical data and **should not be used as financial advice or for real-world trading decisions**. Past performance of financial instruments does not guarantee future results. Always consult a qualified financial advisor before making investment decisions.

---

## Author

**Ali Raza**
GitHub: [@AliRaza-Dev678](https://github.com/AliRaza-Dev678)

---

> If you found this project useful, feel free to ⭐ star the repository!
