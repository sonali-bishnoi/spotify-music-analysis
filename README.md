# Spotify Music Analytics 🎵

## 📌 Project Overview

This project analyzes Spotify music data using Python to uncover insights into song characteristics, artist performance, genre patterns, popularity, and changes in music trends over time.

The analysis focuses on audio features such as danceability, energy, tempo, acousticness, loudness, valence, speechiness, instrumentalness, and liveness, along with song and artist popularity metrics.

The project uses Exploratory Data Analysis (EDA), statistical analysis, data visualization, feature engineering, and trend analysis to understand what characteristics are associated with popular music and how musical attributes vary across the dataset.

---

## 🎯 Project Objectives

The main objectives of this project are:

* Understand the characteristics of songs available in the Spotify dataset.
* Analyze the distribution of song popularity.
* Explore relationships between audio features and popularity.
* Compare artists based on catalog size and popularity.
* Analyze genre patterns.
* Identify changes in musical characteristics over time.
* Detect unusual values and outliers in audio features.
* Explore which audio characteristics may be useful for playlist creation.
* Generate actionable insights for music platforms, artists, marketers, and playlist curators.

---

## 📊 Dataset

The project uses two datasets:

### Tracks Dataset

The tracks dataset contains information about individual songs, including:
[[The complete dataset is not included in this repository due to its large file size. The analysis notebook contains the code required to load and process the dataset.]]

* Song name
* Song ID
* Artist information
* Popularity
* Release date
* Duration
* Danceability
* Energy
* Tempo
* Loudness
* Acousticness
* Valence
* Speechiness
* Instrumentalness
* Liveness
* Key
* Mode
* Time signature
* Explicit content

The dataset contains approximately **127,363 tracks and 20 original columns** before additional feature engineering.

### Artists Dataset

The artists dataset contains information about artists, including:

* Artist ID
* Artist name
* Followers
* Genres
* Artist popularity

The dataset contains approximately **434,790 artists**.

---

## 🛠️ Technologies Used

* **Python**
* **Pandas** – Data manipulation and analysis
* **NumPy** – Numerical computations
* **Matplotlib** – Data visualization
* **Seaborn** – Statistical visualization
* **SciPy** – Statistical analysis
* **Google Colab / Jupyter Notebook** – Development environment

---

## 🔄 Project Workflow

The analysis follows these major stages:

```text
Data Collection
      ↓
Data Understanding
      ↓
Missing Value Analysis
      ↓
Duplicate Analysis
      ↓
Data Cleaning
      ↓
Feature Engineering
      ↓
Track & Artist Integration
      ↓
Exploratory Data Analysis
      ↓
Statistical Analysis
      ↓
Data Visualization
      ↓
Trend Analysis
      ↓
Insights & Recommendations
```

---

## 🧹 Data Preparation

The datasets were first inspected to understand their structure, columns, data types, missing values, and statistical characteristics.

### Missing Value Analysis

Missing values were analyzed in both datasets. Only a very small number of missing values were identified compared with the overall dataset size.

The missing records were investigated rather than removing large portions of the data.

### Duplicate Analysis

Duplicate rows and duplicate IDs were checked for both tracks and artists.

The analysis confirmed that there were no duplicate track or artist IDs in the initial datasets.

### Data Cleaning

Several transformations were performed:

* Converted `release_date` into a proper datetime format.
* Created a `release_year` feature.
* Converted song duration from milliseconds into minutes.
* Created an `explicit_label` feature.
* Created popularity categories.
* Created danceability groups.
* Created energy groups.
* Processed artist genre information.
* Created a `primary_genre` feature.
* Extracted the primary artist ID from the artist ID list.
* Joined track-level information with artist-level information.

The final combined Spotify dataset contains **31 columns** after integrating track and artist information.

---

## 🧮 Feature Engineering

Several additional features were created to make the analysis easier and more meaningful.

### Popularity Groups

Songs were classified into four popularity categories:

| Popularity Score | Category  |
| ---------------- | --------- |
| 0–25             | Low       |
| 26–50            | Moderate  |
| 51–75            | High      |
| 76–100           | Very High |

### Audio Feature Groups

Danceability and energy were also divided into:

* Low
* Moderate
* High
* Very High

### Additional Features

