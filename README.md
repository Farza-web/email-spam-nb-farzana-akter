Email Spam Classifier Using Naive Bayes
Author: Farzana Akter

An educational machine learning project that classifies email text as Ham (legitimate email) or Spam using four Naive Bayes experiments.
Project overview
- Task: Binary email text classification
- Dataset: SpamAssassin Kaggle CSV (email_text.csv)
- Dataset size: 5,640 labelled emails
- Labels: 0 = Ham, 1 = Spam
- Class distribution: 4,072 Ham (72.2%) and 1,568 Spam (27.8%)
- Train/test split: 80:20, random_state=42, stratified by label
- Best recorded experiment: CountVectorizer + MultinomialNB
Dataset source and attribution
The project brief identifies the Kaggle dataset as “Emails for spam or ham classification – SpamAssassin” and the original source as the Apache SpamAssassin Public Mail Corpus.
- Kaggle dataset search
- Apache SpamAssassin Public Mail Corpus
The CSV contains label and text. The supplied text is already partly cleaned and has no subject line. The corpus dates from 2002–2005.

Data handling: Do not upload email_text.csv or publish full original email message bodies in this repository. Include the dataset links and attribution instead.
Methods
Preprocessing
The notebook converts text to lowercase, replaces numbers with escapenumber, removes punctuation and common English stopwords, while preserving negation words (no, not, nor). A cleaned text field is created for modeling. The input was already partly processed by the dataset provider.
Four experiments
1. CountVectorizer + MultinomialNB — word-frequency features.
2. TfidfVectorizer + MultinomialNB — TF-IDF weighted features.
3. CountVectorizer(binary=True) + BernoulliNB — binary word-presence features.
4. Numeric features + GaussianNB — character count, word count, number-token count, and URL-token count.
Recorded results
Rows in each confusion matrix represent actual classes; columns represent predicted classes. Class order is Ham (0), Spam (1).
Experiment	TN	FP	FN	TP	Accuracy	Spam precision	Spam recall	Spam F1
MultinomialNB – Count	808	6	22	292	0.9752	0.9799	0.9299	0.9542
MultinomialNB – TF-IDF	814	0	108	206	0.9043	1.0000	0.6561	0.7923
BernoulliNB – Binary	803	11	81	233	0.9184	0.9549	0.7420	0.8351
GaussianNB – Numeric	773	41	281	33	0.7145	0.4459	0.1051	0.1701


The majority-class baseline accuracy is approximately 72.16%. The recorded Precision-Recall plot reports Average Precision (AP) of approximately 0.98 for Count + MultinomialNB, 0.99 for TF-IDF + MultinomialNB, and 0.97 for BernoulliNB.

Main finding: CountVectorizer + MultinomialNB achieved the highest recorded spam-class F1-score and a strong precision-recall balance. TF-IDF had the highest AP in the plotted precision-recall comparison, but lower spam recall at the selected threshold. GaussianNB performed weakest with the selected numeric features.

Reproducibility note: Evaluation outputs changed between development runs. The table above records the earlier four confusion matrices and their corresponding metrics. Before final submission, rerun the notebook from the first cell and regenerate all metrics, classification reports, and confusion matrices from the same predictions so every result is consistent.
Run the notebook
1. Download email_text.csv from the dataset source and keep it outside the public repository.
2. Open Email_Spam_Classifier.ipynb in Jupyter Notebook, JupyterLab, or Google Colab.
3. Install packages from requirements.txt.
4. Update the dataset path in the loading cell for your environment.
5. Run all cells from top to bottom.
Repository contents
Email_Spam_Classifier.ipynb
Project_Summary.pdf
README.md
requirements.txt
Limitations and responsible use
- The SpamAssassin corpus dates from 2002–2005 and may not represent modern spam.
- The dataset may contain source bias and class imbalance.
- The supplied text is partly cleaned, so original capitalization and most punctuation are unavailable.
- Numeric summary features do not preserve full word order or semantic context.
- Naive Bayes assumes conditional independence of features given the class, although words in real messages are often related.
- This is an educational classifier, not a production email security system.
