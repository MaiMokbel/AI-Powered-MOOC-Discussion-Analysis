### MOOC Discussion Analysis using NLP and Machine Learning

### Overview

This project applies Natural Language Processing (NLP) and Machine Learning techniques to analyze comments from Massive Open Online Courses (MOOCs). The goal is to automatically classify student comments according to three important educational indicators:

- Sentiment
- Confusion
- Urgency

The project follows a complete machine learning pipeline, starting from data exploration and preprocessing, through feature engineering and text vectorization, to training and evaluating several classification models.

---

### Objectives

- Analyze MOOC discussion comments.
- Clean and preprocess textual data.
- Extract meaningful text features.
- Handle class imbalance using SMOTE.
- Compare multiple machine learning algorithms.
- Evaluate model performance using different metrics.
- Identify the best-performing model for each prediction task.

---

### Features

- Complete Exploratory Data Analysis (EDA)
- Missing value handling
- Duplicate removal
- Text cleaning and normalization
- Tokenization
- Stop-word removal
- Lemmatization
- TF-IDF Vectorization
- Numeric feature engineering
- Feature selection using Chi-Square
- Class imbalance handling with SMOTE
- Model comparison
- Hyperparameter tuning
- Cross-validation
- Performance visualization

---

### Dataset

The project uses a MOOC discussion dataset containing student comments and three target variables:

- Sentiment (1–7)
- Confusion (1–7)
- Urgency (1–7)

For better classification performance, the original 7-point labels are converted into three classes:

- Low
- Medium
- High

---

### Exploratory Data Analysis

The notebook performs several exploratory analyses including:

- Dataset overview
- Missing values inspection
- Target distribution
- Correlation heatmap
- Word count analysis
- Character count analysis
- Question mark frequency
- Exclamation mark frequency
- Pair plots
- Text length distribution

---

### Text Preprocessing

The preprocessing pipeline includes:

- Lowercase conversion
- Removing punctuation
- Removing numbers
- Removing URLs
- Removing stop words
- Tokenization
- Lemmatization
- Cleaning special characters

The processed text is stored separately to preserve the original comments.

---

### Feature Engineering

In addition to TF-IDF features, several handcrafted numerical features are extracted:

- Word count
- Character count
- Number of question marks
- Number of exclamation marks

These numerical features are combined with TF-IDF vectors to improve model performance.

---

### Feature Extraction

TF-IDF Vectorizer settings:

- Unigrams and Bigrams
- Maximum document frequency filtering
- Minimum document frequency threshold

Feature selection is then applied using:

- SelectKBest
- Chi-Square (χ²)

---

### Handling Class Imbalance

Because the dataset is imbalanced, the project applies:

- SMOTE (Synthetic Minority Over-sampling Technique)

SMOTE is applied **only to the training data** to prevent data leakage.

---

### Machine Learning Models

The following classifiers are trained and compared:

- Naive Bayes
- Support Vector Machine (Linear SVM)
- Logistic Regression
- Random Forest
- AdaBoost

---

### Model Evaluation

Each model is evaluated using:

- Accuracy
- Precision
- Recall
- Weighted F1 Score
- Classification Report
- Confusion Matrix
- Cross Validation

---

### Hyperparameter Tuning

GridSearchCV is used to optimize the Support Vector Machine classifier by searching for the best regularization parameter.

---

### Visualizations

The notebook generates several visualizations including:

- Target class distributions
- Correlation heatmaps
- Word count histograms
- Scatter plots
- Pair plots
- Accuracy comparison between models
- Weighted F1 comparison
- Feature importance (Random Forest)

---
### Results
<img width="1766" height="495" alt="image" src="https://github.com/user-attachments/assets/ccbaa5f6-a16e-48f6-aac2-e73f9f7fd053" />

<img width="778" height="666" alt="image" src="https://github.com/user-attachments/assets/aeafa71d-924a-4ded-bf4c-b5d0a2e70d99" />

<img width="1073" height="587" alt="image" src="https://github.com/user-attachments/assets/75baabd8-d300-4d8e-873d-be0a2202f28b" />

<img width="846" height="583" alt="image" src="https://github.com/user-attachments/assets/ce714587-a90a-4a5b-ae94-2e170a73a9ae" />

<img width="832" height="797" alt="image" src="https://github.com/user-attachments/assets/57dfe1c0-b385-42e0-9102-ed51cc7621da" />

<img width="837" height="486" alt="image" src="https://github.com/user-attachments/assets/30f1005c-ecff-4939-9326-9e8b2a7b3d81" />



---
### Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- Scikit-learn
- SciPy
- imbalanced-learn (SMOTE)

---

### Project Workflow

1. Load Dataset
2. Exploratory Data Analysis
3. Data Cleaning
4. Feature Engineering
5. Text Preprocessing
6. TF-IDF Vectorization
7. Feature Selection
8. Train/Test Split
9. SMOTE Oversampling
10. Model Training
11. Model Evaluation
12. Hyperparameter Tuning
13. Performance Comparison
14. Best Model Selection

---

### Future Improvements

- Experiment with Word2Vec and FastText embeddings.
- Perform explainable AI analysis using SHAP or LIME.
- Add deep learning models (LSTM, GRU, Transformer).
