# Advanced NLP Homework

## AG News Text Preprocessing and Representation Pipeline

### Project Overview
This project focuses on building a complete Natural Language Processing (NLP) pipeline using the AG News Classification Dataset. It explores how raw news articles can be cleaned, normalized, tokenized, and transformed into numerical representations for NLP applications.

### Objectives
- Explore and understand the AG News dataset.
- Perform text cleaning and preprocessing.
- Apply different tokenization techniques.
- Build a vocabulary and assign numerical token IDs.
- Implement text representation techniques.
- Train and compare Word2Vec models.
- Analyze word similarities using cosine similarity.

### Dataset
**AG News Classification Dataset**

The dataset contains news articles from four categories:
- World
- Sports
- Business
- Sci/Tech

### Project Contents

1. **Data Exploration:** Dataset structure, missing values, duplicates, text lengths, and category distribution.
2. **Text Preprocessing:** Cleaning, normalization, stopword removal, stemming, and lemmatization.
3. **Tokenization:** Sentence, word, character, BPE, WordPiece, and Unigram tokenization.
4. **Vocabulary and Token IDs:** Vocabulary creation, numerical sequences, and unknown-token handling.
5. **Text Representation:** One-Hot Encoding, CountVectorizer, TF-IDF, and Word2Vec.
6. **Final Analysis:** Comparison of methods and answers to the project questions.

### Technologies and Libraries
- Python
- Google Colab
- Pandas and NumPy
- NLTK
- Scikit-learn
- Hugging Face Tokenizers
- Gensim
- Matplotlib and Seaborn

### Repository Files
- `part_1_cleaning.ipynb`
- `Part 2 - Part 5 .ipynb`
- `Final_implementation_.ipynb`

### How to Run
1. Open a notebook using Google Colab.
2. Upload the required AG News dataset files.
3. Install the required libraries if necessary.
4. Run the notebook cells in order.

---

# Transformer-Based AG News Classification

## Project Overview
This project implements a pretrained Transformer model for news classification using the AG News dataset.

## Model
- Model: DistilBERT (`distilbert-base-uncased`)
- Number of classes: 4
- Training epochs: 2
- Batch size: 32
- Maximum sequence length: 128

## Dataset
- Training samples: 120,000
- Testing samples: 7,600
- Categories: World, Sports, Business, Sci/Tech

## Results

| Metric | Score |
|---|---:|
| Accuracy | 94.47% |
| Precision | 94.49% |
| Recall | 94.47% |
| F1-score | 94.48% |

## Technologies
Python, PyTorch, Hugging Face Transformers, Pandas, NumPy, Scikit-learn, Google Colab.

## Notebook
`Transformer_AG_News_DistilBERT.ipynb`

## Conclusion
The fine-tuned DistilBERT model achieved 94.47% accuracy on the AG News test dataset.

### Conclusion
This project demonstrates a practical NLP workflow, from raw text preprocessing to numerical representation and word embedding analysis.

**Project:** Advanced NLP Homework  
**Dataset:** AG News Classification Dataset
