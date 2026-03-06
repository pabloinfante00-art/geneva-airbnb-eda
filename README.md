# Geneva Airbnb Market — EDA & Sentiment Analysis

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-interactive-9B59B6?logo=plotly&logoColor=white)
![TextBlob](https://img.shields.io/badge/Sentiment-TextBlob-green)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

A full exploratory data analysis on **2,719 Airbnb listings** and **72,000+ guest reviews** from Geneva, Switzerland — one of Europe's most expensive and business-oriented short-term rental markets.

---

## Quick Link

[![nbviewer](https://img.shields.io/badge/render-nbviewer-orange)](https://nbviewer.org/github/pabloinfante00-art/geneva-airbnb-eda/blob/main/Geneva_Airbnb_EDA.ipynb)

> nbviewer renders interactive Plotly charts that GitHub's static preview cannot display.

---

## Project Overview

Geneva's Airbnb market has a distinct character: dominated by entire apartments catering to business travellers, with premium pricing, high host acceptance rates, and overwhelmingly positive guest sentiment. This project quantifies those patterns and extracts actionable insights for both hosts and guests.

### Key Results at a Glance

| Topic | Finding |
|---|---|
| Market character | ≈70% entire apartments, 70%+ listings in central Commune de Genève |
| Pricing | Median ≈ $130/night; right-skewed with a luxury tail above $330 |
| Superhosts | Charge 18% more, earn 3× more reviews, respond faster |
| Sentiment | 73% positive · 26% neutral · 0.7% negative across 72k reviews |
| Price vs sentiment | Luxury listings (>$330) achieve 83% positive text sentiment |
| Rating inflation | Numerical scores cluster 4.7–5.0 — text sentiment is a richer signal |

---

## Repository Structure

```
geneva-airbnb-eda/
├── Geneva_Airbnb_EDA.ipynb          # Full notebook with outputs
├── Airbnb Listings Data.csv         # 2,719 listings × 79 features
├── Airbnb Reviews.csv               # 76,108 guest reviews
├── requirements.txt
└── README.md
```

---

## What the Notebook Covers

### 1 — Data Loading & Audit
Schema inspection, missing value mapping, type anomalies (`price` stored as `$` string, rates as `%` strings).

### 2 — Data Cleaning & Feature Engineering
Type conversions, datetime parsing, median/mode imputation, `bathrooms_count` feature extraction, neighbourhood standardisation.

### 3 — Univariate Analysis
Distributions of price, review scores, host acceptance rate, guest capacity, and host listing count — all with histogram + boxplot overlays.

### 4 — Bivariate & Multivariate Analysis
- Correlation heatmap across numerical features
- Price vs review scores (scatter + OLS trendline + price-tier breakdown)
- Price by room type (boxplot + ANOVA significance test)
- Superhost vs regular host performance comparison
- Bedrooms vs price (violin), capacity vs reviews, property type × neighbourhood cross-tabulation
- Advanced 3-variable scatter: price × neighbourhood × room type × capacity

### 5 — Sentiment Analysis (TextBlob)
- 72,045 reviews preprocessed and scored for polarity (−1 to +1)
- Global sentiment distribution (73% positive)
- Sentiment over time (2011–2025 rolling 30-day proportions)
- Breakdown by: neighbourhood, property type, price tier, superhost status
- Text sentiment vs numerical rating correlation
- Most common words in positive and negative reviews

### 6 — Business Recommendations
Actionable insights for hosts (Superhost path, pricing levers) and guests (rating inflation, value tiers).

---

## How to Run

```bash
# 1. Clone
git clone https://github.com/pabloinfante00-art/geneva-airbnb-eda.git
cd geneva-airbnb-eda

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch
jupyter notebook Geneva_Airbnb_EDA.ipynb
```

---

## Skills Demonstrated

- Exploratory data analysis (EDA) on a real-world multi-feature dataset
- Data cleaning: type conversion, imputation, feature engineering, string normalisation
- Interactive visualisation with Plotly (histograms, boxplots, scatter, heatmaps, area charts)
- Statistical testing (ANOVA for price × room type)
- NLP sentiment analysis (TextBlob) on 72k+ free-text reviews
- Business framing: translating EDA findings into actionable recommendations

---

## Data Source

[Inside Airbnb](https://insideairbnb.com/get-the-data/) — Geneva, Switzerland scrape.
Data is used for educational/portfolio purposes under Inside Airbnb's open data policy.

---

## AI Assistance

[Claude](https://www.anthropic.com/claude) (Anthropic) was used as an AI assistant during the portfolio development of this project for:

- **Notebook enhancement** — narrative markdown, sentiment analysis framing, and visualisation polish
- **README formatting** — structure, pipeline documentation, and results tables

All analysis, code logic, and written insights are my own work from the original group assignment.

---

## License

MIT — free to use for learning and portfolio purposes.

---

*Pablo Infante · MBDS · 2026*
