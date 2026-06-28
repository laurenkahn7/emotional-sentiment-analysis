Emotional Sentiment Analysis of Social Media Text

Project Overview

This project uses Python and natural language processing (NLP) to analyze emotional sentiment in social media text. The goal of the project is to explore how emotions such as joy, sadness, anger, fear, love, and surprise appear in short user-generated posts.

This project was created as a beginner-friendly NLP portfolio project to demonstrate data cleaning, exploratory data analysis, visualization, and machine learning classification.

Research Question

How well can a simple machine learning model classify emotions in social media text?

Dataset

The project uses a Kaggle dataset that contains Twitter-style text samples labeled with six emotional categories:

Joy
Sadness
Anger
Fear
Love
Surprise

The original dataset used numeric labels, which were mapped into readable emotion names during the analysis.

Tools and Libraries Used

- Python
- pandas
- matplotlib
- scikit-learn
- TF-IDF Vectorization
- Regression
- Jupyter Notebook

Project Steps

1. Loaded the Dataset

The dataset was loaded from a Parquet file using pandas.

2. Mapped Numeric Labels to Emotion Names

The original labels were stored as numbers. I converted them into readable emotion categories:

| Label | Emotion  |
| ----- | -------- |
| 0     | Sadness  |
| 1     | Joy      |
| 2     | Love     |
| 3     | Anger    |
| 4     | Fear     |
| 5     | Surprise |

3. Checked for Missing Values

The dataset was checked for missing text, labels, and emotion values. No missing values were found.

4. Explored Emotion Distribution

I visualized how often each emotion appeared in the dataset. Joy and sadness appeared most often, while surprise appeared the least often.

![Emotion Distribution](Figures/emotion_distribution.png)

5. Cleaned the Text

The text was cleaned by:

* Lowercasing all text
* Removing punctuation and numbers
* Removing extra spaces

This created a new `clean_text` column for NLP modeling.

6. Created Text Length Features

I created a `word_count` column to examine whether some emotions were expressed in longer or shorter posts.

![Average Word Count by Emotion](Figures/average_word_count_by_emotion.png)

7. Built an Emotion Classification Model

I trained a simple machine learning model using:

- TF-IDF Vectorization to convert text into numeric features
- Logistic Regression to classify each text sample into an emotion category

The dataset sample was split into:

80% training data
 20% testing data

Model Performance

The model achieved an accuracy of **79.25%** on the test set.

Classification Report Summary

| Emotion  | Precision | Recall | F1-Score |
| -------- | --------: | -----: | -------: |
| Anger    |      0.87 |   0.69 |     0.77 |
| Fear     |      0.84 |   0.60 |     0.70 |
| Joy      |      0.73 |   0.96 |     0.83 |
| Love     |      0.88 |   0.42 |     0.57 |
| Sadness  |      0.83 |   0.88 |     0.86 |
| Surprise |      0.88 |   0.32 |     0.46 |

The model performed best on sadness, joy, and anger. It struggled more with love and surprise, likely because those emotions had fewer examples in the dataset.

Confusion Matrix

The confusion matrix shows which emotions the model predicted correctly and which emotions it confused with other categories.

![Confusion Matrix](Figures/Confusion_Matrix.png)

Example Predictions

The trained model was tested on new example sentences.

| Text                                     | Predicted Emotion |
| ---------------------------------------- | ----------------- |
| I feel so happy about this opportunity   | Joy               |
| I feel really sad and disappointed today | Sadness           |
| This situation makes me so angry         | Anger             |
| I am scared about what might happen next | Fear              |
| I love this so much                      | Joy               |
| Wow I did not expect that at all         | Sadness           |

The model correctly identified several clear emotional examples, including joy, sadness, anger, and fear. However, it predicted “I love this so much” as joy and “Wow I did not expect that at all” as sadness. This shows that the model can recognize many emotional patterns, but it may struggle with emotions that overlap in language or appear less often in the dataset.

Key Takeaways

- NLP can be used to identify emotional patterns in user-generated social media text.
- Accuracy alone does not tell the full story of model performance.
-  Precision, recall, and F1-score are important for understanding how well the model performs across each emotion.
-  Class imbalance can affect model performance, especially for less common emotions like love and surprise.
-  A simple TF-IDF and Logistic Regression model can perform well as a first-pass emotion classifier.

Project Files

```text
emotional_sentiment_project
├── data
│   ├── cleaned_twitter_emotion_sample.csv
│   └── example_predictions.csv
├── Figures
│   ├── emotion_distribution.png
│   ├── average_word_count_by_emotion.png
│   └── Confusion_Matrix.png
├── notebook.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

How to Run This Project

1. Clone this repository.

```bash
git clone https://github.com/laurenkahn7/emotional-sentiment-analysis.git
```

2. Install the required packages.

```bash
pip install -r requirements.txt
```

3. Open the notebook.

```bash
jupyter notebook notebook.ipynb
```

Future Improvements

In the future, this project could be expanded by:

* Training the model on the full dataset
* Testing other machine learning models
* Adding a Streamlit app where users can enter text and receive an emotion prediction
* Using transformer-based models for more advanced emotion classification
* Improving performance on underrepresented emotions like love and surprise

Portfolio Relevance

This project demonstrates beginner-to-intermediate skills in Python, data analysis, NLP, machine learning, and UX-relevant emotional analysis. It shows how computational methods can be used to better understand user-generated text and emotional expression online.
