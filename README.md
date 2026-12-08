# Email Spam Classifier Using Naive Bayes

**Author:** Farzana Akter

An educational machine learning project that classifies email messages as **Ham (legitimate email)** or **Spam** using four different Naive Bayes experiments.

## Project Overview

| Item | Description |
|---|---|
| Project | Email Spam Classification |
| Task | Binary Text Classification |
| Dataset | SpamAssassin Email Dataset |
| Dataset Size | 5,640 emails |
| Labels | 0 = Ham, 1 = Spam |
| Training Set | 80% |
| Testing Set | 20% |
| Best Recorded Model | CountVectorizer + MultinomialNB |

### Class Distribution

- **Ham:** 4,072 emails (72.2%)
- **Spam:** 1,568 emails (27.8%)

## Project Objectives

The main objectives of this project are:

1. To explore and understand the SpamAssassin email dataset using Exploratory Data Analysis (EDA).
2. To preprocess email text for machine learning.
3. To implement and compare four Naive Bayes classification experiments.
4. To investigate the effects of word frequency, TF-IDF weighting, binary word presence, and numerical email features.
5. To evaluate model performance using classification metrics and confusion matrices.
6. To identify the best-performing model for spam detection.
7. To develop a prediction function for classifying new email messages.

## Dataset Source and Attribution

The dataset used in this project is **"Emails for spam or ham classification – SpamAssassin"**, based on the Apache SpamAssassin Public Mail Corpus.

