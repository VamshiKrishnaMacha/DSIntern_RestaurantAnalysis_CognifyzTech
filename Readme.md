<p align="center"><img src="docs/portfolio-banner.svg" alt="Restaurant Data Analytics — project workflow" width="100%"></p>
<p align="center">
  <img alt="Jupyter" src="https://img.shields.io/badge/Jupyter-0f3452?style=for-the-badge">
  <img alt="Python" src="https://img.shields.io/badge/Python-0f3452?style=for-the-badge">
  <img alt="Data Analytics" src="https://img.shields.io/badge/Data%20Analytics-0f3452?style=for-the-badge">
</p>
<p align="center"><a href="#project-navigation"><img alt="Browse project" src="https://img.shields.io/badge/EXPLORE-PROJECT-0f766e?style=for-the-badge"></a> <a href="#original-project-documentation"><img alt="Read documentation" src="https://img.shields.io/badge/READ-DOCUMENTATION-2563eb?style=for-the-badge"></a> <a href="https://github.com/VamshiKrishnaMacha/DSIntern_RestaurantAnalysis_CognifyzTech/issues"><img alt="Issues" src="https://img.shields.io/badge/OPEN-ISSUES-334155?style=for-the-badge"></a></p>

## From problem to solution

<p align="center"><img src="assets/cinematic-storyboard.svg" width="100%" alt="Understand what drives restaurant ratings. — conceptual three-stage walkthrough"></p>

### The problem

A restaurant dataset can contain missing values and multiple signals of popularity. Ratings and vote counts answer different business questions.

### The solution

The internship notebooks demonstrate numerical imputation, regression comparisons, grouped vote and rating summaries, histograms and KDE visualizations. They do not establish causal drivers of ratings.

### Understand the implementation

| Component | Technical explanation |
|---|---|
| **Preparation** | Mean imputation via ColumnTransformer; separate city encoding example. |
| **Modelling** | LinearRegression, DecisionTreeRegressor and RandomForestRegressor; MSE and R². |
| **Analytics** | Group by cuisine or city; rank counts and average ratings. |
| **Limitations** | Dataset.csv is absent at repository root; move preprocessing inside train-only Pipeline and inspect leakage. |

<p align="center"><a href="Cognifyz%27s%20%20Data%20Science%20Project%20Level%203%20%28Task%201%29-checkpoint.ipynb"><img alt="Regression notebook" src="https://img.shields.io/badge/Regression%20notebook-0f766e?style=for-the-badge"></a> <a href="#project-navigation"><img alt="Project navigation" src="https://img.shields.io/badge/Project%20navigation-315ca8?style=for-the-badge"></a></p>

*The illustrated tables and charts use no actual restaurant data or business impact claims.*

---

## Technical case study

<p align="center"><img src="docs/technical-experiment-map.svg" width="100%" alt="Restaurant Intelligence & Predictive Analytics: technical experiment map"></p>

A three-notebook internship case study covering restaurant rating prediction, consumer preference segmentation and descriptive statistical visualization. The actual notebook code contains mean imputation, numerical feature selection and multiple regression estimators.

