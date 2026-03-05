**Project Overview**
          EcoType is an end-to-end machine learning project that predicts forest cover types (7 classes) for a given geographical patch of land using cartographic variables such as elevation, slope, soil type, and wilderness area designation.
          The project covers the complete ML lifecycle — from raw data exploration to a deployed interactive web app.
          Domain: Environmental Data & Geospatial Predictive Modeling

          
**Project Workflow**

  1. Data Collection        → Load dataset, understand structure
  2. Data Understanding     → EDA with .shape, .info(), .describe(), .value_counts()
  3. Data Cleaning          → Handle missing values, outliers, skewness
  4. Feature Engineering    → Derived features, encoding, saving encoders
  5. EDA                    → Univariate, bivariate analysis, visualizations
  6. Class Imbalance        → SMOTE 
  7. Feature Selection      → Feature importance, correlation analysis
  8. Model Building         → Train & evaluated 5 classification models
  9. Hyperparameter Tuning  → GridSearchCV / RandomizedSearchCV
  10. Model Saving          → Best model saved as .pkl
  11. Streamlit App         → Interactive UI for real-time predictions

      
**Models Built**


    🌲 Random Forest
    🌿 Decision Tree
    📈 Logistic 
    🔵 K-Nearest 
    ⚡ XGBoostGradient


**Each model is evaluated using:**

    Accuracy Score
    Confusion Matrix
    Classification Report (Precision, Recall, F1-Score)

    
 **Deployed** 
 
         Streamlit APP
