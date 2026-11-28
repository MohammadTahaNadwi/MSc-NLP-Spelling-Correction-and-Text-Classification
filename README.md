# Natural Language Processing (NLP) – MSc Project

## Project Overview

This project explores Natural Language Processing (NLP) through two practical applications: a spelling correction system and a supervised consumer complaint classification system.

It was developed as part of my MSc in Data Science and Business Analytics at Asia Pacific University (APU), Malaysia.

The project demonstrates how NLP techniques can identify spelling errors, suggest suitable corrections based on context and automatically classify financial consumer complaints.

## Project Objectives

- Explore practical Natural Language Processing techniques.
- Develop a probabilistic spelling correction system.
- Detect non-word and real-word spelling errors.
- Apply bigram language modelling and edit distance.
- Implement a noisy channel model for spelling correction.
- Develop supervised text classification models.
- Perform model tuning and evaluation.
- Deploy a text classification application using Streamlit.

## Question 1 – Spelling Correction System

A probabilistic spelling correction system developed using Python and Jupyter Notebook.

The system identifies spelling mistakes and suggests suitable corrections using spelling similarity and contextual information.

### Key Features

- Detect non-word spelling errors.
- Detect real-word spelling errors using context.
- Generate alternative spelling suggestions.
- Calculate minimum edit distance.
- Rank possible corrections.
- Highlight spelling errors in text.
- Search and explore dictionary words.
- Support text input of up to 500 characters.

### NLP Techniques

**1. Bigram Language Model**

Uses relationships between neighbouring words to identify suitable words based on sentence context.

**2. Edit Distance**

Measures the difference between incorrectly spelled words and possible corrections.

Techniques explored include:
- Levenshtein Distance
- Damerau-Levenshtein Distance

**3. Noisy Channel Model**

Estimates the probability that an intended word was incorrectly typed or transformed into another word.

**4. Candidate Generation**

Generates possible corrections based on character insertions, deletions, substitutions and transpositions.

**5. Language Model Smoothing**

Explores probability smoothing techniques to improve language model predictions.

### Dataset

The spelling correction system uses a medical science text corpus.

- Domain: Medical Science
- Corpus requirement: At least 100,000 words
- Source: PubMed/MEDLINE

## Question 2 – Supervised Text Classification

This component focuses on developing supervised machine learning models for text classification.

The selected application is consumer complaint classification.

The objective is to automatically identify the financial product category associated with a consumer complaint narrative.

### Classification Categories

- Credit Card
- Credit Reporting
- Debt Collection
- Mortgages and Loans
- Retail Banking

### Main Tasks

- Dataset exploration and analysis.
- Text preprocessing.
- Feature extraction.
- Supervised text classification.
- Hyperparameter tuning.
- Model evaluation and comparison.
- Selection of the best-performing model.

The complete Question 2 implementation and supporting files are provided in the `Question_2_Text_Classification` folder as a ZIP archive.

## Complaint Classification Deployment

A Streamlit application was developed to demonstrate the consumer complaint classification system.

### Application Features

- Accepts consumer complaint text.
- Predicts the relevant financial product category.
- Displays the predicted category.
- Provides a description of the predicted category.
- Warns users when the submitted complaint is too short.

### Classification Categories

| Category | Description |
|---|---|
| Credit Card | Credit card-related complaints |
| Credit Reporting | Credit reports and credit scores |
| Debt Collection | Debt collection-related complaints |
| Mortgages and Loans | Mortgage and lending complaints |
| Retail Banking | Banking accounts and transactions |

### Technologies Used

**Programming**
- Python

**Natural Language Processing**
- Bigram Language Models
- Edit Distance
- Noisy Channel Model
- Language Modelling

**Machine Learning**
- Scikit-learn
- Joblib

**Application Development**
- Streamlit

**Development Environment**
- Jupyter Notebook
- Visual Studio Code

## Repository Structure

```text
MSc-NLP-Spelling-Correction-and-Text-Classification/
│
├── README.md
│
├── Question_1_Spelling_Correction/
│   └── spelling_correction.ipynb
│
├── Question_2_Text_Classification/
│   └── Question_2.zip
│
├── Complaint_Classifier_Deployment/
│   ├── app.py
│   ├── start_app.bat
│   ├── label_map.json
│   └── best_complaint_classifier.joblib
│
└── requirements.txt
```

## Running the Applications

### Question 1 – Spelling Correction

1. Install Python and Jupyter Notebook.
2. Open `spelling_correction.ipynb`.
3. Configure the required corpus settings.
4. Run the notebook cells in order.
5. Follow the notebook instructions to launch the spelling correction system.

### Question 2 – Text Classification

1. Navigate to the `Question_2_Text_Classification` folder.
2. Extract `Question_2.zip`.
3. Follow the instructions provided in the extracted files to run the classification experiments.

### Complaint Classifier Deployment

1. Install the required Python packages.
2. Ensure the trained model and `label_map.json` are in the same directory as `app.py`.
3. Run the application:

```bash
streamlit run app.py
```

Alternatively, on Windows, run:

```text
start_app.bat
```

## Learning Outcomes

Through this project, I gained practical experience in:

- Natural Language Processing.
- Probabilistic language modelling.
- Spelling error detection and correction.
- Text preprocessing and analysis.
- Supervised text classification.
- Machine learning model evaluation.
- NLP application development and deployment.

## Author

**Mohammad Taha Nadwi**

MSc Data Science and Business Analytics  
BSc (Hons) Computing Graduate with Distinction

GitHub: [@MohammadTahaNadwi](https://github.com/MohammadTahaNadwi)

---

**Academic Project:** Natural Language Processing (NLP)  
**Institution:** Asia Pacific University (APU), Malaysia
