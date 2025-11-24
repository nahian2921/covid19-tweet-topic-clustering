# COVID-19 Tweet Topic Clustering

This project analyzes ~500,000 COVID-19 tweets and identifies thematic patterns using 
NLP preprocessing, cosine similarity, and clustering methods. The goal is to quantify 
how strongly each U.S. state expresses four pandemic-related topics: 
**disinfectant, isolation, medicine, and vaccine.**

## Key Features

### 1. NLP Preprocessing Pipeline
- Deduplicates tweets  
- Removes emojis, links, hashtags, mentions  
- Tokenization & lemmatization  
- Stopword removal  
- Full text cleaning using NLTK  

### 2. Topic Similarity via Cosine Similarity
Tweets are compared to 4 custom COVID-19 topic dictionaries to produce:
- Disinfectant score  
- Isolation score  
- Medicine score  
- Vaccine score  

Scores are normalized to a **0–1 scale**.

---

## Clustering Analysis

### K-means Clustering
- Groups states based on their similarity scores  
- PCA visualization of clusters  

### Spectral Clustering
- Alternative approach for potentially non-linear patterns  
- PCA-based cluster visualization  

### Silhouette Score Comparison
Evaluates:
- K-means model quality  
- Spectral model quality  
- Helps determine which approach clusters states more meaningfully  
