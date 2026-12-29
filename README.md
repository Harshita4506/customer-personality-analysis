# Customer Personality Analysis – Data Cleaning and Preprocessing

## Task
**Task 1: Data Cleaning and Preprocessing**

## Dataset
Customer Personality Analysis (`marketing_campaign.csv`)

The dataset contains customer demographic information, purchase activity, campaign responses, and customer enrollment dates.

## Tools and Libraries
- Python
- Pandas
- NumPy
- Google Colab

## Workflow
1. Imported Pandas and NumPy.
2. Loaded the tab-separated source dataset using `pd.read_csv(..., sep="\t")`.
3. Inspected the dataset shape, first records, data types, missing values, duplicates, categories, and numerical summaries.
4. Created a working copy of the original DataFrame.
5. Checked and removed duplicate rows (none were found).
6. Filled missing values in `Income` with the median (`51381.5`).
7. Removed leading and trailing whitespace from the `education` and `marital_status` text columns.
8. Converted `dt_customer` to datetime using the `%d-%m-%Y` format.
9. Standardized column names to lowercase.
10. Validated the cleaned dataset and exported it as a CSV file.

## Cleaning Results

| Check | Result |
|---|---:|
| Rows | 2,240 |
| Columns | 29 |
| Missing values after cleaning | 0 |
| Duplicate rows after cleaning | 0 |
| Missing `Income` values filled | 24 |
| Median used for `Income` | 51,381.5 |
| `dt_customer` data type | datetime |

## Data Quality Notes
- Eight records have `income` values above 150,000. These were retained rather than automatically deleted.
- The value `666666` is particularly unusual and should be verified against the source data if possible.
- The categories `Alone`, `Absurd`, and `YOLO` in `marital_status` were retained because their intended meanings were not confirmed.
- No records were removed solely because they appeared unusual.

## Files
- `cleaned_customer_data.csv` – cleaned dataset.
- `Customer_Personality_Analysis.ipynb` – original Google Colab notebook (recommended repository file).
- `Customer_Personality_Analysis.pdf` – PDF export of the notebook, if included.

## How to Run
1. Open the notebook in Google Colab or Jupyter Notebook.
2. Upload the original `marketing_campaign.csv` dataset.
3. Run the notebook cells in order.
4. The final cleaned dataset is exported as `cleaned_customer_data.csv`.

## Conclusion
The dataset was inspected, cleaned, and validated using Pandas. Missing income values were imputed with the median, date and column formats were standardized, and unusual values were documented for review. The resulting dataset contains 2,240 rows and 29 columns with no missing values or duplicate rows.
