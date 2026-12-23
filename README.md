# Netflix Content Strategy & Catalog Overview

An interactive Power BI dashboard analyzing Netflix's global content catalog—covering production footprint, audience rating distribution, format shifts over time, and catalog freshness.

<img width="1197" height="671" alt="image" src="https://github.com/user-attachments/assets/52eeae80-da40-4925-bf6e-2d52244dcb52" />


## Key Metrics
* **Total Titles:** 7.975K distinct titles
* **Average Catalog Lag:** 4.91 years (time between original release year and addition to Netflix)
* **Format Split:** 71.35% Movies (5.69K) | 28.65% TV Shows (2.29K)

## Visual Breakdown
* **Top 10 Producing Countries:** Horizontal bar chart highlighting Netflix's primary production hubs (led by the United States, India, and the United Kingdom).
* **Content Distribution by Audience Rating:** Treemap showing target demographics, dominated by mature and teen-oriented ratings (`TV-MA`, `TV-14`, `R`, `TV-PG`).
* **Catalog Growth Over Time:** Stacked column chart tracking Movies vs. TV Shows by release year.
* **Catalog Split by Format:** Donut chart comparing the share of Movies and TV Shows across the catalog.
* **Interactive Slicers:** Filter the entire report dynamically by **Ratings** and **Category** (Movie / TV Show).

## Data Cleaning & Modeling
* **Source:** Netflix Titles dataset (Kaggle)
* **Co-Production Handling:** Multi-country entries were split into individual rows to accurately reflect global production counts per country.
* **Null/Blank Removal:** Excluded `Unknown` and `(blank)` values from country production totals.
* **Distinct Counting:** Applied `Count (Distinct)` on `show_id` across all title-based KPIs and visuals to prevent double-counting after splitting rows.
* **DAX Calculated Column (`Catalog_Lag_Years`):** Measures how many years after release a title was added to the platform, excluding blanks and invalid negative lag values.

```dax
Catalog_Lag_Years =
IF (
    ISBLANK ( 'netflix_titles'[date_added] )
        || ISBLANK ( 'netflix_titles'[release_year] )
        || ( YEAR ( 'netflix_titles'[date_added] ) - 'netflix_titles'[release_year] ) < 0,
    BLANK (),
    YEAR ( 'netflix_titles'[date_added] ) - 'netflix_titles'[release_year]
)
```


## Design & Theme
Styled with a custom Netflix-inspired Power BI theme (`#E50914` Red, `#221F1F` Charcoal, and muted gray tones) on a light canvas for clarity and readability.

## Tools Used
* **Power BI Desktop** (Data Modeling, Power Query, DAX, Custom JSON/Theme Styling)
* **Kaggle** (Netflix Movies and TV Shows Dataset)