[Implementation evidence](#implementation-evidence) · [Validation roadmap](#validation-roadmap) · [Browse notebooks](#project-navigation)

### Implementation evidence

| Competency | Notebook evidence |
|---|---|
| **Feature preparation** | ColumnTransformer and SimpleImputer with mean strategy; separate city one-hot encoding demonstration. |
| **Predictive modelling** | LinearRegression, DecisionTreeRegressor and RandomForestRegressor evaluated using MSE and R². |
| **Customer preference analysis** | Aggregate votes and average ratings by cuisine; rank the leading groups. |
| **Visualization** | Rating distributions, KDE, cuisine and city comparison charts. |

### Validation roadmap

Dataset.csv is referenced but not included in the inspected repository root. The predictive notebook fits preprocessing before splitting and demonstrates categorical encoding separately; move all transformations inside a train-only Pipeline and audit rating leakage before interpreting model performance. No new business impact or deployment is claimed.

### Technical competencies and keywords

Business Analytics, Predictive Analytics, Exploratory Data Analysis, Feature Engineering, Data Imputation, ColumnTransformer, One-Hot Encoding, Regression Analysis, Decision Trees, Random Forest, Ensemble Learning, Consumer Preference Segmentation, Aggregation, Kernel Density Estimation, MSE, R-squared, Matplotlib, Seaborn.

---

## Project navigation

Restaurant ratings · Consumer preferences · Insights.

[Cognifyz's  Data Science Project Level 3 (Task 1)-checkpoint](Cognifyz%27s%20%20Data%20Science%20Project%20Level%203%20(Task%201)-checkpoint.ipynb) · [Cognifyz's  Data Science Project Level 3 (Task 2)-checkpoint](Cognifyz%27s%20%20Data%20Science%20Project%20Level%203%20(Task%202)-checkpoint.ipynb) · [Cognifyz's  Data Science Project Level 3 (Task 3)-checkpoint](Cognifyz%27s%20%20Data%20Science%20Project%20Level%203%20(Task%203)-checkpoint.ipynb)

```mermaid
flowchart LR
 A["Restaurant data"] --> B["Exploration"] --> C["Insights"]
```

<details open><summary><b>Repository map — selected files</b></summary>

```text
├── Cognifyz's  Data Science Project Level 3 (Task 1)-checkpoint.ipynb
├── Cognifyz's  Data Science Project Level 3 (Task 2)-checkpoint.ipynb
└── Cognifyz's  Data Science Project Level 3 (Task 3)-checkpoint.ipynb
```
</details>

**Keywords:** Jupyter · Python · Data Analytics · Restaurant data · Exploration · Insights

## Original project documentation

# Data Science Internship at Cognifyz Technologies

**Duration:** December 2023 - January 2024  
**Location:** Nagpur, Maharashtra, India (Remote)

## Overview
During my internship at Cognifyz Technologies, I engaged in various data science tasks aimed at optimizing business strategies and decision-making processes. My role involved strategic data analysis, data refinement, statistical insights, model development, dashboard creation, collaboration with cross-functional teams, and continuous professional development.

## Key Contributions
### Strategic Data Analysis
- Conducted in-depth analyses of consumer data using Python and SQL, leading to optimized data flow and improved decision-making.

### Precision Data Refinement
- Implemented rigorous data cleaning and preprocessing techniques to ensure data accuracy and reliability.

### Sophisticated Statistical Insight
- Utilized advanced statistical methods to extract meaningful insights from marketing data, uncovering hidden patterns and trends.

### Innovative Model Crafting
- Developed predictive models to enhance customer loyalty and satisfaction, contributing to business growth and success.

### Dashboard Innovation
- Designed interactive dashboards using Tableau and Power BI, facilitating data-driven decision-making across the organization.

### Collaborative Excellence
- Collaborated closely with cross-functional teams to integrate data solutions into business operations and initiatives.

### Professional Ascension
- Actively participated in data science workshops and training sessions to enhance my skills in visualization and cloud technologies.

## Project Repository
Explore my internship project repository at Cognifyz Technologies, focusing on restaurant data analysis. This repository includes predictive modeling, customer preference analysis, and insightful data visualizations, providing valuable insights into restaurant ratings and consumer preferences.
[DSIntern_RestaurantAnalysis_CognifyzTech](https://github.com/VamshiKrishnaMacha/DSIntern_RestaurantAnalysis_CognifyzTech)

## Conclusion
My internship at Cognifyz Technologies was an enriching experience that allowed me to apply my data science skills in a real-world setting. I am grateful for the opportunity to contribute to impactful analytics projects and further my professional development in the field of data science.

**Tags:** #DataScience #Innovation #CognifyzTechnologies #ImpactfulAnalytics

