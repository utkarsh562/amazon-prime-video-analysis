<h1 align="center">Amazon Prime Video Catalogue Analysis</h1>

<p align="center">
  Exploratory data analysis of the US Prime Video catalogue to guide content investment, acquisition and engagement decisions.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.9%2B-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/Matplotlib-11557c" alt="Matplotlib">
  <img src="https://img.shields.io/badge/Seaborn-4c72b0" alt="Seaborn">
  <img src="https://img.shields.io/badge/Notebook-Jupyter-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
</p>

<p align="center">
  <a href="notebooks/Amazon_Prime_EDA.ipynb"><b>Notebook</b></a> ·
  <a href="reports/business_insights.md"><b>Business report</b></a> ·
  <a href="data/README.md"><b>Data guide</b></a>
</p>

---

## At a glance

| Titles analysed | Cast and crew credits | Charts | Content mix | Top producer |
|:---:|:---:|:---:|:---:|:---:|
| **9,868** | **124,179** | **15** | **86% movies / 14% shows** | **US (5,331 titles)** |

## Business problem

Prime Video keeps adding movies and shows, but it is unclear what the library is made of, how it has changed, and which titles audiences rate highest. This project answers four questions:

| Question | Focus |
|---|---|
| **Content diversity** | Which genres, content types and age certifications dominate? |
| **Regional supply** | Which production countries supply the catalogue? |
| **Trends** | How has the library grown, and how has the movie/show mix changed? |
| **Ratings** | Which genres and types score best, and does popularity reflect quality? |

## Key findings

| Area | Finding |
|---|---|
| **Content mix** | 86% movies and 14% shows; about 60% of titles were released in 2010 or later |
| **Quality by type** | Shows average IMDb 7.1 vs 5.8 for movies |
| **Quality by genre** | Documentary (about 7.0) rates highest; horror (about 4.8) lowest. Thriller is the third most common genre but rates only about 5.5 |
| **Sourcing** | US 5,331 titles, India 1,072, UK 928 |
| **Metadata gaps** | About 66% of titles have no age certification, which weakens parental controls and recommendations |
| **Popularity vs quality** | IMDb score has only a weak link to votes, popularity and runtime, so popularity is not a reliable signal of quality |
| **Hidden gems** | About 289 titles score 8 or higher but have fewer than 1,000 votes |

Full write-up: [reports/business_insights.md](reports/business_insights.md)

## What the notebook covers

Each chart in the notebook explains why it was chosen, what it shows, and what it means for the business.

| Type | Charts |
|---|---|
| **Univariate** | Movies vs shows · Titles by release year · Runtime distribution · IMDb score distribution · Top 10 genres · Titles by age certification · Top 10 production countries |
| **Bivariate** | IMDb score by content type · IMDb score by genre · Runtime by age certification · Movies vs shows released per year · Average IMDb score by decade · IMDb votes vs IMDb score |
| **Multivariate** | Correlation heatmap · Pair plot |

## Recommendations

1. **Add more well-rated shows, documentaries and history titles.** They are under-represented but best rated.
2. **Check quality before investing further in horror and thriller.**
3. **Broaden sourcing beyond US productions** (India, UK, Canada).
4. **Fix missing age-certification metadata.**
5. **Promote high-rated, low-vote hidden gems.**
6. **Prioritise quality over volume** in new releases.

## Approach

1. **Know your data:** shape, types, duplicates, missing values.
2. **Wrangling:** removed 3 duplicate titles and 56 duplicate credits; parsed list-like `genres` and `production_countries`; labelled missing certifications "Unrated"; flagged 275 runtime outliers with the IQR rule; log-transformed skewed votes and popularity; engineered `decade`, `is_recent`, `main_genre` and `main_country`.
3. **Visualization (UBM):** univariate, bivariate and multivariate analysis.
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
git clone https://github.com/utkarsh562/amazon-prime-video-analysis.git
cd amazon-prime-video-analysis
pip install -r requirements.txt
# put titles.csv and credits.csv in the data/ folder (see data/README.md)
jupyter notebook notebooks/Amazon_Prime_EDA.ipynb
```

The notebook also runs in Google Colab.

## Limitations

The dataset ends in 2022 (2022 is partial). Ratings are user-generated and missing for about 10% of titles, so findings describe the catalogue and audience ratings, not actual viewing behaviour.

## Future work

- Predict IMDb score from genre, runtime, certification and country.
- Text analysis of title descriptions.
- Interactive Power BI or Streamlit dashboard.

## Author

**Utkarsh Pathak** · Data Scientist
GitHub: [utkarsh562](https://github.com/utkarsh562)
