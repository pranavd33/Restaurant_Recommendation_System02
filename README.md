# 🍽 Restaurant Recommendation System

A full-stack AI-powered restaurant recommendation system using **Content-Based Filtering** 
with TF-IDF Vectorization and Cosine Similarity. Built with Flask, scikit-learn, and the 
Zomato Bangalore Restaurants dataset.

---

## 📁 Project Structure

```
restaurant_recommendation/
├── Dataset/
│   └── zomato.csv                          # Zomato Bangalore dataset (download from Kaggle)
├── Flask/
│   ├── app1.py                             # Main Flask application
│   ├── train_model.py                      # Model training script
│   ├── restaurant.pkl                      # Trained model (generated)
│   ├── restaurant1.csv                     # Processed data (generated)
│   ├── templates/
│   │   ├── index.html                      # Home page
│   │   ├── web.html                        # Recommendation input page
│   │   └── result.html                     # Results page
│   └── static/
│       ├── css/
│       │   └── main.css                    # All styles
│       ├── js/
│       │   └── main.js                     # Frontend JS
│       └── images/                         # Static images
├── Model/
│   └── Restaurant_Recommendation_System.ipynb   # Jupyter notebook with full analysis
├── requirements.txt
└── README.md
```

Dataset link (Zomato.csv) = https://drive.google.com/file/d/1u_-T5js23xd_8Rf7VmraHlY5WUCZp_1h/view?usp=sharing

restaurant1.csv= https://drive.google.com/file/d/1j-igdKvpK0NiupV2DDw_3g-eTkpq8OvO/view?usp=sharing

Demo Video =https://drive.google.com/file/d/1Au-z2ex8XoU0H0qLKnivGndA8R9b_lpk/view?usp=sharing

---

## 🚀 Setup & Installation

### Step 1: Install Dependencies
```bash
pip install -r requirements.txt
```
Or install individually:
```bash
pip install pandas matplotlib seaborn plotly numpy scikit-learn Flask nltk
```

### Step 2: Train the Model
```bash
cd Flask
python train_model.py
```


### Step 3: Run the Flask App
```bash
cd Flask
python app1.py
```
Open your browser at: **http://127.0.0.1:5000**

---
