# Netflix Catalogue Analytics | SQL Server

**Independent SQL portfolio case study · Content inventory · Genre and country segmentation · Data-quality checks**

![Netflix project illustration](./logo.png)

## Business objective

Explore a historical catalogue of movies and TV shows to understand its content mix, release years, rating distribution, genres and countries. This is a catalogue analysis, not an analysis of viewership, subscriptions, platform revenue or current availability.

## Data and files

The source is attributed to the [Netflix Movies and TV Shows Kaggle dataset](https://www.kaggle.com/datasets/shivamb/netflix-shows?resource=download). The included CSV contains title identifiers, content type, director, cast, country, date added, release year, rating, duration, genre and description.

| File | Purpose |
|---|---|
| [netflix_titles.csv](./netflix_titles.csv) | Historical catalogue data |
| [Schemas.sql](./Schemas.sql) | Draft table definition |
| [Business Problems Netflix.sql](./Business%20Problems%20Netflix.sql) | Written list of 15 analytical questions |
| [Netflix_Movies_Data_Analysis.sql](./Netflix_Movies_Data_Analysis.sql) | Original worked SQL exercises and notes |

## Analysis coverage

- Count films and series; rank common ratings within each content type using grouped counts and window functions.
- Compare release years and parse the duration field, keeping movie minutes separate from TV seasons.
- Expand comma-separated country, genre, director and cast values using SQL Server string splitting; trim tokens and count titles at the intended grain.
- Explore missing directors and historical date-added windows; test simple description keyword flags without treating these as quality ratings.

## Reproduction and query review

Use SQL Server in a scratch database. Import the CSV with appropriate Unicode text widths and quoted-field handling. Confirm the CSV and table naming before running queries. The original exercise file contains prose/bullet markers and references both `netflix` and `Netflix_Movies` with `cast` / `casts`; it is not a clean one-command executable script. Run individual statements after aligning the schema. The earlier README also mixed PostgreSQL syntax with T-SQL; the illustrative queries below use SQL Server instead.

```sql
-- Assumes an imported dbo.netflix table with the CSV column names.
SELECT type, COUNT(DISTINCT show_id) AS titles
FROM dbo.netflix
GROUP BY type
ORDER BY titles DESC;

SELECT TOP (5) TRIM(c.value) AS country,
       COUNT(DISTINCT n.show_id) AS titles
FROM dbo.netflix AS n
CROSS APPLY STRING_SPLIT(n.country, ',') AS c
WHERE NULLIF(TRIM(c.value), '') IS NOT NULL
GROUP BY TRIM(c.value)
ORDER BY titles DESC, country;
```

Before treating output as business findings, verify title-ID uniqueness, missing fields, date conversion, duration units and multi-country/genre duplication. Country counts overlap across co-productions; they cannot be summed as unique title counts. Use a fixed as-of date from the dataset for historical windows instead of today's date.

### Original exercise issues to resolve

| Exercise | Review finding |
|---|---|
| Movies released in 2020 | Add a Movie type filter |
| Director Rajiv Chilaka | Original filter names Daniel Sandu |
| Yearly India releases | Original query selects Japan and computes share, not an average |
| Indian film actors | Add Movie and country-token filters; use top ten rather than eight |
| Description keyword flag | Use neutral match/no-match labels; presence of a word is not an assessment of content quality |

No query outputs have been executed here; these are documented review notes and improved illustrative queries, not changes to the original SQL files.

**Skills demonstrated:** relational exploration, aggregation, CTEs, ranking, text parsing and analytical validation.

---
**Khurram Naveed** | Data analytics portfolio  
[Portfolio](https://khurraminsights.github.io/Portfolio-/) · [GitHub](https://github.com/khurraminsights) · [LinkedIn](https://www.linkedin.com/in/khurram-naveed-0083851aa/)
