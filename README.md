# Project 4: Recommender Systems
## NYT Articles & Comments Dataset
### Algorithms for Massive Datasets — University of Milan (2025/26)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_GITHUB_USERNAME/nyt-recommender-system/blob/main/recommender_system.ipynb)


## Overview
This project implements a recommender system from scratch in Python using the 
New York Times Articles & Comments (2020) dataset from Kaggle.

Three algorithms are implemented:
- Content-Based Filtering (TF-IDF + cosine similarity)
- User-User Collaborative Filtering (normalized cosine, k-NN)
- UV-Decomposition (incremental gradient descent with regularization)

## How to Run

### Setup
1. Open the notebook in Google Colab using the badge above
2. Click the Secrets icon in the left sidebar
3. Add two secrets:
   - `KAGGLE_USERNAME` -> your Kaggle username
   - `KAGGLE_KEY` -> your Kaggle API key
4. Click **Runtime -> Run All**

## Repository Structure
- `recommender_system.ipynb` main notebook
- `report.pdf` project report

## Dataset
New York Times Articles & Comments (2020)  
https://www.kaggle.com/datasets/aashita/nyt-comments