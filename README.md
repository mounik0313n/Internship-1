# Internship-1 - daily practice log (June-July)

Day-by-day exercises written during an internship training programme: Python fundamentals, SQL (MySQL), basic Flask, NumPy, and one exploratory data-cleaning notebook. Files are named by the date they were written. This is a learning log, not a project.

## Contents

| Topic | Files |
|---|---|
| Python basics, loops, functions | `6th june(basics,loops,functions).ipynb`, `6th_june(basics,loops,functions)2.ipynb` |
| OOP (classes, inheritance) | `7th June(OOPS)1.ipynb` |
| Lists, sets, dicts, tuples | `10th june(Lists,Sets,Dict,Tuples)1.ipynb` |
| SQL: schema practice (doctor/patient/booking tables) | `14th june (sql practice).sql` |
| SQL: DDL, DML, operators | `17th june(DDL,DML,Operators).sql` |
| SQL: queries and functions | `18th june(DQL,Func).sql` |
| SQL: joins, normalisation | `19th june(joins,normalisation).sql` |
| SQL: stored procedures, cursors | `21st june(Stored Procedures,CUR)1.sql` |
| SQL: mixed practice | `23rd june(Sql_practice).sql` |
| SQL: TCL, triggers, views | `24th june(TCL,TRIGGERS,VEIW,COMMANDS)1.sql` |
| Flask: hello world, routing, MySQL insert/list | `18th june(basic flask).py`, `18th june(flask_route).py`, `18th june(flask_db_connection).py` |
| Flask: register user + send welcome email (Flask-Mail + MySQL) | `26th june(flask_api).py`, `bulkemail copy/` (same app with template, schema and requirements) |
| NumPy basics | `1st july(numpy).ipynb` |
| Loan dataset cleaning / EDA | `loan.ipynb` |

### `loan.ipynb`
Loads a 30,000-row loan dataset (`Loan 2.csv`, **not included in the repo**; cell 2 output shows 30,000 rows x 24 columns), inspects null percentages, drops rows without `Loan Sanction Amount (USD)`, plots distributions, and flags outliers with Z-score and IQR methods. It stops at data cleaning - there is no model. Some cells re-load the raw CSV, so later outputs do not reflect earlier cleaning.

## Running
- SQL files: run in a MySQL client (`mysql < file.sql`); each creates its own tables.
- Flask examples need MySQL running and environment variables instead of hardcoded credentials:
  `MYSQL_PASSWORD`, and for the email apps `MAIL_USERNAME`, `MAIL_PASSWORD` (Gmail app password), `MAIL_SENDER`.
  `pip install -r "bulkemail copy/requirements.txt"` then `python "bulkemail copy/final.py"`.
- `18th june(flask_db_connection).py` renders `index.html`/`users.html` templates that are not in the repo.

## Limitations
Coursework-level code: no tests, no error handling beyond basics, Flask apps run with `debug=True`, the bulk-email route sends to every stored address without auth or rate limiting.
