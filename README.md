# Car Price Data
"Beyond R-Squared: A statistically rigorous car price model using VIF and AICc to eliminate multicollinearity and optimize prediction."
# 🚗 Car Price Analytics: Advanced Feature Engineering & Variable Selection

[![Kaggle](https://img.shields.io/badge/Kaggle-Notebook-blue.svg)]https://www.kaggle.com/code/gouda010/optimizing-car-valuation-vif-stepwise-aicc-app
[![AI-Ambassadors](https://img.shields.io/badge/Initiative-AI_Ambassadors-green.svg)](https://example.com)

## 📖 Overview
While predicting car prices is a common task in data science, the real challenge lies in achieving **Model Parsimony**—balancing accuracy with simplicity. This project demonstrates a rigorous statistical approach to transition from a "kitchen-sink" regression to an optimized, high-precision predictive model.

This project is part of my journey in the **AI Ambassadors** national initiative in Egypt, documenting insights under the professional identity: **#DataStoriesWithGouda**.

---

## 🎯 Project Goals
- **Multicollinearity Elimination:** Using **VIF (Variance Inflation Factor)** to remove redundant features.
- **Model Optimization:** Utilizing **AICc (Corrected Akaike Information Criterion)** for variable selection.
- **Dimensionality Reduction:** Reducing the feature set from 13+ variables to an **Optimal 7-Variable Model**.

---

## 🛠️ Statistical Methodology
The analysis follows a multi-stage refinement process implemented in **R**:

1. **Diagnosis:** Implementing VIF to identify features like *engine size* and *horsepower* that mask the true impact of individual predictors.
2. **Algorithmic Selection:** Comparing Forward, Backward, and Stepwise selection methods.
3. **Information Criterion:** Applying AICc as a penalty-based approach to prevent overfitting and ensure each variable adds genuine explanatory value.

---

## 📊 Key Results
> [!IMPORTANT]
> **Performance:** The final model achieved a robust **Adjusted R-squared of 0.84**.

- **Significant Predictors:** Identified 7 key variables that drive 84% of price variance.
- **Simplicity & Precision:** Proved that for car valuation, "less is often more" when variables are chosen with statistical precision.

---

## 🚀 Technologies Used
- **Language:** R
- **Key Libraries:** `tidyverse`, `MASS`, `PerformanceAnalytics`, `fwdselect`.
- **Platform:** Kaggle

---

## 🔗 How to Use
1. Clone this repository:
   ```bash
   git clone [https://github.com/Gouda01/CarPriceData]