Other derived variables include:

* `release_year`
* `duration_min`
* `explicit_label`
* `popularity_group`
* `danceability_group`
* `energy_group`
* `primary_genre`
* `primary_artist_id`
* `artist_name`
* `artist_popularity`

---

## 🔍 Exploratory Data Analysis

The project performs both univariate and bivariate analysis.

### Univariate Analysis

The distribution of important variables was examined, including:

* Popularity
* Danceability
* Energy
* Tempo
* Acousticness
* Loudness
* Valence
* Speechiness
* Instrumentalness
* Liveness
* Song duration

The average song popularity in the combined dataset was approximately **29.19**, while average danceability was approximately **0.54** and average energy was approximately **0.48**.

---

## 📈 Data Visualizations

The project uses Matplotlib and Seaborn to visualize important patterns in the Spotify dataset.

### Main Visualizations

#### 1. Song Popularity Distribution

A histogram is used to understand how popularity scores are distributed across songs.

![Popularity Distribution](visualizations/popularity_distribution.png)

#### 2. Audio Feature Boxplots

Boxplots are used to examine the spread and variability of important audio features and identify potential outliers.

![Feature Boxplots](visualizations/feature_boxplots.png)

#### 3. Popularity vs Danceability

A scatter plot explores whether danceability is associated with song popularity.

![Popularity vs Danceability](visualizations/popularity_vs_danceability.png)

#### 4. Popularity vs Energy

This visualization examines the relationship between energy and popularity.

![Popularity vs Energy](visualizations/popularity_vs_energy.png)

#### 5. Popularity vs Tempo

This analysis investigates whether tempo is related to song popularity.

![Popularity vs Tempo](visualizations/popularity_vs_tempo.png)

#### 6. Popularity vs Acousticness

This visualization examines the relationship between acousticness and song popularity.

![Popularity vs Acousticness](visualizations/popularity_vs_acousticness.png)

#### 7. Correlation Heatmap

A correlation heatmap is used to examine relationships among Spotify audio features.

![Correlation Heatmap](visualizations/correlation_heatmap.png)

#### 8. Top Artists

The analysis identifies artists with large numbers of tracks in the dataset.

![Top Artists](visualizations/top_artists.png)

#### 9. Top Artists by Popularity

Artists are also compared based on popularity rather than only catalog size.

![Top Artists by Popularity](visualizations/top_artists_popularity.png)

#### 10. Genre Analysis

Genre-level analysis is performed to understand differences and patterns across music categories.

![Genre Analysis](visualizations/genre_analysis.png)

#### 11. Popularity Over Time

A time-series analysis is used to study how song popularity changes across release years.

![Popularity Over Time](visualizations/popularity_over_time.png)

#### 12. Danceability Over Time

This analysis examines how danceability has changed over time.

![Danceability Over Time](visualizations/danceability_over_time.png)

---

## 📊 Correlation Analysis

Correlation analysis was performed across major Spotify audio features.

One of the strongest relationships identified was between **energy and loudness**, with a correlation of approximately **0.76**.

Energy and acousticness showed a strong negative relationship of approximately **-0.72**.

These relationships indicate that some audio characteristics tend to move together, while others show opposing patterns.

---

## 🎵 Key Findings

### 1. Popularity is highly uneven

Most songs in the dataset have relatively low popularity scores, while a much smaller group achieves very high popularity.

This suggests that extremely popular songs represent a relatively small portion of the overall catalog.

### 2. Popular songs tend to have higher danceability and energy

The popularity-group analysis indicates that songs in higher popularity categories generally show higher danceability and energy.

### 3. Acousticness shows an opposite pattern

Acousticness decreases substantially as songs move toward the highest popularity groups.

This suggests that the most popular songs in this dataset tend to be less acoustic compared with lower-popularity songs.

### 4. Energy and loudness are strongly related

Energy and loudness have a strong positive correlation of approximately **0.76**.

This indicates that higher-energy tracks tend to be louder.

### 5. Energy and acousticness have a strong negative relationship

Energy and acousticness have a correlation of approximately **-0.72**.

This suggests that tracks with stronger energetic characteristics tend to have lower acousticness.

### 6. Catalog size does not automatically mean popularity

