# Natural Language Processing (NLP) – MSc Project

## Project Overview

This project explores Natural Language Processing techniques through two practical applications: an intelligent spelling correction system and a supervised consumer complaint classification system.

It was developed as part of my MSc in Data Science and Business Analytics at Asia Pacific University (APU), Malaysia.

The project demonstrates how NLP techniques can be used to identify spelling errors, suggest corrections based on context and automatically classify financial consumer complaints.

## Project Objectives

- Explore practical Natural Language Processing techniques.
- Develop a probabilistic spelling correction system.
- Detect both non-word and real-word spelling errors.
- Apply edit distance and bigram language modelling.
- Implement a noisy channel model for spelling correction.
- Develop a supervised text classification application.
- Deploy an interactive NLP application using Streamlit.

## Part 1 – Spelling Correction System

Developed using Python in Jupyter Notebook.

The system identifies spelling errors and suggests suitable corrections based on spelling similarity and surrounding context.

### Key Features

- Detect non-word spelling errors.
- Detect real-word spelling errors using context.
- Generate alternative spelling suggestions.
- Calculate minimum edit distance.
- Rank correction suggestions.
- Highlight spelling errors in the text editor.
- Browse and search the dictionary.
- Support text input of up to 500 characters.

### NLP Techniques Used

**1. Bigram Language Model**

Uses relationships between neighbouring words to determine which word is more suitable in a sentence.

**2. Edit Distance**

Implements:
- Levenshtein Distance
- Damerau-Levenshtein Distance

These techniques measure the difference between incorrectly spelled words and possible corrections.

**3. Noisy Channel Model**

Estimates the likelihood that an intended word was changed into an incorrectly typed word.

The implementation considers:
- Character insertions
- Character deletions
- Character substitutions
- Character transpositions
- Keyboard proximity and common spelling confusions

**4. Candidate Generation**

Generates possible corrections using one-edit and two-edit variations and filters them against the dictionary.

**5. Language Model Smoothing**

Implements Kneser-Ney smoothing and Laplace smoothing to estimate word probabilities.

### Dataset

The spelling correction system uses medical science text from PubMed/MEDLINE abstracts.

- Domain: Medical Science
- Source: National Library of Medicine (NCBI)
- Target corpus size: Approximately 300,000 words
- Minimum assignment requirement: 100,000 words

The corpus is downloaded through the NCBI E-utilities API and cached locally.

## Part 2 – Consumer Complaint Classification

Developed as a supervised text classification application.

The application accepts consumer complaint narratives and predicts the relevant financial product category.

### Classification Categories

- Credit Card
- Credit Reporting
- Debt Collection
- Mortgages and Loans
- Retail Banking

### Application Features

- Text input for consumer complaints.
- Automatic complaint classification.
- Predicted category display.
- Category descriptions.
- Warning for very short complaint text.

### Deployment

The application uses Streamlit to provide an interactive web interface.

The trained classification model is loaded using Joblib.

## Technologies Used

**Programming**
- Python

**Natural Language Processing**
- Bigram Language Models
- Levenshtein Distance
- Damerau-Levenshtein Distance
- Noisy Channel Model
- Kneser-Ney Smoothing
- Laplace Smoothing

**Application Development**
- Streamlit
- HTML
- CSS
- JavaScript

**Other Tools**
- Jupyter Notebook
- Joblib
- NCBI E-utilities API

## Repository Structure

```text
MSc-NLP-Spelling-Correction-and-Text-Classification/
│
├── README.md
│
├── spelling-correction/
│   └── spelling_correction.ipynb
│
├── complaint-classification/
│   ├── app.py
│   ├── start_app.bat
│   ├── best_complaint_classifier.joblib
│   └── label_map.json
│
├── dataset/
│   └── pubmed_corpus.txt
│
├── requirements.txt
│
└── reports/
    └── NLP_Assignment_Report.pdf
```

## Running the Applications

### Spelling Correction System

1. Install Python and Jupyter Notebook.
2. Open `spelling_correction.ipynb`.
3. Update the NCBI contact email in the configuration section.
4. Run the notebook cells in order.
5. Allow the system to download and process the PubMed corpus.
6. Open the spelling correction GUI.

### Consumer Complaint Classifier

1. Install the required Python packages.
2. Ensure the trained model and label mapping files are in the same directory as `app.py`.
3. Run the application:

```bash
streamlit run app.py
```

Alternatively, on Windows, run:

```text
start_app.bat
```

## Author

**Mohammad Taha Nadwi**

MSc Data Science and Business Analytics  
BSc (Hons) Computing Graduate with Distinction

GitHub: [@MohammadTahaNadwi](https://github.com/MohammadTahaNadwi)

---

**Academic Project:** Natural Language Processing  
**Institution:** Asia Pacific University (APU), Malaysia
