# 🎬 IMDB Global Movie Strategy Analysis

**Tool:** SQL (MySQL)  
**Author:** [Maheshwari Chevva](https://github.com/mahichevva03)  
**LinkedIn:** [linkedin.com/in/maheshwari-chevva-6320372a9](https://www.linkedin.com/in/maheshwari-chevva-6320372a9)

---

## 📌 Project Objective

This project simulates a real-world business scenario where a film studio — RSVP Movies — is planning its next release and needs data-driven answers to key strategic questions. Using the IMDB database, I conducted a 29-question end-to-end SQL analysis across 4 analytical segments to guide production, casting, and partnership decisions.

---

## 🗂️ Database Schema

The analysis spans 6 tables:

| Table | Description |
|---|---|
| `movie` | Movie details — title, year, country, language, duration |
| `genre` | Genre mapping per movie |
| `ratings` | Avg rating, total votes, median rating |
| `names` | Cast and crew details |
| `role_mapping` | Actor/actress role assignments |
| `director_mapping` | Director assignments per movie |

---

## 🔍 Analysis Segments

### Segment 1 — Movie & Genre Trends
- Total movies released per year and month
- Movies produced in USA and India (2019)
- Genre with highest movie count
- Average movie duration by genre
- Thriller genre rank using `RANK()`

### Segment 2 — Ratings Analysis
- Min/max values across all rating columns
- Top 10 movies by average rating
- Movie count by median rating
- Production houses with most hit movies (avg rating > 8)
- Movies released between April 2018–2019 with median rating of 8
- German vs Italian movies by total votes

### Segment 3 — Cast & Crew Analysis
- Null value audit on names table
- Top 3 directors in top 3 genres (avg rating > 8)
- Top 2 actors by median rating ≥ 8
- Top 3 production houses by total votes received
- Top actors in Indian movies (weighted avg rating, min 5 movies)
- Top 5 actresses in Hindi movies (weighted avg rating, min 3 movies)
- Thriller movies classified as Superhit / Hit / One-time-watch / Flop

### Segment 4 — Advanced Analytics
- Genre-wise running total and moving average of movie duration
- Top 5 highest-grossing movies per year (top 3 genres)
- Top 2 production houses for multilingual hit movies
- Top 3 actresses in Drama superhits (avg rating > 8)
- Top 9 directors: movie count, avg inter-movie days, ratings, votes, duration

---

## 🛠️ SQL Techniques Used

- `JOIN` (INNER, LEFT) across multiple tables
- `RANK()`, `DENSE_RANK()` window functions
- `SUM() OVER()` running totals
- `AVG() OVER()` moving averages
- Weighted average calculations
- `CASE WHEN` classification logic
- `POSITION()` for multilingual detection
- Subqueries and CTEs
- Aggregate functions with `GROUP BY` and `HAVING`

---

## 💡 Key Findings

- **Drama** is the highest-produced genre overall
- **March** sees peak movie releases month-on-month
- **Marvel Studios** leads in total votes received
- **Vijay Sethupathi** ranks #1 among Indian actors by weighted rating
- **Taapsee Pannu** tops Hindi actresses with a 7.74 average rating
- **James Mangold** is the top-rated director across top genres

---

## 📁 Files

| File | Description |
|---|---|
| `IMDB_question.sql` | Complete 29-question SQL script |

---

## 🚀 How to Run

1. Set up a MySQL database and import the IMDB dataset
2. Run `USE imdb;`
3. Execute queries from `IMDB_question.sql` sequentially
