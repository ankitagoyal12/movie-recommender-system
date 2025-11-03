
🎬 MOVIE RECOMMENDER SYSTEM

📌 PROJECT OVERVIEW:
This project recommends movies similar to the one entered by the user.
It uses TMDB (The Movie Database) data and a content-based recommendation model
built using TF-IDF and cosine similarity.

📂 FILES INCLUDED:
- app.py → Streamlit app file (run this to launch the app)
- tmdb_5000_movies.csv → Movie dataset
- tmdb_5000_credits.csv → Credits dataset
- movies.pkl → Preprocessed movie data
- similarity.pkl → Similarity matrix for recommendations

🚀 HOW TO RUN LOCALLY:
1️⃣ Install required libraries:
    pip install streamlit pandas numpy scikit-learn

2️⃣ Run the app:
    streamlit run app.py

3️⃣ Enter a movie name in the text box, and you'll get top 5 similar movies!

🧠 MODEL DETAILS:
The model uses textual similarity between movie metadata such as:
genres, keywords, overview, and cast to find the most similar movies.

Developed in Google Colab ✨
