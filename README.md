## Movie Recommendation System

A content-based movie recommendation system built with Python and scikit-learn, using the **TMDB 5000 Movie Dataset** from Kaggle. Given a movie title, it returns the top 5 most similar movies based on metadata like genres, keywords, cast, crew, and plot overview.
"https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata"
---

## Overview

This project implements a **content-based filtering** approach to movie recommendations. It processes and combines multiple movie attributes into a unified "tags" representation, then uses **cosine similarity** on **Bag-of-Words vectors** to find the closest matches.

---

##  Dataset

The project uses the [TMDB 5000 Movie Dataset](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata) from Kaggle, which consists of two CSV files:

| File | Description |
|------|-------------|
| `tmdb_5000_movies.csv` | Movie metadata (genres, keywords, overview, etc.) |
| `tmdb_5000_credits.csv` | Cast and crew information |

---

##  How It Works

1. **Data Loading & Merging** — Both CSVs are loaded and merged on the `title` column.
2. **Feature Selection** — Relevant columns are kept: `movie_id`, `title`, `overview`, `genres`, `keywords`, `cast`, `crew`.
3. **Data Preprocessing**:
   - JSON-like string columns (`genres`, `keywords`, `cast`, `crew`) are parsed using `ast.literal_eval`.
   - Only the **top 3 cast members** are retained.
   - The **director** is extracted from the crew.
   - Spaces are removed from multi-word names (e.g., `Sam Mendes` → `SamMendes`) to prevent false matches.
4. **Tag Construction** — All features are concatenated into a single `tags` column per movie.
5. **Vectorization** — Tags are vectorized using `CountVectorizer` (top 5000 features, English stop words removed).
6. **Similarity Computation** — **Cosine similarity** is computed across all movie vectors.
7. **Recommendation** — Given a movie title, the top 5 most similar movies (by cosine score) are returned.
8. **Model Export** — The processed dataframe and similarity matrix are serialized with `pickle` for reuse.

---

##  Usage

```python
# Recommend movies similar to a given title
recommend('Gandhi')
```

**Example output:**
```
The Man Who Knew Infinity
Lagaan
Water
Fire
Earth
```

---

##  Tech Stack

- **Python 3**
- **Pandas** — data loading and manipulation
- **NumPy** — numerical operations
- **scikit-learn** — `CountVectorizer`, `cosine_similarity`
- **ast** — parsing stringified JSON fields
- **pickle** — model serialization

---

##  Project Structure

```
├── notebook.ipynb          # Main Jupyter notebook
├── movie_list.pkl          # Serialized movie DataFrame
├── similarity.pkl          # Serialized cosine similarity matrix
└── README.md
```

---

##  Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/movie-recommendation-system.git
   cd movie-recommendation-system
   ```

2. **Install dependencies**
   ```bash
   pip install numpy pandas scikit-learn
   ```

3. **Download the dataset** from [Kaggle](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata) and place both CSVs in the `../input/tmdb-movie-metadata/` directory (or update the paths in the notebook).

4. **Run the notebook** in Jupyter or on Kaggle.

---

##  Output Files

| File | Description |
|------|-------------|
| `movie_list.pkl` | Processed movie data with tags |
| `similarity.pkl` | Precomputed cosine similarity matrix |

These `.pkl` files can be loaded into a front-end app (e.g., Streamlit) for deployment.

---

##  Future Improvements

- Add **TF-IDF vectorization** for better term weighting
- Include **collaborative filtering** for hybrid recommendations
- Deploy as a **Streamlit web app**
- Add **poster images** via the TMDB API

---

##  License

This project is open-source and available under the [MIT License](LICENSE).
