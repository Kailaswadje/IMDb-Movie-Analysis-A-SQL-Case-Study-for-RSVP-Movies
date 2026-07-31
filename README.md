# 🎬 IMDb Movie Analysis — A SQL Case Study for RSVP Movies

A pure-SQL analytics case study helping **RSVP Movies** plan their next film release using insights mined from the IMDb database — genres, ratings, actors, directors, and global release strategy.

![SQL](https://img.shields.io/badge/SQL-MySQL-4479A1?logo=mysql&logoColor=white)
![Analysis](https://img.shields.io/badge/Type-Business%20Case%20Study-success)
![Data](https://img.shields.io/badge/Data-IMDb-F5C518?logo=imdb&logoColor=black)

---

## 📌 Business Problem

RSVP Movies, an Indian film production house, has delivered mostly domestic hits and now plans a **global release**. Before committing budget, they want data-backed answers:

- Which **genres** perform best worldwide?
- Which **actors, actresses, and directors** should they sign?
- What do **ratings and votes** reveal about audience preferences?
- Which **production houses and partners** are worth collaborating with?

Every answer in this project comes from SQL — no Python, no BI tools.

---

## 📊 Database Schema

The IMDb relational database includes six core tables:

| Table | Contents |
|---|---|
| `movie` | Title, year, duration, country, income, languages, production company |
| `genre` | Movie–genre mappings |
| `ratings` | Average rating, total votes, median rating |
| `names` | People (actors, directors) with details |
| `director_mapping` | Movie–director relationships |
| `role_mapping` | Movie–actor/actress relationships |

---

## 🔍 Analysis Segments

**Segment 1 — Movie landscape:** yearly & monthly release trends, country-wise production, genre distribution

**Segment 2 — Ratings deep-dive:** top-rated movies, production houses with the best hit rates, genre-wise average ratings

**Segment 3 — People analytics:** top actors/actresses by median rating, most consistent directors, actor-director duos

**Segment 4 — Strategy queries:** identifying the ideal genre, cast, and partners for RSVP's global release

---

## 🛠️ SQL Concepts Demonstrated

- Complex **multi-table JOINs** across 6 tables
- **Window functions** — `RANK()`, `DENSE_RANK()`, `ROW_NUMBER()`, running totals
- **CTEs** (WITH clauses) for readable multi-step logic
- **Aggregations** with `GROUP BY` + `HAVING` filters
- Subqueries, `CASE WHEN` classification logic, and date functions

---

## 💡 Sample Insights

- **Drama** emerges as the most produced and consistently well-rated genre
- A shortlist of directors and actor pairs with consistently high median ratings gives RSVP a concrete casting strategy
- Vote counts matter: high ratings with low votes can be misleading — the analysis weights both

---

## 🚀 How to Run

1. Import the IMDb dataset into MySQL
2. Open the `.sql` script in MySQL Workbench
3. Run segment by segment — each question is numbered and commented

---

## 🙏 Acknowledgements

Case study completed as part of the **upGrad & IIIT Bangalore Advanced Certificate Programme**.

## 👤 Author

**Kailas Wadje** — MSc Data Science & AI, University of Liverpool
[GitHub](https://github.com/Kailaswadje) · [LinkedIn](https://www.linkedin.com/in/kwadaje/)

⭐ Star the repo if you found it useful!
