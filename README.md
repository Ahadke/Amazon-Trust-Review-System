# Amazon Review Trust System

## Project Overview

This project focuses on identifying suspicious review behavior using behavioral signals from the Amazon Fine Food Reviews dataset. Using historical review data, users were analyzed based on review volume, rating patterns, and temporal cadence to build a rule-based risk scoring system.

The goal of the project is to identify high-risk reviewers, quantify their impact on review coverage, and provide actionable insights for trust & safety operations through policy comparison and trade-off analysis.

## Dataset Description

**Dataset**: Amazon Fine Food Reviews  
**Source**: Kaggle  
**Time Period Used**: October 1999 - October 2012  
**Link**: https://www.kaggle.com/snap/amazon-fine-food-reviews

The dataset contains customer reviews of fine foods from Amazon, including:

- Review identifier (Id)
- Product information (ProductId)
- User identifier (UserId)
- Rating (Score: 1-5 stars)
- Review timestamp (Time: Unix seconds)
- Review text and summary
- Helpfulness metrics

Only valid, user-identifiable reviews were retained for analysis.

## Data Preparation & Cleaning

The raw dataset required standard preprocessing before analysis:

- Verified data shape and schema (~568,000 reviews × 10 columns)
- Confirmed no missing values in critical columns (UserId, ProductId, Score, Time)
- Converted Unix timestamps to datetime format for temporal analysis
- Sorted data by UserId and review_time (critical for temporal gap calculations)

This resulted in a clean dataset suitable for user-level behavioral analysis and risk scoring.

## Feature Engineering (Behavioral Signals)

User behavior was summarized using three key behavioral signals:

- **Volume Signal**: Total number of reviews per user (`total_reviews`)
- **Positivity Signal**: Percentage of 5-star reviews (`pct_5_star`)
- **Cadence Signal**: Average days between consecutive reviews (`avg_gap_days`)

Additional features included:
- Average rating (`avg_rating`)
- Review span (`review_span_days`: days between first and last review)

These features capture behavioral patterns that may indicate suspicious activity without requiring text analysis or fraud labels.

## Suspicion Scoring

Users were scored using a rule-based approach (1 point per rule):

- **High Volume**: `total_reviews > 30`
- **Overly Positive**: `pct_5_star > 0.9`
- **Rapid Cadence**: `avg_gap_days < 1`

**Score range**: 0-3 (higher = more risk signals)

This interpretable scoring system prioritizes explainability over complexity, mirroring how trust & safety teams at major platforms operate.

## Results & Interpretation

### 1. Risk Score Distribution

The suspicion score distribution shows a highly skewed user base:

- **Score 0** (Low risk): 83,179 users (32.5%) - Normal behavior
- **Score 1** (Moderate risk): 147,555 users (57.6%) - One risk signal
- **Score 2** (High risk): 25,318 users (9.9%) - Two risk signals
- **Score 3** (Very high risk): 7 users (0.003%) - All three risk signals

This pattern highlights that most suspicious behavior shows partial patterns rather than hitting all signals simultaneously.

### 2. Policy Comparison (A/B Simulation)

Two policy approaches were compared:

**Policy A (Strict: score ≥ 3)**
- Flags 0.003% of users (7 users)
- Captures 0.06% of all reviews
- Very low false positive risk (~1 user estimated)
- Best for customer-first platforms prioritizing minimal disruption

**Policy B (Aggressive: score ≥ 2)**
- Flags 9.89% of users (25,325 users)
- Captures 17.90% of all reviews
- Higher false positive risk (~2,532 users estimated)
- Best for trust-first platforms prioritizing comprehensive coverage

**Key Insight**: Policy B captures 300x more reviews but requires handling 3,600x more flagged users, demonstrating the trade-off between coverage and operational burden.

### 3. Behavioral Insights

- **Review Volume**: Most users (median = 1) write only one review, but 703 users (>0.27%) have >30 reviews
- **Temporal Patterns**: 37.95% of consecutive reviews occur within 1 day, indicating rapid-fire reviewing patterns
- **Rating Behavior**: Highly positive skew (mean ~4.2 stars), with users having >90% 5-star reviews potentially indicating artificial positivity

These insights validate the business case for targeted review prioritization rather than uniform treatment of all users.

## Business Use Cases

This analysis can directly support:

- **Trust & Safety Operations**: Prioritize manual review of suspicious accounts using risk scores
- **Platform Policy Design**: Data-driven decisions on flagging thresholds with clear trade-off understanding
- **Risk Prioritization**: Faster response to reported suspicious activity by cross-referencing with risk scores
- **A/B Testing Framework**: Baseline for testing different flagging policies in production
- **Regulatory Compliance**: Document behavioral signals and demonstrate proactive fraud detection
- **Seller Protection**: Identify coordinated negative review campaigns and protect legitimate businesses

## Technologies & Libraries Used

### Programming & Analysis
- **Python**
- **Jupyter Notebook**

### Core Libraries
- **pandas** – data manipulation, aggregation, and temporal analysis
- **numpy** – numerical operations and array processing
- **matplotlib** – data visualization and distribution plots

## Project Structure

```
├── data/
│   ├── raw/
│   │   └── Reviews.csv
│   └── processed/
├── notebooks/
│   ├── 01_data_loading.ipynb
│   ├── 02_data_understanding.ipynb
│   ├── 03_behavioral_eda.ipynb
│   ├── 04_feature_engineering.ipynb
│   ├── 05_suspicion_scoring.ipynb
│   └── 06_ab_policy_simulation.ipynb
├── outputs/
│   ├── tables/
│   │   └── user_review_risk_scores.csv
│   └── plots/
│       ├── reviews_per_user_distribution.png
│       ├── time_gaps_distribution.png
│       └── suspicion_score_distribution.png
├── README.md
└── requirements.txt
```
