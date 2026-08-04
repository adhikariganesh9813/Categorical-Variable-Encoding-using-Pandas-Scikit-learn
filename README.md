# Categorical Variable Encoding using Pandas & Scikit-learn

A short notebook project that demonstrates how to encode categorical variables using pandas `get_dummies` and scikit-learn `LabelEncoder`. The workflow includes creating dummy variables, merging them with the original dataset, dropping redundant categories, and exporting the final encoded dataset.

## Dataset
- `B Example 1 - Data Encoding.xlsx` (included in the repo)

## Notebook
- `B Dummies_GC.ipynb`
  - Loads the Excel dataset
  - Creates dummy variables for categorical columns
  - Merges dummy variables with the original data
  - Drops redundant dummy columns
  - Exports the final encoded dataset as `final.xlsx`
  - Demonstrates `LabelEncoder` for basic categorical encoding

## Requirements
- Python 3.x
- pandas
- scikit-learn
- openpyxl (for `.xlsx`)
- Jupyter Notebook (or Google Colab)

Install locally:
```bash
python3 -m pip install pandas scikit-learn openpyxl jupyter
```

## How to run
### Option 1: Google Colab
1. Open `B Dummies_GC.ipynb` in Colab.
2. Upload the dataset when prompted.

### Option 2: Local Jupyter
1. Start Jupyter:
   ```bash
   jupyter notebook
   ```
2. Open `B Dummies_GC.ipynb`.
3. If needed, replace the Colab upload cells with a local path:
   ```python
   import pandas as pd
   df = pd.read_excel("B Example 1 - Data Encoding.xlsx")
   ```

## Outputs
- Encoded dataset exported as `final.xlsx`

## Project structure
- `B Dummies_GC.ipynb` — dummy variable encoding workflow
- `B Example 1 - Data Encoding.xlsx` — dataset
