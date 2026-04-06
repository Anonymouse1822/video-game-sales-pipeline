# Video Game Sales ETL Pipeline (1980-2024)

An end-to-end Data Engineering ETL pipeline built using PySpark, SQLite, and Matplotlib that processes 64,000+ video game sales records spanning 44 years of gaming history.

## Pipeline Architecture

Kaggle CSV (64K rows) --> Extract (PySpark) --> Transform (Clean + Enrich) --> Load (SQLite) --> Analyze (SQL) --> Visualize (Matplotlib)

## Key Insights
- PS2 dominates console sales at 20.5% global market share
- Action and Sports genres lead all categories in total revenue
- Global gaming sales peaked around 2008-2009
- Nintendo and Electronic Arts are the top publishers by total sales

## Tech Stack

| Layer | Tool |
|-------|------|
| Language | Python 3 |
| Big Data Processing | PySpark 4.0 |
| Data Transformation | Pandas |
| Storage | SQLite + SQLAlchemy |
| Visualization | Matplotlib |
| Environment | Google Colab |
| Data Source | Kaggle - Video Game Sales 1980-2024 |

## Project Structure

```
video-game-sales-pipeline/
|-- video_game_sales_pipeline.ipynb   # Main ETL notebook
|-- clean_vg_data.csv                 # Cleaned dataset
|-- report_publishers.csv            # Publisher summary report
|-- report_genres.csv                # Genre summary report
|-- video_game_dashboard.png         # 4-panel visual dashboard
|-- video_games.db                   # SQLite database
|-- Video Games Sales (1980-2024) - Raw.csv  # Source data
```

## How to Run

```bash
pip install pyspark pandas matplotlib sqlalchemy
```

Open video_game_sales_pipeline.ipynb in Google Colab and run all cells.

## ETL Steps

1. EXTRACT - Load raw Kaggle CSV using PySpark (64,016 rows)
2. TRANSFORM - Drop nulls, fix data types, standardize text, filter valid years
3. LOAD - Store clean data into SQLite database via Pandas bridge
4. ANALYZE - Run SQL queries for publisher rankings, genre trends, decade analysis
5. VISUALIZE - Generate 4-panel dashboard (publishers, genres, yearly trend, consoles)
6. EXPORT - Save clean CSVs and reports for BI consumption

## Dashboard Preview

![Video Game Sales Dashboard](video_game_dashboard.png)

## Dataset
- Source: Kaggle - Video Game Sales and Industry Data 1980-2024
- Records: 64,016 games
- Columns: title, console, release_year, genre, publisher, developer, critic_score, total_sales, regional sales

---
Project 2 of my Data Engineering Portfolio | Built by Onkar Patil
