# Default of Credit Card Clients — Classification

**Short overview**  
Small project analyzing the UCI “Default of Credit Card Clients” dataset to predict next-month defaults. Focus: EDA, preprocessing, model comparison, and interpretation.

**Data**  
- 30,000 clients from UCI ML Repository.  
- Target: `default payment next month` (0 = no, 1 = yes).

**What I did**  
- Cleaned undocumented categories, removed low-correlation features, scaled inputs, and used an 80/20 stratified split.  
- Trained Logistic Regression, Decision Tree, Random Forest, KNN, and Naive Bayes.  
- Evaluated with ROC-AUC (primary), balanced accuracy, precision, recall, F1.

**Key result**  
- **Random Forest** chosen (ROC-AUC = **0.7569**, Balanced Accuracy = **0.6829**). Recall for defaults ≈ **47%** (room for improvement).

**Files**  
- `credit_card_default_classification.ipynb` — full analysis and plots.

**Next steps**  
Hyperparameter tuning, resampling/cost-sensitive learning, feature engineering, try XGBoost/LightGBM.
