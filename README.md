# Movie-Recommendation-System

A movie recommendation system that suggests movies based on features like genres, overview, keywords, cast, and crew. These features are combined into a single **`tags`** column, which is then converted into numerical vectors using **CountVectorizer**. The system recommends movies based on **cosine similarity** of these vectors.

## How It Works

- Combines movie features (`overview`, `genres`, `keywords`, `cast`, `crew`) into one `tags` column.
- Uses `CountVectorizer` to convert the `tags` text into vectors.
- Calculates cosine similarity between movie vectors to find and recommend similar movies.

## How to run the application in your system
1. Clone the repository:
```
git clone https://github.com/Diveshjain005/Movie-Recommendation-System.git

cd Movie-Recommendation-System
```
2. Install dependencies:
```
pip install -r requirements.txt
```
3. Run the app:
```
streamlit run app.py
```
## Dataset Features

### tmdb_5000_movies.csv - 
- budget  
- genres  
- homepage  
- id  
- keywords  
- original_language  
- original_title  
- overview  
- popularity  
- production_companies  
- production_countries  
- release_date  
- revenue  
- runtime  
- spoken_languages  
- status  
- tagline  
- title  
- vote_average  
- vote_count  

### tmdb_5000_credits.csv - 
- movie_id  
- title  
- cast  
- crew  

