# NLP Analysis of U.S. Presidential Inaugural Speeches

## Project Overview

This project performs a complete Natural Language Processing (NLP) analysis of U.S. presidential inaugural speeches.

The objective is to analyze:

* recurring political themes,
* sentiment and tone,
* vocabulary evolution over time,
* similarities between speeches,
* thematic patterns in political discourse.

The project was developed as part of an NLP practical assignment and includes:

* data preprocessing,
* linguistic analysis,
* sentiment analysis,
* TF-IDF analysis,
* advanced visualizations,
* interpretation and recommendations.

---

# Project Features

## NLP Preprocessing

* text cleaning
* tokenization
* stopword removal
* lemmatization
* POS tagging
* Named Entity Recognition (NER)

## Basic Analyses

* speech length analysis
* most frequent words
* WordCloud generation
* temporal evolution analysis

## Advanced Analyses

* sentiment analysis (VADER + TextBlob)
* TF-IDF analysis
* speech similarity analysis
* cosine similarity heatmap
* thematic radar chart

## Visualizations

* bar charts
* temporal plots
* heatmaps
* WordClouds
* radar charts
* TF-IDF comparison charts

---

# Dataset

Dataset used:

```text
inaug_speeches.csv
```

Dataset columns:

| Column            | Description         |
| ----------------- | ------------------- |
| Name              | President name      |
| Inaugural Address | Speech title        |
| Date              | Speech date         |
| text              | Full speech content |

---

# Project Structure

```text
presidential-speech-analysis/
│
├── data/
│   └── inaug_speeches.csv
│
├── notebooks/
│   └── analysis.ipynb
│
├── outputs/
│   ├── figures/
│   │   ├── 01_top_20_longest_speeches.png
│   │   ├── 04_top_30_words.png
│   │   ├── 05_global_wordcloud.png
│   │   ├── ...
│   │
│   ├── summary_results.csv
│   ├── topics_lda.csv
│   └── report.pdf
│
├── rapport_Tp_Day_4.pdf
├── README.md
├── requirements.txt
└── .gitignore
```

---

# NLP Pipeline

The project follows this NLP pipeline:

```text
Dataset
   ↓
Data Cleaning
   ↓
Tokenization
   ↓
Stopword Removal
   ↓
Lemmatization
   ↓
POS Tagging & NER
   ↓
Sentiment Analysis
   ↓
TF-IDF Analysis
   ↓
Similarity Analysis
   ↓
Visualizations
   ↓
Interpretation
```

---

# Technologies Used

## Programming Language

* Python 3

## Main Libraries

### Data Manipulation

* pandas
* numpy

### Visualization

* matplotlib
* seaborn
* wordcloud

### NLP

* nltk
* spaCy
* TextBlob
* vaderSentiment

### Machine Learning / Text Mining

* scikit-learn

---

# Installation Guide

## 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd presidential-speech-analysis
```

---

# 2. Create a Virtual Environment

## Windows

```bash
python -m venv venv
venv\Scripts\activate
```

## Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

# 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# 4. Install spaCy English Model

```bash
python -m spacy download en_core_web_sm
```

---

# 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
notebooks/analysis.ipynb
```

---

# Running the Project

Run all notebook cells sequentially:

```text
Kernel → Restart & Run All
```

The notebook will:

* preprocess the speeches,
* perform NLP analyses,
* generate visualizations,
* save outputs automatically.

---

# Generated Outputs

## Figures

All generated visualizations are saved in:

```text
outputs/figures/
```

## CSV Results

Generated CSV files:

* summary_results.csv
* topics_lda.csv

## Final Report

The final PDF report is available in:

```text
outputs/report.pdf
```

---

# NLP Techniques Used

## Tokenization

Splits text into words/tokens.

Example:

```python
["we", "defend", "freedom"]
```

---

# Stopword Removal

Common non-informative words are removed:

* the
* and
* of
* to

---

# Lemmatization

Words are reduced to their root forms.

Examples:

* citizens → citizen
* states → state

---

# POS Tagging

Identifies grammatical categories:

* nouns,
* verbs,
* adjectives,
* adverbs.

---

# Named Entity Recognition (NER)

Detects:

* people,
* countries,
* organizations,
* locations,
* dates.

---

# Sentiment Analysis

Two approaches are used:

## VADER

Returns sentiment scores between:

* -1 (negative)
* +1 (positive)

## TextBlob

Computes:

* polarity,
* subjectivity.

---

# TF-IDF Analysis

TF-IDF identifies words that are:

* important in a speech,
* but not common across all speeches.

This helps highlight historically distinctive vocabulary.

---

# Similarity Analysis

Cosine similarity is used to measure:

* vocabulary similarity,
* thematic similarity between speeches.

Results are visualized using a heatmap.

---

# Visualizations Included

## Main Figures

* Top longest speeches
* Word frequency analysis
* WordCloud
* Sentiment distribution
* Sentiment evolution over time
* TF-IDF comparison
* Similarity heatmap
* Radar thematic analysis

---

# Interpretation Highlights

The analyses reveal:

* recurring political themes,
* evolution of political language,
* differences between historical periods,
* variations in sentiment according to historical context.

Frequently recurring concepts include:

* nation,
* freedom,
* democracy,
* people,
* government,
* security.

---

# Bonus Features

Additional advanced analyses included:

* cosine similarity heatmap,
* thematic radar chart,
* historical comparison analysis,
* advanced visual storytelling.

---

# Reproducibility

To reproduce the project:

1. clone the repository,
2. install dependencies,
3. download the spaCy model,
4. run the notebook sequentially.

All outputs will be generated automatically.

---

# Author

Chifa CHOUCHANE

Data Engineering Student — Supinfo

---

# License

This project was developed for educational and academic purposes.
