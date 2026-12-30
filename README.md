# Twitter Airline Sentiment Analysis

A Natural Language Processing (NLP) and Machine Learning project that analyzes customer opinions about US airlines using Twitter data. The project classifies tweets into **Positive, Negative, and Neutral** sentiment categories.

## Project Overview

This project explores airline customer feedback through sentiment analysis. Text preprocessing and TF-IDF vectorization are used to convert tweets into numerical features, followed by machine learning models to predict sentiment.

## Dataset

- **Dataset:** Twitter US Airline Sentiment
- **Original records:** 14,640 tweets
- **Airlines covered:** 6
- **Sentiment categories:** Positive, Negative, Neutral

The dataset contains customer tweets and their corresponding sentiment labels.

## Technologies Used

- Python
- Google Colab
- Pandas & NumPy
- Matplotlib & Seaborn
- NLTK
- Scikit-learn
- TF-IDF Vectorization
- Joblib

## Project Workflow

### 1. Data Cleaning
- Removed duplicate records.
- Handled conflicting sentiment labels.
- Removed unnecessary columns.
- Checked missing values and data consistency.

### 2. Exploratory Data Analysis (EDA)
- Analyzed sentiment distribution.
- Examined airline-wise sentiment patterns.
- Visualized customer feedback trends.

### 3. Text Preprocessing
- Converted text to lowercase.
- Removed URLs, mentions, punctuation, and unwanted characters.
- Applied stopword removal while preserving negation words.
- Applied lemmatization.

### 4. Feature Extraction
Used **TF-IDF Vectorization** with a maximum of 5,000 features to convert text into numerical representations.

### 5. Model Training

Three machine learning algorithms were trained and evaluated:

- Logistic Regression
- Decision Tree
- Random Forest

The dataset was divided into training and testing sets using an 80:20 stratified split.

## Model Performance

| Model | Accuracy | Macro F1 | Weighted F1 |
|---|---:|---:|---:|
| Logistic Regression | 79.09% | 0.7092 | 0.7794 |
| Decision Tree | 65.27% | 0.6215 | 0.6721 |
| Random Forest | 73.67% | 0.6846 | 0.7451 |

**Best Performing Model: Logistic Regression**

Logistic Regression achieved the highest accuracy and macro F1-score among the three evaluated models.

## Prediction Examples

The trained model was tested with new customer statements:

| Customer Feedback | Predicted Sentiment |
|---|---|
| The flight was amazing and the staff were wonderful | Positive |
| My flight was delayed for five hours and nobody helped | Negative |
| I am not happy with the airline service | Negative |
| Thank you for the excellent customer support | Positive |

## Project Files

- `Twitter_Airline_Sentiment_Analysis.ipynb` – Complete project notebook.
- `cleaned_airline_sentiment.csv` – Cleaned dataset.
- `model_comparison.csv` – Model evaluation results.
- `sentiment_model/` – Saved Logistic Regression model and TF-IDF vectorizer.
- `visualizations/` – Project charts and visual outputs.

## Key Findings

- Negative sentiment represents the largest portion of customer feedback.
- Logistic Regression performed better than the other evaluated models.
- The model identifies negative sentiment more effectively than neutral and positive sentiment.
- Class imbalance and mixed-sentiment statements can affect prediction performance.

## Conclusion

This project demonstrates how Natural Language Processing and Machine Learning can be used to analyze customer opinions and classify airline-related feedback.

It also highlights the importance of text preprocessing, feature extraction, model evaluation, and understanding model limitations in a real-world sentiment analysis task.

---

**Project Type:** Data Analytics | Natural Language Processing | Machine Learning
