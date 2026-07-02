# Task 15: NLP Basics (Text Classification)

## Internship Details
- **Organization:** Edutech Solution
- **Program:** Data Science Internship
- **Task:** Task 15 — NLP Basics (Text Classification)

## Objective
Build a text classifier on IMDB Movie Reviews dataset
using NLP techniques — Tokenization, Stemming, TF-IDF,
and Naive Bayes classifier.

## Dataset Used
- **Name:** IMDB Movie Reviews (NLTK built-in)
- **Reviews:** 2000 (1000 positive + 1000 negative)
- **Source:** nltk.corpus.movie_reviews

## Tools & Libraries
- Python 3
- NLTK (Tokenization, Stemming, Stopwords)
- Scikit-learn (TF-IDF, Naive Bayes)
- Pandas, NumPy, Matplotlib, Seaborn
- Jupyter Notebook

## Steps Performed
1. Loaded IMDB dataset from NLTK corpus
2. Preprocessed text (lowercase, remove special chars)
3. Tokenization and Stopword removal
4. Applied Porter Stemming
5. Analyzed processed data metrics
6. Converted text to TF-IDF vectors (5000 features)
7. Train/test split (80/20)
8. Trained Multinomial Naive Bayes classifier
9. Evaluated accuracy and classification report
10. Plotted confusion matrix and top TF-IDF words

## Model Performance
| Metric | Value |
|--------|-------|
| Accuracy | ~83-85% |
| Positive Precision | ~84% |
| Negative Precision | ~83% |

## Key Findings
- Stopword removal reduces word count by ~60%
- TF-IDF captures important sentiment words well
- Naive Bayes achieves ~83% accuracy on text data

## Files
| File | Description |
|------|-------------|
| task15_nlp.ipynb | Full Jupyter Notebook |
| processed_data_metrics.csv | Text processing metrics |
| text_length_comparison.png | Before/after word count graph |
| confusion_matrix.png | Classification results |
| top_tfidf_words.png | Top positive/negative words |
| README.md | Project documentation |

## Learning Outcome
Understood text preprocessing (tokenization, stemming),
TF-IDF vectorization, and sentiment classification
using Naive Bayes algorithm.
