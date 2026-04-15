# Data Dictionary

## merged_gdp_petrol_clean.csv

| Column           | Type    | Description                        | Source       |
|------------------|---------|------------------------------------|--------------|
| country          | string  | Full country name                  | Kaggle       |
| year             | integer | Calendar year (1980–2024)          | Kaggle       |
| gdp_usd          | float   | Nominal GDP in US dollars          | World Bank   |
| gdp_per_capita   | float   | GDP divided by population          | World Bank   |
| petrol_price     | float   | Annual avg petrol price (USD/litre)| OWID         |
| region           | string  | World Bank regional classification | Derived      |
| income_group     | string  | Low / middle / high income         | World Bank   |