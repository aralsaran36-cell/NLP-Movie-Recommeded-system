# 🎬 NLP Movie Recommendation System

A content-based **Movie Recommendation System** built using NLP techniques on the **TMDB 5000 Movies dataset**. Recommends similar movies based on plot, genre, cast, and crew using **cosine similarity**.

---

## 🎯 Problem Statement

With thousands of movies available, finding the right one is overwhelming. This project builds a content-based recommendation engine that suggests similar movies based on what you already like.

---

## 🧠 How It Works

```
TMDB 5000 Movies dataset
        ↓
Data Cleaning & Preprocessing
        ↓
Feature Extraction (plot, genre, cast, crew, keywords)
        ↓
Text Vectorization (Bag of Words / TF-IDF)
        ↓
Cosine Similarity Matrix
        ↓
Input: Movie name → Output: Top 5 similar movies
```

---

## ✨ Features

- 🎥 Content-based filtering using movie metadata
- 📝 NLP text processing on plot & genre
- 🔢 Cosine similarity for finding similar movies
- 📊 Built on TMDB 5000 real-world dataset
- ⚡ Fast recommendations

---

## 🛠️ Tech Stack

| Component | Technology |
|---|---|
| Language | Python |
| NLP | Bag of Words, Text Vectorization, Stemming |
| Similarity | Cosine Similarity |
| Libraries | Scikit-learn, Pandas, NumPy, NLTK |
| Dataset | TMDB 5000 Movies (tmdb_5000_movies.csv) |
| Environment | Jupyter Notebook |

---

## 📦 Installation

```bash
# 1. Clone the repo
git clone https://github.com/aralsaran36-cell/NLP-Movie-Recommeded-system.git
cd NLP-Movie-Recommeded-system

# 2. Install dependencies
pip install pandas numpy scikit-learn nltk

# 3. Open notebook
jupyter notebook Movie_Recommendation_System_NLP.ipynb
```

---

## 📁 Project Structure

```
NLP-Movie-Recommeded-system/
│
├── Movie_Recommendation_System_NLP.ipynb   # Main notebook
├── tmdb_5000_movies.csv                     # TMDB dataset
└── README.md
```

---

## 💡 Key Learnings

- Content-based filtering vs collaborative filtering
- NLP feature extraction from movie metadata
- Cosine similarity for recommendation engines
- Real-world dataset preprocessing (TMDB)

---

## 👨‍💻 Author

**Saravanan S** — Aspiring AI Engineer
- 📧 aralsaran36@gmail.com
- 💼 [LinkedIn](https://www.linkedin.com/feed/)
- 🐙 [GitHub](https://github.com/aralsaran36-cell)
