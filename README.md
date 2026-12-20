# SQL Query Assistant

Ask questions about a MySQL database in plain English and get answers back in plain English. This Streamlit app uses LangChain with Google Gemini to turn a natural-language question into a SQL query, runs it against a MySQL database, and explains the result conversationally.

## Features

- Natural-language questions → generated MySQL queries
- Automatic SQL cleanup (strips markdown, prefixes, and formatting from model output)
- Conversational, human-readable answers based on the query results
- Sidebar with database info, connection test, and available tables
- Retry logic with exponential backoff for LLM calls
- Sample t-shirt store database (`mystore2`) with `t_shirts` and `discounts` tables

## Tech Stack

- **Python**
- **Streamlit** — web UI
- **LangChain** — LLM orchestration and SQL database utilities
- **Google Gemini** — language model (via `langchain-google-genai`)
- **MySQL** — database (via SQLAlchemy + PyMySQL)
- **python-dotenv** — environment configuration
- **Tenacity** — retries

## Project Structure

```
sql-query-assistant/
├── app.py                              # Streamlit application
├── database/
│   └── db_creation_t_shirts.sql        # Creates and seeds the sample database
├── requirements.txt
├── .env.example
└── .gitignore
```

## Getting Started

### 1. Create the sample database

Run the SQL script in MySQL:

```bash
mysql -u root -p < database/db_creation_t_shirts.sql
```

This creates the `mystore2` database with `t_shirts` and `discounts` tables and populates sample data.

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

Copy `.env.example` to `.env` and fill in your own values:

```bash
cp .env.example .env
```

| Variable | Description |
|---|---|
| `GOOGLE_API_KEY` | Your Google Gemini API key |
| `DB_USER` | MySQL username (default: `root`) |
| `DB_PASSWORD` | MySQL password |
| `DB_HOST` | MySQL host (default: `localhost`) |
| `DB_PORT` | MySQL port (default: `3306`) |
| `DB_NAME` | Database name (default: `mystore2`) |

### 4. Run the app

```bash
streamlit run app.py
```

## Example Questions

- How many Nike t-shirts are in stock?
- What is the average price of red t-shirts?
- Which brand has the most XL t-shirts?
- Show t-shirts with a discount greater than 20%.

## Author

**Aditya Kumar Jain** — Computer Science Engineering student, AWS Certified Cloud Practitioner.

- LinkedIn: https://www.linkedin.com/in/adityajain991/
- GitHub: https://github.com/adityakumarjain991
