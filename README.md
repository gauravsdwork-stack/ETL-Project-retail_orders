# Retail Orders ETL and Dashboard

A retail orders project that prepares data with Python and Pandas, loads it into MySQL, validates the table, and explores the data in Tableau.

## Project files

- `orders.csv` — source data used by the notebook.
- `Retail_orders.ipynb` — prepares the data, calculates order-line sales and profit, connects to MySQL, and loads the `orders` table.
- `MySQL Retail_db.sql` — selects the `retail_db` database and checks the number of rows in `orders`.
- `Retail Sales Dashboard.twb` — Tableau workbook containing the retail sales dashboard.
- `Retail Sales Dashboard.png` — dashboard preview image.
- `Book1.twb` — alternate Tableau workbook with a similar dashboard.

## Requirements

- Python and Jupyter Notebook
- Pandas, SQLAlchemy, and PyMySQL
- MySQL Server and MySQL Workbench
- Tableau Desktop

Install the Python packages if needed:

```bash
pip install pandas sqlalchemy pymysql
```

## Workflow

1. Provide the source dataset as `orders.csv`.
2. Open `Retail_orders.ipynb`. In its first cell, set the CSV path to the location of `orders.csv` on your computer. The saved notebook currently uses a Windows-specific path.
3. Make sure MySQL Server is running and the `retail_db` database exists. The notebook connects to `localhost:3306` as `root` and prompts for the password.
4. Run the notebook cells in order. It prepares the data, connects to MySQL, and writes the data to `retail_db.orders`. The load uses `if_exists="replace"`, replacing the table on each run instead of appending duplicate rows.
5. In MySQL Workbench, run `MySQL Retail_db.sql` to verify the row count. A successful load previously returned 9,994 rows.
6. Open `Retail Sales Dashboard.twb` in Tableau Desktop. Its saved connection settings point to MySQL at `127.0.0.1:3306`, database `retail_db`, user `root`. Update the connection or enter the current MySQL password if prompted, then refresh the data.

## Metric definitions

The notebook calculates discount and net unit price, then multiplies by quantity to get order-line totals:

```python
df["discount"] = df["list_price"] * df["discount_percent"] / 100
df["net_unit_price"] = df["list_price"] - df["discount"]
df["sale_price"] = df["net_unit_price"] * df["quantity"]
df["profit"] = (df["net_unit_price"] - df["cost_price"]) * df["quantity"]
```

`sale_price` is net sales for an order line, and `profit` is profit for an order line. Both include quantity and can be summed for totals.

The SQL file currently contains a row-count validation query; it does not include product rankings, monthly sales comparisons, or profit analysis queries. The Tableau workbook contains its own dashboard views and is configured to read from the MySQL `retail_db` database.

