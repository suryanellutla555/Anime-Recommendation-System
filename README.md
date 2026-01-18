# 🎌 Anime Recommendation System

A **machine learning–based anime recommendation system** that suggests similar anime titles based on content similarity and user preferences.

This project focuses on **data preprocessing, feature engineering, and recommendation logic**, following real-world ML workflow practices.

---

## 📌 Project Overview

Recommendation systems are widely used in platforms like **Netflix, Amazon, and Spotify**.  
This project applies the same core principles to recommend anime using similarity-based filtering.

---

## 🧠 Problem Statement

With thousands of anime titles available, users often struggle to find content aligned with their interests.

**Goal:**  
Build a system that recommends anime titles similar to a selected anime based on features such as genre, rating, and popularity.

---

## ⚙️ Tech Stack

- **Language:** Python  
- **Libraries:** pandas, NumPy, scikit-learn  
- **Approach:** Content-Based Filtering  
- **Tools:** Jupyter Notebook  

---

## 📂 Dataset

- Dataset contains anime-related metadata such as:
  - Anime name
  - Genre
  - Rating
  - Number of episodes
  - Popularity metrics
  ## 🔢 Dataset Details

The dataset used in this project is **large and feature-rich**, closely resembling real-world production datasets.

- **Total Records:** 24,986 anime entries  
- **Total Columns:** 36+ metadata attributes per anime  

### Key Columns Included

- `anime_id`
- `title`, `title_english`, `title_japanese`, `title_synonyms`
- `type`, `status`, `source`
- `score`, `scored_by`, `members`, `favorites`
- `episodes`, `episode_duration`, `total_duration`
- `start_date`, `end_date`, `real_start_date`, `real_end_date`
- `start_year`, `start_season`
- `broadcast_day`, `broadcast_time`
- `rating`, `sfw`, `approved`
- `genres`, `themes`, `demographics`
- `studios`, `producers`, `licensors`
- `synopsis`, `background`
- `main_picture`, `trailer_url`, `url`
- `created_at`, `updated_at`

This diversity of attributes allowed for **meaningful feature engineering** and helped simulate the complexity typically seen in **industry-scale recommendation systems**.


