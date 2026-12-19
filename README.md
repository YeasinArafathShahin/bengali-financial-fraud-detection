
# Bengali Financial Fraud Detection Using Deep Learning

An academic research project exploring deep learning approaches for identifying and classifying Bengali-language financial fraud-related text associated with bKash mobile financial services.

## Overview

Financial fraud and mobile banking scams have become important concerns in Bangladesh. Many people share their experiences of financial fraud, suspicious transactions and unauthorised account access through online platforms using informal Bengali language.

This project explores Natural Language Processing (NLP) and deep learning techniques to analyse Bengali text and classify fraud-related experiences into two categories:

- **Fraud:** Text describing reported financial loss or successful fraudulent activity.
- **Partial Fraud:** Text describing attempted fraud, suspicious activity or situations involving potential financial deception.

The primary objective is to investigate how deep learning architectures can be applied to Bengali text classification in the context of mobile financial fraud.

## Project Objectives

- Analyse Bengali-language financial fraud-related text.
- Perform text cleaning and preprocessing.
- Convert textual information into numerical sequences.
- Implement and explore different deep learning architectures.
- Investigate the effectiveness of CNN and recurrent neural network approaches.
- Examine the potential of hybrid CNN-RNN architectures for Bengali text classification.

## Dataset

The project uses a Bengali-language dataset containing 520 text records related to reported bKash financial fraud experiences.

| Dataset Information | Description |
|---|---|
| Dataset | Bkash Fraud Analysis |
| Total Records | 520 |
| Language | Bengali |
| Text Column | Comments |
| Target Column | Label |
| Fraud | 260 |
| Partial Fraud | 260 |
| Classification Type | Binary Text Classification |

The dataset contains user-reported experiences and comments. It should not be interpreted as a verified collection of fraudulent SMS messages or independently confirmed financial transactions.

## Methodology

The project follows a text classification workflow consisting of the following stages.

### 1. Text Preprocessing

- Bengali text cleaning.
- Removal of unnecessary punctuation and non-Bengali characters.
- Stopword removal experiments.
- Exploration of Bengali stemming.
- Text length analysis.

### 2. Text Representation

- Tokenisation of Bengali text.
- Conversion of words into numerical sequences.
- Vocabulary construction.
- Sequence padding to maintain consistent input dimensions.
- Label encoding for binary classification.

### 3. Deep Learning Models

The following architectures were implemented and explored:

| Model | Description |
|---|---|
| CNN | Extracts local textual patterns using convolutional layers. |
| LSTM | Captures sequential dependencies in Bengali text. |
| BiLSTM | Processes text sequences in both forward and backward directions. |
| CNN-LSTM | Combines convolutional feature extraction with sequential learning. |
| CNN-BiLSTM | Combines convolutional features with bidirectional sequence learning. |

## Model Architecture

The general deep learning workflow is:

1. Bengali text input.
2. Text preprocessing.
3. Tokenisation and sequence padding.
4. Embedding layer.
5. Deep learning architecture.
6. Dense classification layer.
7. Predicted category: Fraud or Partial Fraud.

## Technologies Used

- Python
- TensorFlow
- Keras
- Pandas
- NumPy
- Scikit-learn
- NLTK
- Matplotlib
- Seaborn
- Google Colab
- Jupyter Notebook

## Repository Structure

```text
bengali-financial-fraud-detection/
│
├── Final Code File/
│   ├── CNN_File.ipynb
│   ├── LSTM_File.ipynb
│   ├── BiLSTM_File.ipynb
│   ├── CNN-LSTM code file.ipynb
│   └── CNN-BiLSTM code file.ipynb
│
├── Bkash Fraud Analysis.csv
│
├── Project_Report/
│   └── Bengali_Financial_Fraud_Detection_Report.pdf
│
└── README.md
```

## Research Report

A technical research report was prepared to document the project, including:

- Research background and motivation.
- Dataset description.
- Bengali text preprocessing.
- Deep learning methodology.
- Model architecture descriptions.
- Experimental setup.
- Evaluation methodology.
- Research limitations and future directions.

**Publication Status:** This work is presented as an academic project report. It is not claimed to be a published journal article or publicly published preprint.

## Limitations and Future Work

- The dataset is relatively small and contains only 520 records.
- The two categories represent reported experiences rather than independently verified fraud outcomes.
- Bengali spelling variations and informal expressions create challenges for text processing.
- Model configurations and evaluation procedures require further verification.
- Future work can investigate larger datasets, improved Bengali language representations, transformer-based architectures and more rigorous evaluation strategies.

## Disclaimer

This project is developed for academic and research purposes. It is an exploratory Bengali text classification study and is not a deployed financial fraud detection system.

It is not officially affiliated with or endorsed by bKash.

## About Me

**Yeasin Arafath** — MSc Computer Technology (Master of Electronic &amp; Information Engineering), Harbin Institute of Technology Shenzhen Graduate School (Shenzhen/China)

[LinkedIn](https://www.linkedin.com/in/yeasin-arafath-shahin/) · yeasinarfatshahinbu@gmail.com