- [Kaggle Dataset Search](https://www.kaggle.com/datasets?search=Emails%20for%20spam%20or%20ham%20classification%20SpamAssassin)
- [Apache SpamAssassin Public Mail Corpus](https://spamassassin.apache.org/old/publiccorpus/)

The CSV file contains two columns:

- `label`: Email category (0 = Ham, 1 = Spam).
- `text`: Email message content.

The dataset contains 5,640 labelled emails. The supplied text is already partly cleaned and does not include a separate subject line. The original corpus dates from 2002–2005.

**Data handling:** The original `email_text.csv` dataset and full original email message bodies are not included in this public repository. Dataset links and attribution are provided instead.

## Methodology

### 1. Data Inspection and Exploratory Data Analysis

We examined the dataset structure, missing values, duplicate records, and class distribution.

The EDA included:

- Email class distribution.
- Character-length distribution.
- Word-count distribution.
- Top 15 frequent words in Ham and Spam emails.
- Number-token and URL-token analysis.

### 2. Text Preprocessing

The following preprocessing steps were applied:

- Converted text to lowercase.
- Replaced numerical values with the `escapenumber` token.
- Removed punctuation.
- Removed common English stopwords.
- Preserved negation words (`no`, `not`, `nor`).
- Created a cleaned text column for model training.

The supplied dataset was already partly preprocessed, so original capitalization and most punctuation information were unavailable.

### 3. Train-Test Split

We divided the dataset into training and testing sets using stratified sampling.

- Training data: 80% (4,512 emails).
- Testing data: 20% (1,128 emails).
- Random state: 42.
- Stratification: Based on the target labels.

### 4. Model Development

We implemented four Naive Bayes experiments:

| Experiment | Feature Extraction | Classifier |
|---|---|---|
| 1 | CountVectorizer | MultinomialNB |
| 2 | TF-IDF Vectorizer | MultinomialNB |
| 3 | Binary CountVectorizer | BernoulliNB |
| 4 | Numerical Email Features | GaussianNB |

**Feature descriptions:**

- **CountVectorizer:** Represents emails using word-frequency counts.
- **TF-IDF:** Represents words using their term frequency and inverse document frequency.
- **Binary CountVectorizer:** Represents whether a word appears in an email.
- **Numerical Features:** Uses character count, word count, number-token count, and URL-token count.

## Model Evaluation

We evaluated the models using:

- Accuracy
- Spam-class Precision
- Spam-class Recall
- Spam-class F1-score
- ROC-AUC
- Precision-Recall performance (Average Precision)
- Confusion Matrices
- Classification Reports

### Majority-Class Baseline

The majority class in the training data was Ham (label 0).

- Majority-class baseline accuracy: **72.16%**
- Spam percentage in the full dataset: **27.8%**

This baseline helps us understand whether the trained models perform better than simply predicting the majority class.

## Experimental Results

The following table presents the recorded results from the four experiments.

Rows in each confusion matrix represent actual classes, while columns represent predicted classes. The class order is Ham (0), Spam (1).

| Model | TN | FP | FN | TP | Accuracy | Spam Precision | Spam Recall | Spam F1 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| MultinomialNB – Count | 808 | 6 | 22 | 292 | 0.9752 | 0.9799 | 0.9299 | 0.9542 |
| MultinomialNB – TF-IDF | 814 | 0 | 108 | 206 | 0.9043 | 1.0000 | 0.6561 | 0.7923 |
| BernoulliNB – Binary | 803 | 11 | 81 | 233 | 0.9184 | 0.9549 | 0.7420 | 0.8351 |
| GaussianNB – Numeric | 773 | 41 | 281 | 33 | 0.7145 | 0.4459 | 0.1051 | 0.1701 |

### Precision-Recall Results

The recorded Precision-Recall plot showed the following Average Precision (AP) values:

- CountVectorizer + MultinomialNB: approximately 0.98.
- TF-IDF + MultinomialNB: approximately 0.99.
- Binary CountVectorizer + BernoulliNB: approximately 0.97.

TF-IDF achieved the highest Average Precision, while CountVectorizer + MultinomialNB achieved the highest recorded spam-class F1-score.

## Key Findings

1. **Best Overall Experiment:** MultinomialNB with CountVectorizer achieved the highest recorded spam-class F1-score of 0.9542 (95.42%).

2. **Word Frequency:** CountVectorizer performed effectively because word-frequency information helped distinguish spam emails from legitimate messages.

3. **TF-IDF Representation:** TF-IDF achieved the highest recorded Average Precision (approximately 0.99), but its spam recall was lower at the selected classification threshold.

4. **Binary Word Presence:** BernoulliNB provided moderate performance by considering whether words appeared rather than how frequently they occurred.

5. **Numerical Features:** GaussianNB performed weakest because the selected numerical features did not preserve sufficient word-level information.

6. **False Positives and False Negatives:** In the recorded confusion matrices, false negatives were more common than false positives for all four experiments.

7. **Class Imbalance:** The dataset contained more Ham emails (72.2%) than Spam emails (27.8%). Therefore, we considered precision, recall, F1-score, and confusion matrices in addition to accuracy.

## Prediction Demonstration

We developed a prediction function using the selected CountVectorizer + MultinomialNB model.

The function:

- Accepts a new email message.
- Applies the same text preprocessing.
- Predicts whether the email is Spam or Ham.
- Displays the predicted Spam probability.
- Handles empty input.

Example output from the demonstration:

```text
Predicted class: Spam
Spam probability: 0.9774
```

This demonstrates the model's ability to classify new hypothetical email messages.

## Conclusion

We compared four Naive Bayes experiments using different text representations and numerical features. Among the four experiments, MultinomialNB with CountVectorizer achieved the highest recorded spam-class F1-score and provided a strong balance between spam precision and recall.

The experiments demonstrate that word-frequency-based text representation can be effective for spam classification on this dataset. The results also show that the choice of feature extraction method has an important impact on model performance.

## Limitations

- **Old Dataset:** The SpamAssassin corpus dates from 2002–2005 and may not represent modern spam language and patterns.
- **Class Imbalance:** The dataset contains more Ham emails than Spam emails.
- **Dataset Bias:** The dataset may contain source-related bias and may not represent all types of email messages.
- **Partially Cleaned Text:** Original capitalization and most punctuation information were unavailable.
- **Limited Numerical Features:** Numerical summary features do not preserve complete word sequences or semantic information.
- **Naive Bayes Independence Assumption:** Naive Bayes assumes that features are conditionally independent given the class, although words in real emails are often related.
- **Educational Purpose:** This project is not a production-ready email security system.

## Future Work

In future work, we can:

- Use more recent and diverse email datasets.
- Explore additional text preprocessing and feature extraction techniques.
- Compare Naive Bayes with other machine learning algorithms.
- Investigate advanced NLP and deep learning approaches.
- Evaluate the model on unseen datasets to measure its generalization ability.

## Repository Structure

```text
email-spam-nb-farzana-akter/
│
├── Email-spam-nb-farzana-akter
├── Project_Summary.pdf
├── README.md
└── requirements.txt
```

## How to Run the Project

1. Clone or download this repository.
2. Download the dataset from the provided Kaggle source.
3. Keep the original dataset outside the public repository.
4. Install the required Python packages:

```bash
pip install -r requirements.txt
```

5. Open `Email_Spam_Classifier.ipynb` using Jupyter Notebook, JupyterLab, or Google Colab.
6. Update the dataset file path in the data-loading cell.
7. Run all notebook cells from beginning to end.

## Requirements

The project uses:

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Responsible Use

This project is developed for educational and academic purposes only. The notebook is not connected to any personal or company mailbox. Full original email message bodies are not published in this public repository.

---

**Author:** Farzana Akter  
**Project:** Email Spam Classifier Using Naive Bayes
