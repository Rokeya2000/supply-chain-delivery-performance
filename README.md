# Supply Chain Delivery Performance

## Overview
This project analyzes supplier delivery performance using a synthetic dataset. 
The goal is to evaluate reliability, on-time delivery rate, and identify underperforming suppliers.

## Objectives
- Calculate overall on-time delivery rate
- Compare supplier performance
- Identify suppliers with higher late delivery rates
- Visualize performance trends

## Tools Used
- Python (Pandas, Matplotlib)
- SQL (example analytical queries)

## Key Metrics
- On-time delivery percentage
- Supplier performance ranking
- Monthly delivery trends

## Project Structure
- `src/generate_data.py` – creates synthetic delivery dataset  
- `src/analysis.py` – KPI analysis and visualization  
- `sql/queries.sql` – sample SQL performance queries  
- `data/deliveries.csv` – generated dataset  

## How to Run
1. Generate the dataset:
   ```bash
   python src/generate_data.py