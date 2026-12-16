# Netflix Movies and TV Shows — Exploratory Data Analysis

## Project Overview

This project explores Netflix movies and TV shows using Python and data analysis libraries. The objective is to uncover patterns and insights related to content distribution, release trends, genres, production countries, ratings, and audience preferences.

The analysis is performed using Pandas, NumPy, Matplotlib, and Seaborn in Jupyter Notebook.

## Dataset

**Dataset:** [Netflix TV Shows and Movies](https://www.kaggle.com/datasets/victorsoeiro/netflix-tv-shows-and-movies)  
**Creator:** Victor Soeiro  
**Source:** Kaggle

The dataset contains two files:

- `titles.csv` — Information about Netflix movies and TV shows.
- `credits.csv` — Cast and crew information.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Structure

```text
Netflix-Data-Analysis/
│
├── data/
│   ├── titles.csv
│   └── credits.csv
│
├── notebooks/
│   └── netflix_analysis.ipynb
│
├── README.md
└── .gitignore
```

## Analysis Performed

The project covers the following areas:

1. Data loading, inspection, and cleaning.
2. Missing value analysis.
3. Movie vs. TV show distribution.
4. Content release trends over the years.
5. Age certification analysis.
6. Top-rated movies and TV shows.
7. Genre distribution.
8. Production country analysis.
9. Movie runtime and TV show season analysis.
10. IMDb and TMDB rating analysis.
11. Correlation between ratings, votes, and popularity.
12. Average IMDb ratings across release years.

## Key Findings

- **Content distribution:** The cleaned dataset contains 5,849 titles, including 3,743 movies and 2,106 TV shows.
- **Content type:** Movies account for approximately 64% of the dataset, while TV shows account for approximately 36%.
- **Average IMDb ratings:** TV shows have a higher average IMDb rating (approximately 6.98) than movies (approximately 6.25).
- **Genres:** Drama is among the most frequently occurring genres, followed by Comedy and Thriller.
- **Production countries:** The United States contributes the largest number of titles, followed by India and the United Kingdom.
- **Movie duration:** The average movie runtime is approximately 98 minutes.
- **TV show seasons:** Most TV shows have one season.
- **IMDb and TMDB ratings:** The two rating systems show a moderate positive correlation of approximately 0.57.
- **Popularity and ratings:** TMDB popularity and TMDB ratings show a very weak positive correlation of approximately 0.07.

## Visualizations

The notebook includes visualizations such as:

- Movie and TV show distribution charts.
- Release year trends.
- Genre and country distribution charts.
- Rating comparisons.
- Runtime and season distributions.
- Correlation scatterplots.

## How to Run This Project

1. Clone this repository:

   ```bash
   git clone https://github.com/Mandavi185/Netflix-Data-Analysis.git
   ```

2. Navigate to the project directory:

   ```bash
   cd Netflix-Data-Analysis
   ```

3. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

4. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open `notebooks/netflix_analysis.ipynb` and run the cells.

## What I Learned

Through this project, I gained practical experience in:

- Data cleaning and preprocessing.
- Handling missing values.
- Exploratory Data Analysis (EDA).
- Data visualization.
- Working with real-world datasets.
- Extracting meaningful insights from data.

## Author

**Mandavi Singh**

[GitHub Profile](https://github.com/Mandavi185)

---

*This project was created for learning and educational purposes. Dataset attribution and licensing information are available on the original Kaggle dataset page.*