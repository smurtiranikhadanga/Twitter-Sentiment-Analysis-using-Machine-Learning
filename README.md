# Twitter Sentiment Analysis using Machine Learning

## Overview

This project performs **Sentiment Analysis** on Twitter data using **Natural Language Processing (NLP)** and **Machine Learning** techniques. The goal is to classify tweets into **Positive**, **Negative**, or **Neutral** sentiments. The project includes data preprocessing, feature engineering, model training, evaluation, and visualization to gain insights into public opinion.

---

## Objectives

* Perform sentiment analysis on Twitter text.
* Clean and preprocess textual data using NLP techniques.
* Convert text into numerical features using TF-IDF.
* Train and compare multiple machine learning models.
* Evaluate model performance using various metrics.
* Visualize sentiment distribution and analysis results.

---

## Dataset

**Dataset:** Twitter Sentiment Dataset

Source: https://www.kaggle.com/datasets/saurabhshahane/twitter-sentiment-dataset

The dataset contains tweets along with their corresponding sentiment labels:

* **1** → Positive
* **0** → Neutral
* **-1** → Negative

---

## Technologies Used

* Python
* Google Colab
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* WordCloud
* Regular Expressions (re)

---

## Project Workflow

1. Import required libraries
2. Load the dataset
3. Perform Exploratory Data Analysis (EDA)
4. Handle missing and duplicate values
5. Clean and preprocess text data
6. Generate word clouds
7. Convert text into TF-IDF features
8. Split dataset into training and testing sets
9. Train machine learning models
10. Evaluate model performance
11. Visualize the results
12. Predict sentiment for custom text

---

## NLP Techniques

* Convert text to lowercase
* Remove URLs
* Remove usernames (@mentions)
* Remove hashtags
* Remove punctuation
* Remove numbers
* Remove extra white spaces

---

## Feature Engineering

* TF-IDF Vectorization

TF-IDF converts textual data into numerical vectors that can be processed by machine learning algorithms.

---

## Machine Learning Models

* Naive Bayes
* Logistic Regression
* Support Vector Machine (Linear SVM)

---

## Evaluation Metrics

* Accuracy Score
* Precision
* Recall
* F1-Score
* Confusion Matrix

---

## Visualizations

The project includes the following visualizations:

* Sentiment Distribution
* Missing Values Heatmap
* Tweet Length Distribution
* Positive Word Cloud
* Negative Word Cloud
* Most Common Words
* Confusion Matrix
* Model Accuracy Comparison

---

## Project Structure

```
Twitter-Sentiment-Analysis/
│
├── Sentiment_Analysis.ipynb
├── Semtiment_Analysis.ipnyb-Colab.pdf
├── Twitter_Data.csv
├── README.md

```

---

## Results

The trained models successfully classify tweets into positive, negative, and neutral sentiments. Their performance is compared using accuracy scores, classification reports, and confusion matrices to identify the best-performing model.

---

## Future Improvements

* Remove stopwords
* Apply stemming and lemmatization
* Hyperparameter tuning using GridSearchCV
* Deep Learning models (LSTM, GRU)
* BERT-based sentiment analysis
* Deploy the model using Streamlit or Flask

---

## Installation

Clone the repository:

```bash
git clone https://github.com/your-username/Twitter-Sentiment-Analysis.git
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Run the Jupyter Notebook or Google Colab notebook to reproduce the analysis.

---

## Author

** Smurti Rani Khadanga **

B.Tech CSE (AI & ML)

---

## License

This project is created for educational and learning purposes.
