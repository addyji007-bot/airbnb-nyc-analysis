# NYC Airbnb — Data Cleaning & Visualization

## Problem Statement
Clean and explore the NYC Airbnb Open Data (2019) to uncover pricing patterns 
and prepare it for further analysis.

## Dataset
Source: [Kaggle - NYC Airbnb Open Data](link)
~49,000 listings, 16 columns (price, location, room type, reviews, etc.)

## Data Cleaning Steps
- Handled missing values: `reviews_per_month` → 0, `name`/`host_name` → 'Unknown', 
  `last_review` → left as NaT (no reviews)
- Removed 0 duplicate rows
- Removed invalid listings (`price` = 0) and outliers using IQR method
- Final dataset: ~45,900 clean rows

## Key Findings
1. **Price distribution** is right-skewed, with clustering around round numbers 
   ($50, $100, $150) — suggests price anchoring by hosts.
   ![Price Distribution](images/price_distribution.png)

2. **Manhattan** has the highest median price (~$135), **Bronx** the lowest (~$65).
   ![Price by Neighborhood](images/price_by_neighborhood.png)

3. **Entire home/apt** and **Private room** dominate listing types; shared rooms are rare.
   ![Room Type Count](images/room_type_count.png)

4. Price shows **weak correlation** with numeric features (max 0.17), suggesting 
   categorical factors like location and room type drive price more than metrics 
   like review count.
   ![Correlation Heatmap](images/correlation_heatmap.png)

5. Mapping listings by lat/long visually confirms Manhattan commands premium 
   pricing, with price dropping in outer boroughs.
   ![Price Map](images/price_map.png)

## Tech Stack
Python, Pandas, Matplotlib, Seaborn

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```
