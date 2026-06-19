# 🛒📦 Olist E-Commerce Analysis

A data analysis and machine learning project exploring Brazil's largest e-commerce marketplace dataset, covering business performance, customer segmentation, delivery operations, and predictive modeling — built with Python, Pandas, Scikit-learn, and Jupyter Notebook.

## 📌 Project Overview

This project analyzes ~100,000 real e-commerce orders placed on the Olist marketplace between 2016 and 2018. It explores revenue trends, product categories, customer behavior, and delivery performance, then builds a predictive model to flag orders at risk of late delivery.

The repository includes:
- Data cleaning and merging across 8 relational tables
- Exploratory data analysis (EDA)
- Customer segmentation (RFM analysis)
- Delivery performance vs. customer satisfaction analysis
- A machine learning model for late-delivery prediction
- Visualizations of all key findings

## 🚀 Features

- Business performance overview (revenue, order volume, growth trends)
- Product category and geographic demand analysis
- Payment behavior analysis (method mix, installments)
- RFM customer segmentation (Recency, Frequency, Monetary)
- Delivery time analysis and its impact on review scores
- Late-delivery prediction using a Random Forest classifier
- Feature importance and model evaluation visualizations

## 📂 Project Structure

```
Olist_Ecommerce_Analysis/
│
├── data/                              # Dataset files (CSV)
├── olist_ecommerce_analysis.ipynb     # Main analysis notebook
└── README.md
```

## 📊 Dataset

The project uses the Olist Brazilian E-Commerce Public Dataset, containing real, anonymized order data from multiple marketplaces in Brazil.

**Dataset source:**
Kaggle Dataset: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

**Files used:**
- `olist_orders_dataset.csv`
- `olist_order_items_dataset.csv`
- `olist_order_payments_dataset.csv`
- `olist_order_reviews_dataset.csv`
- `olist_customers_dataset.csv`
- `olist_products_dataset.csv`
- `olist_sellers_dataset.csv`
- `olist_geolocation_dataset.csv`
- `product_category_name_translation.csv`

**Note:** The dataset should be downloaded manually from Kaggle and placed inside the `data/` directory before running the notebook.

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## ⚙️ Installation

Clone the repository:
```bash
git clone https://github.com/<your-username>/Olist_Ecommerce_Analysis.git
cd Olist_Ecommerce_Analysis
```

Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## ▶️ Usage

Launch the notebook:
```bash
jupyter notebook olist_ecommerce_analysis.ipynb
```

The notebook will:
- Load and merge all dataset files into a master analysis table
- Run exploratory analysis on revenue, categories, geography, and payments
- Segment customers using RFM analysis
- Analyze delivery performance and its link to review scores
- Train and evaluate a late-delivery prediction model

## 📈 Model Evaluation

The late-delivery prediction model is evaluated using:
- Accuracy
- Precision / Recall / F1-score
- ROC-AUC
- Confusion Matrix
- Feature Importance

The model achieves an ROC-AUC of ~0.75, with `estimated delivery window` and `freight value` as the most influential predictors of late delivery.

## 🧠 Model Architecture

The predictive component uses:
- One-Hot Encoding for categorical features (state, product category)
- Numerical features (purchase month/day, freight value, item price, item count)
- Random Forest Classifier
- Class-weight balancing to handle the imbalance between on-time and late deliveries

This architecture is designed for binary classification of delivery risk at the time of purchase, using only information available before shipment.

## 📷 Example Insights

| Analysis | Finding |
|---|---|
| Revenue trend | Steady growth through 2017–2018 with a Black Friday spike |
| Top category | Health & beauty leads in total revenue |
| Payment method | Credit card used in ~75% of orders, often with installments |
| Late deliveries | ~6.6% of orders arrive later than promised |
| Review impact | Late deliveries show a significant drop in average review score |

## 🔮 Future Improvements

- Real-time delivery risk scoring using live carrier/route data
- Deployment as a dashboard (Streamlit / Power BI)
- Deeper NLP analysis of review text comments
- Cohort-based retention analysis
- Hyperparameter tuning and model comparison (XGBoost, Logistic Regression)

## 🤝 Contributing

Contributions are welcome.
- Fork the repository
- Create a new branch
- Make improvements
- Submit a pull request

## 📄 License

This project is intended for educational and research purposes.

## 👩‍💻 Author

**[Your Name]**
GitHub Repository: https://github.com/<your-username>/Olist_Ecommerce_Analysis
