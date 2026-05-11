# Data

Place the `electronics.json` file here before running the notebook.

The dataset is provided by the course instructor via the university portal and is not included in this repository.

## Expected Schema

| Column | Type | Description |
|--------|------|-------------|
| Customer_ID | string | Unique customer identifier (UUID) |
| Age | int | Customer age |
| Gender | string | Male / Female / Other |
| Income_Level | string | Low / Medium / High |
| Address | string | Customer address |
| Transaction_ID | string | Unique transaction identifier |
| Purchase_Date | date | Date of purchase (YYYY-MM-DD) |
| Product_ID | string | Unique product identifier |
| Product_Category | string | e.g., Electronics, Books, Clothing |
| Brand | string | Brand_A / Brand_B / Brand_C / etc. |
| Purchase_Amount | int | Transaction value |
| Average_Spending_Per_Purchase | int | Computed average spend |
| Purchase_Frequency_Per_Month | int | How often customer buys per month |
| Brand_Affinity_Score | int | Preference score for a brand |
| Product_Category_Preferences | string | Low / Medium / High preference level |
| Month | string/int | Month of purchase |
| Year | int | Year of purchase |
| Season | string | Winter / Spring / Summer / Fall |
| Will_Purchase_Next_Month | int | Binary target: 1 = yes, 0 = no |
