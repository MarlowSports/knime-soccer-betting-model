# knime-soccer-betting-model
End-to-end KNIME pipeline for predicting Asian Handicap soccer outcomes (60% accuracy)

# Soccer Asian Handicap Predictor

End-to-end predictive modeling pipeline built in **KNIME** for forecasting Asian Handicap outcomes in soccer matches.  
Achieved **60% directional hit rate** on validated predictions — significantly above random baseline in a high-noise market.

## Overview
- Data: Thousands of historical rows (matches, teams, stats) cleaned and stacked from public sources.
- Goal: Binary classification of match direction under Asian Handicap.
- Key innovation: Custom score-based cards + K-means clustering as categorical features.

## Pipeline Highlights
1. **Data Preprocessing** — Cleaning, noise removal, feature selection.
2. **Feature Engineering** — Domain-specific scores, rolling averages, clustering for match archetypes.
3. **Modeling**:
   - Regression stage: Linear, Ridge, Lasso, GLM (via H2O) for augmented features.
   - Classification: SVM, Naive Bayes, H2O GLM, KNN, Random Forest ensemble.
4. **Evaluation**: Cross-validation, confusion matrices, 60% accuracy on out-of-sample data.

## Results
- **Hit Rate**: 60% on Asian Handicap directional predictions.
- Edge over bookmaker closing lines (details in notebook/export).
