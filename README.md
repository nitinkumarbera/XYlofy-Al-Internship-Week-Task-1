# XYlofy-Al-Internship-Week-Task-1
Predicting real estate prices for XYlofy AI Internship Week 1. This project analyzes a housing dataset and compares Linear Regression and Random Forest models to identify key pricing factors.
# House Price Prediction 🏠

**Internship Project — Week 1**

## 📌 Overview
Real estate buyers and sellers often rely on guesswork or outdated comparisons to estimate a property's fair value. The goal of this project is to build a regression model that predicts house prices based on various property features (such as size, number of rooms, and amenities) and to identify which features most strongly influence the price.

## 📊 Dataset
* **Source:** [Kaggle - Housing Prices Dataset](https://www.kaggle.com/datasets/yasserh/housing-prices-dataset)
* **Filename:** `Housing.csv`
* **Description:** A real-world dataset containing housing prices along with various property features like area, bedrooms, bathrooms, stories, furnishing status, and more.

## 🛠️ Tech Stack & Libraries
This project was developed using Python 3.x and the following libraries:
* **Jupyter Notebook:** For writing and executing code
* **Pandas:** For data loading, manipulation, and cleaning
* **Scikit-Learn:** For building and evaluating regression models
* **Matplotlib & Seaborn:** For data visualization

## 🚀 Project Workflow
The project is divided into 5 main tasks:

1. **Data Loading & Exploration:** Loaded the CSV file, inspected the dimensions, identified target/feature columns, and checked for missing values.
2. **Data Cleaning:** Handled missing values, removed duplicates, and converted categorical variables into numeric form using one-hot encoding.
3. **Model Building:** Split the data into an 80/20 train-test set. Trained both a **Linear Regression** model and a **Random Forest Regressor**. Evaluated performance using MAE, RMSE, and $R^2$ scores.
4. **Data Visualization:** Generated key visual insights, including:
   * A histogram of house price distribution.
   * A correlation heatmap of all features.
   * A custom donut plot displaying the distribution of property furnishing statuses.
5. **Insights & Summary:** Documented the final analytical findings and business recommendations directly in the notebook.

## 💡 Key Insights
* **Top Influencers:** The correlation heatmap revealed that the overall area, number of bathrooms, and presence of air conditioning influence house prices the most.
* **Model Performance:** The Random Forest Regressor outperformed the standard Linear Regression model, capturing the complex relationships between the features and the target price with higher accuracy.
* **Business Recommendation:** Real estate businesses should prioritize properties with large areas and key amenities (like A/C and extra bathrooms) to maximize valuation. 

## 📂 Repository Structure
```text
HousePricePrediction_Nitin Kumar Bera/
│
├── analysis.ipynb                # Complete Jupyter Notebook containing all code and tasks
├── Housing.csv                   # The dataset used for model training
├── summary.pdf                   # 1-page written summary of findings
├── charts/                       # Folder containing exported visualizations
│   ├── price_distribution.png
│   ├── correlation_heatmap.png
│   └── furnishing_donut_plot.png
└── README.md                     # Project documentation
