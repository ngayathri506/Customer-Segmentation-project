# Customer Segmentation Using K-Means Clustering

**Internship Project 2 | Data Analytics / Machine Learning**

## Project objective
Segment customers into groups with similar characteristics using K-Means clustering. The demonstration uses annual income, spending score, and purchase frequency, then summarizes each segment to support targeted marketing ideas.

## Important dataset note
The included dataset is **synthetic (simulated)** and was generated for this project so the workflow is reproducible without sharing private customer information. It is not a real company's customer data. If your internship requires an external/public dataset, replace `data/customer_data.csv` with an approved dataset and update the report to identify its source.

## Repository structure
- `data/customer_data.csv` — input dataset (600 simulated customer records)
- `data/customer_segments_output.csv` — generated dataset with cluster assignments
- `data/segment_summary.csv` — cluster-level summary
- `notebook/Customer_Segmentation.ipynb` — complete analysis notebook
- `visualizations/` — generated project charts
- `Project_Report.pdf` — written report

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Jupyter Notebook / Google Colab.

## How to run
1. Download or clone this repository.
2. Open `notebook/Customer_Segmentation.ipynb` in Jupyter or upload it to Google Colab.
3. If using Colab, upload the `data` folder or adjust the CSV path in the first data-loading cell.
4. Run the notebook from top to bottom.

## Method
1. Inspect and clean data.
2. Explore distributions and relationships.
3. Standardize selected numeric variables.
4. Compare candidate K values using inertia and silhouette score.
5. Fit K-Means and profile the resulting clusters.
6. Visualize and export the segment assignments.

## Responsible interpretation
Cluster labels are descriptive, not verified customer identities. Use real customer data only when authorized, protect personal information, and validate any marketing action with business stakeholders and experiments.
