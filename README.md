# Netflix Shows Analysis

Exploratory Data Analysis (EDA) of Netflix's content catalog using Python, uncovering trends in content types, genres, production countries, release patterns, and audience ratings.

---

## Dataset

- **Source:** `netflix_titles.csv`
- **Size:** 8,807 titles × 12 columns
- **Columns:** `show_id`, `type`, `title`, `director`, `cast`, `country`, `date_added`, `release_year`, `rating`, `duration`, `listed_in`, `description`

---

## Tools & Libraries

- `pandas` : Data loading, cleaning, and manipulation
- `matplotlib` : Custom charts and visualizations
- `seaborn` : Statistical plots and grouped charts
- `numpy` : Numerical operations and data fixes

---

## Data Cleaning

Before analysis, the dataset was inspected and cleaned:

- **No duplicate rows** were found
- **Missing values** were handled per column:
  - `director` (30% missing) → filled with `"Unknown"`
  - `cast` (9% missing) → filled with `"No cast"`
  - `country` (9% missing) → filled with `"Unknown"`
  - `rating` / `date_added` (< 1%) → rows dropped
- **Data error fix:** 3 rows had `duration` stored in the `rating` column by mistake — values were swapped back to the correct columns

---

## Analysis Questions & Key Findings

### Q1 — Movies vs. TV Shows proportion

> Movies dominate the catalog at **~69%**, while TV Shows account for **~31%**. This reflects Netflix's strategy of building a large film library alongside a growing original series slate.

### Q2 — Top 10 content-producing countries

> The **United States** leads by a wide margin, followed by **India** and the **United Kingdom**. The presence of **South Korea**, **Japan**, and **Spain** highlights Netflix's investment in non-English originals.

### Q3 — Most frequent genres

> **International Movies** is the most tagged genre, reflecting Netflix's global reach. **Dramas** and **Comedies** rank 2nd and 3rd. The rise of **International TV Shows** and **TV Dramas** signals strong growth in serialized content.

### Q4 — Evolution of titles added per year

> Content additions grew steadily until **2015**, then surged sharply, peaking in **2019**. The dip in **2020** is attributed to production delays caused by the **COVID-19 pandemic**.

### Q5 — Movies vs. TV Shows added over the years

> **Movies** were added earlier and in greater numbers throughout all years. **TV Shows** started gaining traction around **2016–2017**, coinciding with Netflix's push into original series.

### Q6 — Dominant content ratings

> **TV-MA** (Mature Audiences) is the top rating for both types, indicating Netflix's catalog skews toward adult content. **R-rated** movies are also frequent, with **TV-PG** and **TV-14** forming a secondary family-friendly tier.

### Q7 — Most prolific directors

> **Rajiv Chilaka** leads with 19 titles (known for the animated series _Chhota Bheem_), followed by other Indian directors. The list also includes acclaimed names like **Martin Scorsese** and **Steven Spielberg**, reflecting Netflix's mix of originals and licensed classics.

---

## Visualizations Produced

- Pie chart — Movies vs. TV Shows proportion
- Bar chart — Top 10 countries by content volume
- Horizontal bar chart — Top 10 most frequent genres
- Area line chart — Titles added to Netflix per year
- Grouped bar chart — Movies vs. TV Shows added per year
- Grouped bar chart — Content rating distribution by type
- Horizontal bar chart — Top 10 most prolific directors

---

## How to Run

1. Clone the repository
2. Install dependencies:
   ```bash
   pip install pandas matplotlib seaborn numpy
   ```
3. Open and run the notebook:
   ```bash
   jupyter notebook netflixshowsAnalysis.ipynb
   ```
