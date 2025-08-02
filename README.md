# 🎬 IMDb Genre Predictor

This project predicts the **genre of a movie** using IMDb metadata such as rating, votes, runtime, revenue, and metascore. A Random Forest Classifier is trained on a cleaned dataset of top-rated movies to classify genres like Action, Drama, Comedy, etc.

---

## 📁 Project Structure

```plaintext
imdb-genre-predictor/
├── data/
│   └── imdb_data.csv
├── notebooks/
│   └── genre_predictor.ipynb
├── README.md
├── requirements.txt

🚀 How to Run

Clone the repository:
git clone https://github.com/afudemir/imdb-genre-predictor.git
cd imdb-genre-predictor

Install dependencies:
pip install -r requirements.txt

Open the notebook:
jupyter notebook notebooks/genre_predictor.ipynb

🧠 Features

📊 Data Cleaning & Visualization (Top Genres, Ratings)
🧠 Genre classification using RandomForestClassifier
🎯 User input system to predict genre based on film attributes
✅ Accuracy & classification report displayed for evaluation

🧪 Example Prediction

IMDb puanı: 8.1
Oy sayısı: 700000
Süre: 120
Hasılat: 300
Metascore: 75

📌 Predicted genre: Action

📌 Dataset
This project uses a publicly available dataset from Kaggle - IMDb Top 1000 Movies

🔧 Possible Improvements
Try different models (XGBoost, Logistic Regression)

Tune hyperparameters for better accuracy

Add more features (director, actor, description via NLP)

Build a Streamlit or Tkinter GUI interface

👤 Author
Developed by Ahmet Furkan Demir








