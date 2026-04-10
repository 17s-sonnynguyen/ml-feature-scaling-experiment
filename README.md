# Feature Scaling in Real Estate Price Prediction

## Overview
This project explores the impact of **feature scaling techniques** on machine learning model performance using a large Russian real estate dataset.

Rather than building a complex pipeline, the focus is on answering a key question:

> Does feature scaling actually improve model performance?

## Dataset
- Source: Kaggle (Russian Real Estate Dataset)
- Size: ~5.4 million rows
- Features include:
  - Property characteristics (area, rooms, kitchen area)
  - Location data (latitude, longitude, region)
  - Building information (type, floors)
  - Temporal data (date, time)

## Objective
To evaluate how different feature scaling techniques affect model performance using a controlled experimental setup.

## Methodology

### 1. Data Cleaning
- Removed invalid values such as negative prices and negative room counts
- Handled extreme outliers using quantile-based clipping
- Converted date and time into usable features

### 2. Baseline Model (No Scaling)
- Model: Linear Regression
- Metrics:
  - RMSE
  - MAE
  - R² Score

### 3. Feature Scaling Techniques
The following scaling methods were applied:
- **StandardScaler** (Z-score normalization)
- **MinMaxScaler** (range scaling)
- **RobustScaler** (median and IQR-based scaling)

### 4. Controlled Experiment
- The same model was used across all experiments
- Only the scaling method was changed
- Performance was compared using identical evaluation metrics

## Results

| Method          | RMSE      | MAE       | R² Score |
|-----------------|-----------|-----------|----------|
| No Scaling      | 2646415   | 1753928   | 0.5285   |
| StandardScaler  | 2646415   | 1753928   | 0.5285   |
| MinMaxScaler    | 2646415   | 1753928   | 0.5285   |
| RobustScaler    | 2646415   | 1753928   | 0.5285   |

## Key Insights
- Feature scaling had **no impact** on Linear Regression performance
- This demonstrates that **Linear Regression is scale-invariant**
- Scaling techniques changed feature distributions but not predictive outcomes

## Conclusion
This project highlights an important principle in machine learning:

> Feature scaling is not universally beneficial—it depends on the model being used.

While scaling is essential for models like KNN, SVM, and neural networks, it does not influence Linear Regression in terms of predictive performance.

## Project Structure
1. Problem Definition
2. Dataset Overview
3. Data Cleaning & Preprocessing
4. Baseline Model (No Scaling)
5. Feature Scaling Techniques
6. Model Training with Scaling
7. Results & Comparison
8. Insights & Takeaways
9. Dataset Dictionary

## Future Improvements
- Evaluate scaling impact on scale-sensitive models such as KNN and SVM
- Add feature distribution visualizations before and after scaling
- Implement full ML pipelines for reproducibility

## Takeaway
Understanding **when** to apply a technique is more important than applying it by default.

This project emphasizes intentional, model-aware preprocessing decisions in data science.