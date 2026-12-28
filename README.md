# 🍽️ Restaurant Ranking and Sentiment Analysis Using PySpark

An end-to-end Big Data Analytics project that processes restaurant data, analyzes customer reviews, performs sentiment classification, and helps users discover top restaurants in Bengaluru through an interactive web application.

---

## 📌 Project Overview

This project focuses on analyzing restaurant information and customer reviews using **Apache PySpark**. It combines Big Data processing, Natural Language Processing (NLP), and Machine Learning to generate meaningful insights about restaurants.

The system processes restaurant information, analyzes customer reviews, classifies sentiments into Positive, Neutral, and Negative categories, and provides an interactive restaurant discovery interface.

## 🖥️ Application Preview

The project includes an interactive restaurant discovery interface called **Best of Bengaluru – Restaurant Finder**.

![Best of Bengaluru - Restaurant Finder](screenshots/restaurant-finder.webp)

### Application Features

- Search restaurants based on food preferences.
- Explore popular food categories such as Biryani, Dosa, Pizza, Burger, Filter Coffee, and Momos.
- Filter restaurants by Bengaluru locations.
- Discover the Top 10 restaurants in one place.
- Interactive and user-friendly interface.

---

## 🎯 Project Objectives

- Analyze large-scale restaurant datasets using PySpark.
- Clean and preprocess restaurant information.
- Perform sentiment analysis on customer reviews.
- Classify reviews into Positive, Neutral, and Negative categories.
- Rank restaurants based on relevant criteria.
- Develop an interactive restaurant discovery website.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Big Data Processing | Apache PySpark |
| Machine Learning | PySpark MLlib |
| NLP | RegexTokenizer, StopWordsRemover, HashingTF, IDF |
| ML Algorithm | Logistic Regression |
| Frontend | HTML, CSS, JavaScript |
| Development Environment | Google Colab |
| Dataset | Zomato Bangalore Restaurants |

---

## 📂 Dataset

**Source:** Kaggle – Zomato Bangalore Restaurants

Dataset Link: https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants

The original dataset contains **51,717 restaurant records and 17 columns**.

Important attributes include:

- Restaurant Name
- Location
- Rating
- Votes
- Approximate Cost for Two
- Customer Reviews

---

## ⚙️ Project Workflow

### 1. Data Collection

Collected restaurant information and customer reviews from the Zomato Bangalore dataset.

### 2. Data Preprocessing

- Handled missing and invalid values.
- Cleaned restaurant names and locations.
- Processed restaurant ratings.
- Removed duplicate records.
- Filtered restaurants based on minimum vote requirements.

### 3. Sentiment Analysis

Customer reviews were classified into three sentiment categories:

| Rating | Sentiment |
|---|---|
| 4–5 | Positive |
| 3 | Neutral |
| 1–2 | Negative |

### 4. Feature Engineering

Applied NLP techniques using PySpark MLlib:

- **RegexTokenizer:** Tokenizes customer reviews into individual words.
- **StopWordsRemover:** Removes commonly occurring words.
- **HashingTF:** Converts text into numerical feature vectors.
- **IDF:** Assigns importance to words based on their frequency across documents.

### 5. Machine Learning Model

Implemented **Logistic Regression** using PySpark MLlib for sentiment classification.

### 6. Restaurant Ranking

Processed restaurant information to support restaurant ranking and discovery based on the project's ranking criteria.

### 7. Web Application Development

Developed an interactive restaurant finder using HTML, CSS, and JavaScript in a single-file implementation.

The interface allows users to search food preferences, select Bengaluru locations, and discover the top restaurants.

---

## 📊 Project Results

| Metric | Result |
|---|---:|
| Original Dataset Records | 51,717 |
| Restaurants After Cleaning | 4,872 |
| Reviews Processed | 1,317,699 |
| Balanced Sentiment Dataset | 30,350 |
| Training Samples | 24,308 |
| Testing Samples | 6,042 |
| Model Accuracy | 75.92% |

---

## 📁 Project Structure

```text
restaurant-ranking-sentiment-analysis-pyspark/
│
├── BDA_Final_Project.ipynb
│
├── restaurant_finder.html
│
├── screenshots/
│   └── restaurant-finder.webp
│
└── README.md
```

### File Description

- **BDA_Final_Project.ipynb:** Contains data preprocessing, PySpark operations, sentiment analysis, feature engineering, and machine learning implementation.
- **restaurant_finder.html:** Complete interactive website containing HTML, CSS, and JavaScript in a single file.
- **screenshots/:** Contains screenshots of the working application.
- **README.md:** Project documentation.

---

## 🚀 How to Run the Project

### Step 1: Run the PySpark Notebook

1. Open Google Colab.
2. Upload `BDA_Final_Project.ipynb`.
3. Install the required dependencies if prompted.
4. Execute the notebook cells to perform data processing and sentiment analysis.

### Step 2: Run the Website

1. Download `restaurant_finder.html`.
2. Open the file in a web browser.
3. Explore restaurant categories and location filters.
4. Search and discover restaurants through the interface.

---

## 🔮 Future Enhancements

- Improve sentiment classification accuracy.
- Experiment with advanced NLP models.
- Introduce personalized restaurant recommendations.
- Enhance restaurant ranking algorithms.
- Integrate real-time restaurant information.

---

## 👩‍💻 Team Members

1. **Harini Perumal**
2. **K. Geethika**

## 🎓 Project Information

**Project Title:** Restaurant Ranking and Sentiment Analysis Using PySpark

**Department:** Computer Science and Engineering

**Group:** CSE (Group-II)

---

