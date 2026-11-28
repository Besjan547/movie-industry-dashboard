# Movie industry dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811)
![Power Query](https://img.shields.io/badge/Power%20Query-M-F2C811)
![DAX](https://img.shields.io/badge/DAX-measures-F2C811)
![License](https://img.shields.io/badge/license-MIT-blue)

A two-page Power BI report on 7,668 movies released from 1980 to 2020, built on the [Movie Industry](https://www.kaggle.com/datasets/danielgrijalvas/movies) dataset from Kaggle. The first page shows how many movies came out each year and how they split across genres, age ratings and countries, and the second looks at budgets, box office gross, profit and return on investment. I built it with Power Query, DAX and Power BI Desktop.

![Summary page with six cards on top, a genre filter and five charts: movies and comedies per year, highest gross per genre, top five countries, movies per genre and movies per rating](docs/screenshots/summary-page.png)

## Contents

- [Features](#features)
- [Screenshots](#screenshots)
- [Tech stack](#tech-stack)
- [How it works](#how-it-works)
- [Getting started](#getting-started)
- [License](#license)

## Features

On the Summary page, you can:

- see six summary cards: total movies, total ratings, number of genres, number of companies, and the first and last year in the data
- compare how many movies came out each year with how many of them were comedies
- compare the highest box office gross in each genre
- see the five countries that produced the most movies
- see how the movies split across genres and age ratings
- filter the page by genre from the dropdown, or the whole report from the filters pane

On the Details page, you can:

- plot each movie's budget against its box office gross
- see how profit relates to the number of IMDb votes, with bubbles sized by budget
- compare the average return on investment of adventure, biography, comedy and thriller movies
- read the average budget, gross, IMDb score and runtime for each year in a matrix
- check how well a straight-line estimate of profit from votes fits the data, shown as R² on a gauge

On both pages, you can click a bar, slice or point in any chart to filter or highlight the rest of the page.

Behind the report, Power Query loads `movies.csv` and sets a data type on each of its 15 columns. The model is a single `movies` table with four calculated columns (profit, return on investment, a movie ID and a predicted profit) and nine DAX measures. The country chart uses a Top N filter that keeps the five countries with the most movies.

## Screenshots

The Details page:

<p align="center">
  <img src="docs/screenshots/details-page.png" alt="Details page with a profit against votes bubble chart, average ROI for four genres, a budget against gross scatter chart, an R² gauge at 20.61% and a matrix of yearly averages" title="Details" width="100%">
</p>

## Tech stack

| Layer | Technologies |
| --- | --- |
| Data source | [Movie Industry](https://www.kaggle.com/datasets/danielgrijalvas/movies) dataset on Kaggle, scraped from IMDb (CSV) |
| Data preparation | Power Query (M) |
| Data model | Power BI semantic model, DAX calculated columns and measures |
| Report | Power BI Desktop and the Power BI service |

## How it works

Power Query reads `movies.csv`, promotes the first row to headers and sets the column types. Power BI imports the result into the file, so `movie-industry-dashboard.pbix` holds a full copy of the data and opens without the CSV. The CSV is only needed to refresh the data. DAX then adds four calculated columns to the `movies` table, and both report pages read the table through nine measures and the built-in aggregations (count, distinct count, sum, average, minimum and maximum).

```mermaid
flowchart TB
    csv["movies.csv<br/>(Kaggle)"] -->|"loads and<br/>types columns"| pq["Power Query"]
    pq -->|imports| model["movies table<br/>+ DAX columns and measures"]
    model -->|feeds| report["Summary and<br/>Details pages"]
```

### Data model

The model has one table and no relationships. One row is one movie. Titles aren't unique (157 rows share a title with another movie, such as remakes), so `MovieID` joins the title and the year, which is unique for all 7,668 movies. `MovieID` and the last three columns are calculated in DAX.

```mermaid
erDiagram
    movies {
        string MovieID PK "title and year"
        string name "title"
        string rating "age rating, such as R or PG-13"
        string genre "main genre"
        int year "release year, 1980 to 2020"
        string released "release date and country, as text"
        float score "IMDb user score, 1.9 to 9.3"
        int votes "IMDb user votes"
        string director
        string writer
        string star "lead actor"
        string country
        int budget "empty for 2,171 movies"
        int gross "box office gross, empty for 189 movies"
        string company "production company"
        int runtime "minutes"
        int Profit "gross minus budget"
        float ROI_pct "ROI %: profit as a share of budget"
        float Predicted_Profit "Predicted Profit: estimate from votes"
    }
```

### Calculated columns and measures

The calculated columns:

```dax
Profit = Movies[Gross] - Movies[Budget]

ROI % = DIVIDE(Movies[Profit], Movies[Budget]) * 100

MovieID = Movies[name] & "-" & Movies[year]

Predicted Profit = 363.91 * Movies[Votes] - 32770969.60
```

The measures `Movie Count` and `Count by Genre` count rows, `Comedy Movie Count` counts the rows whose genre contains "Comedy", `Avg Budget`, `Avg Gross`, `Avg Score` and `Avg Runtime` average their columns, and `Total Votes` adds up the votes. `R2` measures how well `Predicted Profit` matches the real profit, and the gauge on the Details page shows it at 20.61%:

```dax
R2 =
VAR AvgProfit = AVERAGE(Movies[Profit])
VAR SST = SUMX(Movies, POWER(Movies[Profit] - AvgProfit, 2))
VAR SSE = SUMX(Movies, POWER(Movies[Profit] - Movies[Predicted Profit], 2))
RETURN
    1 - DIVIDE(SSE, SST)
```

## Getting started

### Prerequisites

- Windows 10 or newer, because Power BI Desktop only runs on Windows
- [Power BI Desktop](https://www.microsoft.com/en-us/microsoft-fabric/features/power-bi/desktop), latest release
- [Git](https://git-scm.com/)

### 1. Clone the repo

Run this in PowerShell:

```powershell
git clone https://github.com/Besjan547/movie-industry-dashboard.git
cd movie-industry-dashboard
```

### 2. Open the report

In the same folder:

```powershell
Start-Process .\movie-industry-dashboard.pbix
```

This opens the report in Power BI Desktop. The data is already imported, so every card and chart works without downloading anything else.

### 3. Refresh the data (optional)

In the same folder, download the dataset from Kaggle (no account needed) and unzip it:

```powershell
curl.exe -L -o movies.zip https://www.kaggle.com/api/v1/datasets/download/danielgrijalvas/movies
Expand-Archive movies.zip -DestinationPath .
```

This saves `movies.csv` in the repo folder. The query still points to the path where I built the report (`C:\Users\AG\Desktop\movies.csv`), so change it before you refresh: in Power BI Desktop, go to Home > Transform data > Data source settings, select the source, choose Change Source, pick the new `movies.csv` and select Refresh. Git ignores `movies.zip` and `movies.csv`.

## License

This project is licensed under the [MIT License](LICENSE). The dataset is [Movie Industry](https://www.kaggle.com/datasets/danielgrijalvas/movies) by Daniel Grijalva, published on Kaggle under CC0 (public domain).
