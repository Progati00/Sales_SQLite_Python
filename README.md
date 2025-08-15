# Basic Sales Summary with SQLite and Python

### Project Overview
This project demonstrates how to use **SQLite** and **Python** to analyze simple sales data. The goal was to create a tiny database, query it for sales summaries, and visualize results using Python libraries.  

### Features
- Create a lightweight SQLite database (`sales_data.db`) with a `sales` table.  
- Insert sample sales data (products, quantity sold, and price).  
- Use SQL queries to calculate:
  - Total quantity sold per product  
  - Total revenue per product  
- Display results in a **tabular format** using **pandas**.  
- Plot a simple **bar chart** of revenue per product using **matplotlib**.  
- Save the chart as an image (`sales_chart.png`).  

### Tools & Libraries
- **Python** (built-in `sqlite3`)  
- **pandas** for data handling  
- **matplotlib** for data visualization  
- SQLite (lightweight database engine built into Python)  

### How It Works
1. Connect to `sales_data.db` (creates file if it doesn’t exist).  
2. Create a `sales` table if it doesn’t already exist.  
3. Insert sample data if the table is empty.  
4. Run a SQL query to summarize sales by product.  
5. Display results in the terminal using `pandas`.  
6. Plot a bar chart of revenue by product and save it as `sales_chart.png`.  
7. Close the database connection.  

### Sample Output

**Sales Summary Table:**

| product | total_qty | revenue |
|---------|-----------|---------|
| Banana  | 25        | 7.75    |
| Orange  | 20        | 13.10   |
| Apple   | 14        | 7.00    |
| Grapes  | 15        | 16.20   |

**Bar Chart:**  
Revenue by Product is visualized in a simple bar chart (saved as `sales_chart.png`).  

### How to Run
1. Clone the repository:
```bash
git clone https://github.com/Progati00/Sales_SQLite_Python.git
```
2. Navigate to the project folder:
```bash
cd Sales_SQLite_Python
```
3. Run the Python script:
```bash
python sales_summary.py
```
4. View results in the terminal and check the generated bar chart image (chart.png).
   
