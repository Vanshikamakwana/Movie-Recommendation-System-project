# Movie-Recommendation-System-project
# 🎬 Movie Recommendation System (Content-Based Filtering)

## 📌 Project Overview

This project is a machine learning based movie recommendation system that suggests similar movies to the user.
The system recommends movies based on movie content such as overview, genres, keywords, cast, and crew information instead of user ratings.

It uses Natural Language Processing (NLP) and cosine similarity to find movies that are most similar to the selected movie.

---

## 🎯 Problem Statement

With thousands of movies available online, users often struggle to decide what to watch.
The goal of this project is to build a recommendation engine that automatically suggests similar movies based on the content of a movie selected by the user.

---

## 📂 Dataset

Dataset used: **TMDB 5000 Movie Dataset**

Files:

* `tmdb_5000_movies.csv`
* `tmdb_5000_credits.csv`

The datasets were merged using the movie title to combine movie details and cast/crew information.

---

## 🧠 Approach

### 1. Data Preprocessing

* Selected important columns (movie_id, title, overview, genres, keywords, cast, crew)
* Removed missing values
* Converted JSON-like strings into lists using `ast.literal_eval`
* Extracted top cast members and director
* Cleaned text data

### 2. Feature Engineering

All textual information was combined into a single **tags** column:

* overview
* genres
* keywords
* cast
* crew

Text was converted to lowercase and processed using stemming (Porter Stemmer).

### 3. Text Vectorization

Used:
`CountVectorizer(max_features=5000, stop_words='english')`

This converts movie text data into numerical vectors so that the machine learning algorithm can understand it.

### 4. Similarity Calculation

Used **Cosine Similarity** to measure similarity between movies.

The system compares a selected movie with all other movies and finds the closest matches.

### 5. Recommendation

A function `recommend(movie_name)` returns the **top 5 most similar movies**.

Example:
recommend("Avatar")

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* NLTK
* Jupyter Notebook

## 📊 Model Output

The system successfully recommends similar movies based on content similarity rather than popularity or ratings.

## ▶️ How to Run the Project

1. Clone the repository
2. Install dependencies:
   pip install -r requirements.txt
3. Open Jupyter Notebook
4. Run all cells
5. Call the function:
   recommend("Movie Name")
