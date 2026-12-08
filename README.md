# SQL Data Analytics Project

[![GitHub](https://img.shields.io/badge/GitHub-Ushapriya06-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ushapriya06) [![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server) [![License](https://img.shields.io/github/license/Ushapriya06/sql-data-analytics-project?style=for-the-badge&color=2EA043)](LICENSE) 

The materials of my data analytics project: the data, every SQL query, and the project roadmap.

⭐ If this project helps you, star the repository so other learners can find it too.

You explore a sales database step by step, then go deeper with trends, segments and two full reports.

```
sql-data-analytics-project/
├── datasets/                          the data, as CSV files
│   └── csv-files/                     bronze, silver and gold layer tables
├── docs/                              the project roadmap
│   └── project roadmap.jpg
├── scripts/                           the queries, in order
│   ├── 01_init_database.sql           builds the database from the CSV files
│   ├── 02_database_exploration.sql
│   ├── ...
│   └── 14_report_products.sql
├── LICENSE
└── README.md
```

## 🚀 Getting started

1. Clone the repository.

   ```bash
   git clone https://github.com/Ushapriya06/sql-data-analytics-project.git
   ```

2. Open `scripts/01_init_database.sql` in SQL Server Management Studio (SSMS) and update the file path so it points to the `datasets/csv-files/` folder on your machine.
3. Run the script to create the database and load the data.
4. Run the other scripts in order, `02` to `14`.

**You need:** SQL Server (2019 or newer) and SSMS.

## 🗃️ The data

The data follows the medallion architecture, with three layers of CSV files in `datasets/csv-files/`:

| Layer | Tables | What it holds |
|:--|:--|:--|
| 🥉 **Bronze** | `crm_cust_info`, `crm_prd_info`, `crm_sales_details`, `erp_cust_az12`, `erp_loc_a101`, `erp_px_cat_g1v2` | The raw data from the CRM and ERP source systems |
| 🥈 **Silver** | the same six tables | The cleaned and standardized data |
| 🥇 **Gold** | `dim_customers`, `dim_products`, `fact_sales`, `report_customers`, `report_products` | The business-ready star schema and the two reports |

<details>
<summary><b>The scripts</b>: what each one does</summary>

**Exploratory data analysis**

| # | Script | What it does |
|--:|:--|:--|
| 1 | [01_init_database.sql](scripts/01_init_database.sql) | Builds the database and loads the CSV files |
| 2 | [02_database_exploration.sql](scripts/02_database_exploration.sql) | Explores the tables and columns |
| 3 | [03_dimensions_exploration.sql](scripts/03_dimensions_exploration.sql) | Explores the dimensions, such as country, category and product |
| 4 | [04_date_range_exploration.sql](scripts/04_date_range_exploration.sql) | Finds the date range and the age of the data |
| 5 | [05_measures_exploration.sql](scripts/05_measures_exploration.sql) | Calculates the big numbers: sales, quantity, orders, customers |
| 6 | [06_magnitude_analysis.sql](scripts/06_magnitude_analysis.sql) | Compares the measures across the dimensions |
| 7 | [07_ranking_analysis.sql](scripts/07_ranking_analysis.sql) | Ranks the top and bottom performers |

**Advanced analytics**

| # | Script | What it does |
|--:|:--|:--|
| 8 | [08_change_over_time_analysis.sql](scripts/08_change_over_time_analysis.sql) | Tracks trends and seasonality over time |
| 9 | [09_cumulative_analysis.sql](scripts/09_cumulative_analysis.sql) | Builds running totals and moving averages |
| 10 | [10_performance_analysis.sql](scripts/10_performance_analysis.sql) | Compares the current value with the average and the previous year |
| 11 | [11_part_to_whole_analysis.sql](scripts/11_part_to_whole_analysis.sql) | Shows which categories contribute most to the total |
| 12 | [12_data_segmentation.sql](scripts/12_data_segmentation.sql) | Groups the products and customers into segments |
| 13 | [13_report_customers.sql](scripts/13_report_customers.sql) | Builds the customer report |
| 14 | [14_report_products.sql](scripts/14_report_products.sql) | Builds the product report |

</details>

---

## 🗺️ What you build

![The project roadmap](docs/project%20roadmap.jpg)

The project has two parts, and the scripts follow them:

- **Exploratory data analysis**, scripts `02` to `07`: you get to know the data, from the tables and dates to the big numbers and the top performers.
- **Advanced analytics**, scripts `08` to `14`: you go deeper with trends, running totals, performance, part-to-whole and segments. Two reports close the project, one for customers and one for products.

## 🧠 SQL techniques used

- Aggregate functions and `GROUP BY`
- Window functions: `ROW_NUMBER`, `RANK`, `LAG`, running totals with `SUM() OVER`
- CTEs and subqueries
- `CASE WHEN` for segmentation
- Date functions for time-based analysis
- Joins across the star schema

---

## 🤝 Connect

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ushapriya06)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/g-ushapriya-3830072a9/) 
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:<ushapriya006@gmail.com>)


## 🛡️ License

[MIT](LICENSE). Use it, change it, share it, with attribution.

## 🌟 About me

Hi, I'm **G Ushapriya**, an aspiring Data Analyst based in Hyderabad, India. I'm strengthening my skills in SQL, Python, Excel and Power BI, with a focus on exploratory data analysis, data cleaning and visualization.
