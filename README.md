# Roman Urdu NLP and Word2Vec

## Project Overview

This project explores Natural Language Processing (NLP) techniques for analyzing and processing Roman Urdu text. It focuses on exploratory data analysis, text preprocessing, normalization, and learning word representations using the Word2Vec model.

The project demonstrates how unstructured textual data can be processed into meaningful numerical representations and how word embeddings can be visualized in a two-dimensional space using Principal Component Analysis (PCA).

## Objectives

- Explore and analyze a Roman Urdu text corpus.
- Perform exploratory data analysis to understand text characteristics and word distributions.
- Apply text preprocessing and normalization techniques.
- Remove commonly occurring stopwords using a custom Roman Urdu stopword list.
- Handle repeated characters and remove non-alphabetic tokens.
- Train a Word2Vec model to generate word embeddings.
- Visualize learned word representations using PCA.

## Technologies and Libraries

- **Python** – Programming language.
- **NLTK** – Text tokenization.
- **Gensim** – Word2Vec model training.
- **Pandas** – Data handling.
- **NumPy** – Numerical computing.
- **Matplotlib** – Data visualization.
- **Scikit-learn** – Principal Component Analysis (PCA).
- **WordCloud** – Text frequency visualization.
- **Regular Expressions (re)** – Text cleaning and normalization.

## Project Workflow

### 1. Dataset Loading

The project uses a Roman Urdu text dataset provided for the NLP assignment. The text corpus is loaded and prepared for further exploration and processing.

**Note:** The original dataset is not included in this repository.

### 2. Exploratory Data Analysis (EDA)

Initial exploration is performed to understand the structure and characteristics of the textual data.

The following analyses are performed:

- Inspection of text samples.
- Calculation of total number of text lines.
- Average sentence length calculation.
- Identification of unique words.
- Identification of the ten most frequent words.
- Detection of words containing repeated characters.
- Generation of a word cloud.

### 3. Text Preprocessing

Several preprocessing operations are applied to prepare the text for Word2Vec training.

**Lowercase Conversion:** Converts all text into lowercase to maintain consistency.

**Whitespace and Empty Line Removal:** Removes unnecessary whitespace and short empty entries.

**Tokenization:** Divides sentences into individual tokens using NLTK's word tokenizer.

**Stopword Removal:** Removes commonly occurring Roman Urdu words using a manually defined stopword list.

**Repeated Character Normalization:** Reduces consecutive repeated characters to a single character using regular expressions.

**Non-Alphabetic Character Removal:** Retains alphabetic tokens using Python's `isalpha()` method.

**Text Reconstruction:** Reconstructs the cleaned tokens into sentences for Word2Vec training.

### 4. Word2Vec Model Training

The Gensim Word2Vec model is trained on the preprocessed text corpus to learn distributed word representations.

The model uses the following parameters:

| Parameter | Value |
|---|---:|
| Vector Size | 100 |
| Context Window | 5 |
| Minimum Word Count | 5 |
| Workers | 4 |

The trained model learns 100-dimensional vector representations of words based on their surrounding context.

### 5. Word Embedding Visualization using PCA

Principal Component Analysis (PCA) is applied to reduce the dimensionality of the learned word vectors from 100 dimensions to 2 dimensions.

The resulting two-dimensional representations are plotted using Matplotlib, with individual words annotated to visualize their distribution in the embedding space.

## Results and Visualizations

### Figure 1: Word Embedding Visualization using PCA

The first visualization presents the learned Word2Vec word embeddings after dimensionality reduction using PCA.

Each point represents a word from the trained vocabulary, positioned according to its reduced two-dimensional vector representation.

This visualization provides an overview of how words are distributed within the learned embedding space.

![Word2Vec Word Embeddings using PCA](visualizations/word_embedding_pca.png)

### Figure 2: Word Cloud of Roman Urdu Text

The second visualization presents a word cloud generated from the original text corpus.

The size of each word represents its relative frequency in the text. More frequently occurring words appear larger, providing a visual overview of prominent vocabulary within the corpus.

![Word Cloud of Roman Urdu Text](visualizations/wordcloud.png)

## Repository Structure

```text
Roman-Urdu-NLP-and-Word2Vec/
│
├── Roman_Urdu_NLP.ipynb
│
├── visualizations/
│   ├── wordcloud.png
│   └── word_embeddings_pca.png
│
├── README.md
│
└── requirements.txt
```

## Installation and Requirements

Install the required Python libraries using:

```bash
pip install numpy pandas matplotlib scikit-learn gensim nltk wordcloud
```


## Project Information

**Project Type:** Natural Language Processing Assignment

**Primary Focus:** Roman Urdu Text Processing and Word Embeddings

**Programming Language:** Python

**Environment:** Jupyter Notebook / Kaggle

---

*This repository documents the implementation and visualizations produced during the NLP assignment.*
