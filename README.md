# Library Management System – Search & Reports

A Flask + MySQL web application that extends [library-system-auth-and-crud](https://github.com/mariam-alwakeel/library-system-auth-and-crud) with search and reporting pages built on SQL queries.

Built as part of a Database Systems course.

## Features

- Everything from the previous stage: registration and login, CRUD for books and authors, image upload
- A 6-table relational schema with books, authors, publishers, categories, members and loans
- Search and report pages (below), each backed by a documented SQL query
- Search form protected against SQL injection using prepared statements

## Pages

| Page | URL | What it shows | SQL features |
| --- | --- | --- | --- |
| Search books | `/search` | Filter by title keyword, price range and category; cheapest first | `WHERE`, `LIKE`, `BETWEEN`, `ORDER BY` |
| Catalogue | `/catalogue` | All books with author, publisher and category names | `JOIN` (3 tables) |
| Reports | `/reports` | Books and average price per category; authors with at least 2 books; total, smallest and largest price | `GROUP BY`, `HAVING`, `SUM/MIN/MAX/AVG` |
| Loans | `/loans` | Loans not returned yet; members who never borrowed; books never borrowed | `JOIN`, `LEFT JOIN ... IS NULL` |
| Most borrowed | `/most-borrowed` | Top 3 most borrowed books and the member with the most loans | `GROUP BY`, `ORDER BY`, `LIMIT` |
| Authors and books | `/authors-books` | Every author with their book count (including 0); books whose author and publisher share a country | `LEFT JOIN`, `JOIN` |

The SQL behind each page is also in `problem2_Queries.sql`.

## SQL Injection Protection

The search query contains only placeholders; user input is sent separately using a prepared cursor:

```sql
WHERE b.title LIKE %s AND b.price BETWEEN %s AND %s AND (%s IS NULL OR b.category_id = %s)
```

Input such as `'; DROP TABLE BOOK; --` is treated as plain text and matches nothing.

## Tech Stack

Python · Flask · MySQL · HTML/CSS

## Project Structure

```
├── problem2_DDL.sql            # creates the `library` database and its 6 tables
├── problem2_DML.sql            # seed data
├── problem2_Queries.sql        # the SQL behind each page
├── problem2_users.sql          # optional: users table
├── problem2_bonus_images.sql   # optional: image columns
└── website/
    ├── app.py
    ├── requirements.txt
    ├── .env.example
    ├── templates/
    └── static/
```

## Getting Started

**Requirements:** Python 3.9+ and MySQL Server.

### 1. Create the database

```bash
mysql -u root -p < problem2_DDL.sql
mysql -u root -p < problem2_DML.sql
```

`problem2_DDL.sql` drops and re-creates the `library` database. The login table is created automatically by the website.

### 2. Set up and run the website

```bash
cd website
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # macOS / Linux
pip install -r requirements.txt
```

Copy `.env.example` to `.env` and set `DB_USER`, `DB_PASSWORD` and `SECRET_KEY`, then:

```bash
python app.py
```

Open http://127.0.0.1:5000, register an account, and use the menu to open the pages.

## Troubleshooting

- **Access denied for user:** check `DB_USER` and `DB_PASSWORD` in `website/.env`.
- **Unknown database 'library':** run `problem2_DDL.sql` and `problem2_DML.sql` first.
- **Port 5000 already in use:** stop the other `python app.py` process.

> Never commit your real `.env` file or passwords.
