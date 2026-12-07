<h1 align="center">Amazon Prime Video Catalogue Analysis</h1>

<p align="center">
  Exploratory data analysis of 9,868 titles and 124,179 cast and crew credits to guide content investment, acquisition and engagement decisions.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Matplotlib-11557c" alt="Matplotlib">
  <img src="https://img.shields.io/badge/Seaborn-4c72b0" alt="Seaborn">
  <img src="https://img.shields.io/badge/Notebook-Jupyter-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
</p>

## Business problem

Prime Video keeps adding movies and shows, but it is unclear what the library is made of, how it has changed, and which titles audiences rate highest. This project answers four questions:

- **Content diversity:** which genres, content types and age certifications dominate?
- **Regional supply:** which production countries supply the catalogue?
- **Trends:** how has the library grown, and how has the movie/show mix changed?
- **Ratings:** which genres and types score best, and does popularity reflect quality?

## Key findings

- The library is **86% movies and 14% shows**, and about **60%** of titles were released in 2010 or later.
- **Shows are rated much higher** than movies (average IMDb 7.1 vs 5.8).
- **Documentary** (about 7.0) is the best-rated large genre; **horror** (about 4.8) is the lowest. Thriller is the third most common genre but rates only about 5.5.
- The **US supplies 5,331 titles**, followed by India (1,072) and the UK (928).
- About **66% of titles have no age certification**, which weakens parental controls and recommendations.
- IMDb score has only a weak link to votes, popularity and runtime, so **popularity is not a reliable signal of quality**.
- About **289 "hidden gems"** score 8 or higher but have fewer than 1,000 votes.

Full write-up: [reports/business_insights.md](reports/business_insights.md)

## Visual highlights

| | |
|---|---|
| ![Movies vs shows](images/visualizations/01_type_share.png) | ![Titles per year](images/visualizations/11_titles_per_year.png) |
| ![IMDb by type](images/visualizations/08_imdb_by_type.png) | ![IMDb by genre](images/visualizations/09_imdb_by_genre.png) |
| ![Top genres](images/visualizations/05_top_genres.png) | ![Correlation heatmap](images/visualizations/14_correlation_heatmap.png) |

All 15 charts are in [`images/visualizations/`](images/visualizations/).

## Recommendations

1. Add more well-rated shows, documentaries and history titles.
2. Check quality before investing further in horror and thriller.
3. Broaden sourcing beyond US productions (India, UK, Canada).
4. Fix missing age-certification metadata.
5. Promote high-rated, low-vote hidden gems.
6. Prioritise quality over volume in new releases.

## Approach

1. **Know your data:** shape, types, duplicates, missing values.
2. **Wrangling:** removed 3 duplicate titles and 56 duplicate credits; parsed list-like `genres` and `production_countries`; labelled missing certifications "Unrated"; flagged 275 runtime outliers with the IQR rule; log-transformed skewed votes and popularity; engineered `decade`, `is_recent`, `main_genre` and `main_country`.
3. **Visualization (UBM):** 15 charts across univariate, bivariate and multivariate analysis, each with the reasoning, insight and business impact.
4. **Recommendations** tied back to the business objective.

## Repository structure

```
amazon-prime-video-analysis/
├── notebooks/
│   └── Amazon_Prime_EDA.ipynb
├── data/
│   └── README.md          # how to get and place the CSV files
├── images/
│   └── visualizations/    # charts saved by the notebook
├── reports/
│   └── business_insights.md
├── requirements.txt
└── README.md
```

## How to run

```bash
git clone https://github.com/<your-username>/amazon-prime-video-analysis.git
cd amazon-prime-video-analysis
pip install -r requirements.txt
# put titles.csv and credits.csv in the data/ folder (see data/README.md)
jupyter notebook notebooks/Amazon_Prime_EDA.ipynb
```

The notebook also runs in Google Colab and saves each chart into `images/visualizations/`.

## Limitations

The dataset ends in 2022 (2022 is partial). Ratings are user-generated and missing for about 10% of titles, so findings describe the catalogue and audience ratings, not actual viewing behaviour.

## Future work

- Predict IMDb score from genre, runtime, certification and country.
- Text analysis of title descriptions.
- Interactive Power BI or Streamlit dashboard.

## Author

**Utkarsh Pathak** · Computer Science (AIML), Chandigarh University  
LinkedIn: <add your link> · GitHub: <add your link>