Artists with the largest number of tracks are not necessarily the artists with the highest average popularity.

Therefore, artist performance should not be evaluated using catalog size alone.

---

## 💡 Business Insights

The analysis can provide useful insights for different stakeholders in the music industry.

### For Music Streaming Platforms

Recommendation systems should consider multiple audio features rather than relying on a single characteristic.

Popularity has relatively weak individual relationships with most audio features, so combining several features can provide a better basis for recommendation strategies.

### For Playlist Curators

Playlists can be segmented according to listening context and audio characteristics.

Examples include:

* High-energy workout playlists
* Highly danceable party playlists
* Acoustic playlists
* Low-energy relaxation playlists

### For Artists and Music Producers

Audio characteristics can be compared with popularity patterns to understand characteristics commonly found in more popular tracks.

However, popularity should not be attributed to one audio feature alone.

### For Artist Discovery

Artist discovery can consider multiple indicators such as:

* Average popularity
* Followers
* Number of tracks
* Genre
* Overall catalog performance

This provides a more balanced view of artist performance.

---

## 🎧 Playlist Recommendations

Based on the analysis, playlists can be designed around combinations of audio characteristics.

### Workout Playlist

Potential characteristics:

* Higher energy
* Higher danceability
* Moderate-to-high tempo

### Party Playlist

Potential characteristics:

* High danceability
* Higher energy
* Positive valence

### Acoustic / Relaxation Playlist

Potential characteristics:

* Higher acousticness
* Lower energy
* Moderate tempo

These recommendations are based on the patterns explored in the dataset and should be treated as starting points rather than strict rules.

---

## 📁 Project Structure

```text
spotify-data-analysis/
│
├── data/
│   ├── tracks.csv
│   └── artists.csv
│
├── notebooks/
│   └── spotify_data_analysis.ipynb
│
├── visualizations/
│   ├── popularity_distribution.png
│   ├── feature_boxplots.png
│   ├── popularity_vs_danceability.png
│   ├── popularity_vs_energy.png
│   ├── popularity_vs_tempo.png
│   ├── popularity_vs_acousticness.png
│   ├── correlation_heatmap.png
│   ├── top_artists.png
│   ├── top_artists_popularity.png
│   ├── genre_analysis.png
│   ├── popularity_over_time.png
│   └── danceability_over_time.png
│
├── README.md
└── .gitignore
```

---

## ▶️ How to Run the Project

### Option 1: Google Colab

1. Download or clone this repository.
2. Open `spotify_data_analysis.ipynb` in Google Colab.
3. Upload `tracks.csv` and `artists.csv`.
4. Run the notebook cells sequentially.

### Option 2: Jupyter Notebook

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scipy
```

Then open the notebook:

```bash
jupyter notebook
```

Run:

```text
notebooks/spotify_data_analysis.ipynb
```

Make sure the dataset paths are correctly configured before running the notebook.

---

## ⚠️ Notes

The analysis is based on the available Spotify dataset and its popularity/audio-feature values.

Correlation does not imply causation. Therefore, relationships between audio features and popularity should be interpreted as associations rather than proof that one feature directly causes a song to become popular.

---

## 🚀 Future Improvements

Possible extensions of this project include:

* Building an interactive Spotify analytics dashboard.
* Creating an interactive Plotly-based application.
* Developing a song recommendation system.
* Applying machine learning to predict song popularity.
* Performing clustering to identify different song profiles.
* Building genre-specific recommendation models.
* Adding more recent Spotify data.
* Comparing music trends across different time periods.

---

## 📝 Conclusion

This Spotify Music Analytics project demonstrates how Python can be used to transform a large music dataset into meaningful insights.

Through data cleaning, feature engineering, exploratory analysis, statistical analysis, visualization, and trend analysis, the project examines how song characteristics, artists, genres, and popularity are connected.

The analysis shows that popular music cannot be explained by a single audio feature. Instead, multiple characteristics such as danceability, energy, acousticness, loudness, and artist-level factors should be considered together.

These insights can support playlist curation, recommendation systems, artist discovery, and broader music-industry decision making.

---

## 👩‍💻 Author

**Sonali Bishnoi**

Data Analysis Project | Python | Pandas | NumPy | Matplotlib | Seaborn | SciPy

