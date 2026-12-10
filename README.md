HEAD
# Heart Disease (Cardiovascular Disease) Risk Classification

AIT511 Machine Learning: Course Project II, problem 3.6. **Team:** Ritika, Shivam, Gourav.
An educational project. **Not a medical diagnostic tool.**

# Heart_disease_risk_classification
It is a machine learning project in which Heart Disease Risk Classification using patient's health data and lifestyle is performed . The dataset used is "Cardiovascular Disease" by Colewelkins from kaggle . The project includes EDA , Preprocessing and Feature Engineering along with different supervised and unsupervised model used for training.


## Project layout

```
data/
  raw/cardio_data_processed.csv            original dataset (68,205 rows)
  processed/
    processed.csv                     after cleaning (68,005 rows)
    train_jitter_augmented.csv                          cleaned + engineered features + split column
    train.csv / validation.csv / test.csv  70 / 15 / 15 split (47,603 / 10,201 / 10,201)
      
src/
  preprocessing.py                         cleaning, features, split, scaling, CV (shared by everyone)
  evaluation.py                            record_result() → reports/results/<name>.csv; load_results() → combined table
  models_ritika.py / models_shivam.py / models_gaurav.py   each member's tuned model settings: best_models()
  registry.py                              standard model names, save/load final model, predict_risk() for the app
  check_integration.py                     python -m src.check_integration (run before every push)

notebooks/
  01_data_understanding_and_preprocessing.ipynb   Ritika 
  01_eda_original_dataset_unders.ipynb            Ritika
  01_EDA_Preprocessing.ipynb                      Ritika
  02_models_logreg_naive_bayes.ipynb              Ritika: Logistic Regression (baseline), Naive Bayes
  03_models_knn_svm_nn.ipynb                      Shivam: KNN, SVM, Neural network
  04_models_trees.ipynb                           Gourav: Decision Tree, Random Forest, Gradient Boosting, XGBoost
  05_clustering_kmeans_gmm.ipynb                  Ritika: K-Means, GMM risk profiles
  06_final_evaluation.ipynb                       Shivam: final comparison + one-time test (later)
app/streamlit_app.py                              Shivam: Streamlit app
models/                                           fitted preprocessors (+ final model later)
reports/figures/                                  Gourav



## Data

Source: Cardiovascular Disease by Colewelkins , URL : https://www.kaggle.com/datasets/colewelkins/cardiovascular-disease



