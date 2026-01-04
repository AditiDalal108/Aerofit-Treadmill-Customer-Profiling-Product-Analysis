# Aerofit-Treadmill-Customer-Profiling-Product-Analysis
Customer Segmentation and Product Preference Analysis for Aerofit Treadmills using EDA based on conditional probabilities


**Problem Statement**:

Aerofit offers multiple treadmill models targeting customers with varying fitness levels, income brackets, and usage patterns. 
However, identifying which customer segments are most likely to purchase premium products remains a key business challenge.

This project aims to:

o Analyze customer purchase behavior using exploratory data analysis

o Identify high-value customer segments

o Provide data-driven recommendations to improve product targeting, upselling, and revenue optimization

**Dataset Overview**

Records: 180 customer purchase entries

Source: Aerofit treadmill sales data

Target Variable: Product purchased (KP281, KP481, KP781)

Features :-

Demographic: Age, Gender, Education, Marital Status

Behavioral: Fitness level, Weekly Usage, Miles run

Economic: Income

The dataset contains no missing values and is well-suited for segmentation and probabilistic analysis.

**Methodology**

This project follows an end-to-end data analytics workflow:

1. Data Cleaning & Validation

Checked data types, missing values, and outliers

2. Exploratory Data Analysis (EDA)

Analyzed product adoption across demographics and behavioral attributes

Used visualizations to uncover trends and patterns

3. Feature Engineering

Created age and income groups to enable segment-level insights

4. Conditional Probability Analysis

Calculated probabilities of purchasing each treadmill model given customer characteristics

Used cross-tabulations and heatmaps for interpretability

5. Customer Profiling

Identified high-probability customer profiles by combining multiple attributes

**Key Insights**

o Usage frequency is the strongest indicator of premium purchase
Customers using treadmills 5–7 times per week show near-100% probability of purchasing the premium KP781 model.

o Income directly impacts product choice
Customers earning above 70K overwhelmingly prefer KP781, while mid-income customers (60K–70K) show mixed preferences and strong upsell potential.

o Gender-based preference gap for premium models
KP781 adoption is significantly higher among men, even at comparable income and fitness levels.

o Young adults (20–30 years) form the largest customer base across all products.

o Moderate fitness users dominate total sales, with KP281 emerging as the most popular entry-level model.

**Business Recommendations**

o Upsell mid-income customers (60K–70K) using targeted promotions and value-based messaging.

o Design gender-specific campaigns to improve premium adoption among women.

o Increase customer usage frequency through training programs, challenges, or onboarding plans to naturally drive upgrades.

o Use customer profiles for personalized product recommendations at the point of sale.

o Prioritize high-usage, high-fitness customers for premium marketing campaigns.

**Tools & Technologies**

Language: Python

Libraries: Pandas, NumPy, Matplotlib, Seaborn

Techniques:

Exploratory Data Analysis (EDA)

Customer Segmentation

Conditional Probability

Data Visualization

Business Insight Generation

**Why This Project Matters**

This project simulates a real-world business analytics case study, demonstrating how raw sales data can be transformed into actionable insights that support marketing strategy, customer segmentation, and revenue growth decisions.
