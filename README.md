# IMDb Movie Analysis — SQL Case Study (RSVP Movies)

A pure-SQL analytics project exploring a relational IMDb database of **7,997 movies released between 2017 and 2019**, built to help RSVP Movies plan its first global film release with data-backed decisions on genre, cast, crew, and production partners.

## Business Objective

RSVP Movies, an Indian film production company, is planning to go global. Using three years of IMDb data, this project answers the questions that matter before greenlighting a film: Which genres dominate? What do audiences rate highly? Which directors, actors, and production houses consistently deliver? The entire analysis is performed in **MySQL** using joins, aggregations, subqueries, CTEs, and window functions.

## Database Schema (6 tables)

| Table | Rows | Description |
|---|---|---|
| `movie` | 7,997 | Title, year, date published, duration, country, gross income, languages, production company |
| `genre` | 14,662 | Movie–genre mapping (13 distinct genres; movies can have multiple) |
| `ratings` | 7,997 | Average rating, total votes, median rating per movie |
| `names` | 25,735 | People — name, height, date of birth, known-for movies |
| `director_mapping` | 3,867 | Movie–director relationships |
| `role_mapping` | 15,615 | Movie–actor/actress relationships (7,446 actors, 5,166 actresses) |

An ER diagram of the schema is included in `IMDb_movies_Data_and_ERD_final.xlsx`.

## Key Insights from the Analysis

**Movies & trends**
- 7,997 movies across 3 years: 3,052 (2017), 2,944 (2018), 2,001 (2019)
- Top producing countries: USA (2,260) and India (1,068 including co-productions)
- 3,724 movies (46.6%) have no worldwide gross income recorded

**Genres**
- Drama dominates with 4,285 movies, followed by Comedy (2,412), Thriller (1,484), Action (1,289), and Horror (1,208)
- 3,289 movies (41%) belong to exactly one genre
- Average Drama movie duration: 106.8 minutes

**Ratings & audience**
- Overall average rating: 5.81 across all movies; average votes per movie: ~6,765
- Only 249 movies (3.1%) achieved an average rating above 8 — the benchmark for a "hit"
- *Avengers: Infinity War* leads with 725,138 total votes (rating 8.5), followed by *Avengers: Endgame* (602,792 votes)
- Most common median rating: 7 (2,235 movies)

**Crew & production**
- Most prolific directors: Andrew Jones and A.L. Vijay (5 movies each)
- Production houses with the most hit movies (rating > 8): National Theatre Live and Dream Warrior Pictures (3 each)

## SQL Concepts Demonstrated

`INNER/LEFT JOIN` · `GROUP BY` & aggregate functions · Subqueries · Common Table Expressions (CTEs) · Window functions (`RANK`, `DENSE_RANK`, `ROW_NUMBER`) · `CASE WHEN` classification · Date functions · String functions · `HAVING` filters

## Repository Structure

```
├── IMDB_dataset_import.sql              # Database schema + full data import (6 tables)
├── IMDb_Analysis_Solution.sql           # Analysis queries with insights
├── IMDb_movies_Data_and_ERD_final.xlsx  # Data dictionary + ER diagram
└── README.md
```

## How to Run

```sql
-- 1. Import the database (MySQL 8.0+)
SOURCE IMDB_dataset_import.sql;

-- 2. Run the analysis queries
USE imdb;
SOURCE IMDb_Analysis_Solution.sql;
```

---

*Author: Kailas Wadje — MSc Data Science & AI, University of Liverpool*
