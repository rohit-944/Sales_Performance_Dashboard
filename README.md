# Sales Performance Dashboard

Interactive sales analytics dashboard built with Power BI, SQL, and Excel for analyzing sales trends across regions.

## Project Overview

Sales Performance Dashboard is a comprehensive analytics solution that helps businesses track sales performance, identify trends, and make data-driven strategic decisions. The project includes raw data files, SQL queries for data extraction, and an interactive Power BI dashboard.

## Features

- **Interactive Power BI Dashboard** - Visualize KPIs and sales trends
- **SQL Data Extraction** - Clean and transform raw sales data
- **Regional Analysis** - Identify sales performance by region
- **Automated Reporting** - Daily sales report automation
- **Strategic Insights** - Support data-driven decision making

## Business Impact

- Identified sales decline areas for improvement
- Improved reporting efficiency
- Automated daily sales reports, reducing manual work by **30%**
- Provided insights supporting strategic regional sales decisions

## File Structure

```
Sales_Performance_Dashboard/
├── dataset/
│   ├── Orders.csv       # Order details (1,504 orders)
│   └── Details.csv     # Transaction records (4,514 rows)
├── Sales Performance Dashboard.pbix  # Power BI dashboard
└── README.md
```

## Data Overview

### Orders.csv
| Column | Description |
|--------|-------------|
| Order ID | Unique order identifier |
| Order Date | Date of order |
| Customer Name | Customer name |
| State | Indian state |
| City | City name |

### Details.csv
| Column | Description |
|--------|-------------|
| Order ID | Links to Orders |
| Amount | Order amount |
| Profit | Profit from order |
| Quantity | Number of items |
| Category | Product category |
| Sub-Category | Product sub-category |
| Payment Mode | Payment method |

## Data Statistics

- **Total Orders**: 1,500+
- **Transaction Records**: 4,500+
- **Categories**: Electronics, Clothing, Furniture
- **Sub-Categories**: Phones, Printers, Saree, Kurti, Chairs, Tables, etc.
- **Payment Modes**: COD, Credit Card, Debit Card, UPI, EMI
- **Coverage**: 18 Indian states with multiple cities

## Key Metrics

- Total Revenue
- Sales Growth
- Top Performing Products
- Regional Performance
- Profit Margins
- Order Volume by Category

## Tech Stack

- **Power BI** - Dashboard visualization
- **SQL** - Data extraction and analysis
- **Excel** - Data storage and export

## Usage

1. Open `Sales Performance Dashboard.pbix` in Power BI
2. Refresh data from the dataset folder
3. Explore the interactive visualizations

## License

MIT
