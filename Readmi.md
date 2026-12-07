# Project 01: Exploratory Data Analysis (EDA) on the Titanic Dataset

**Internship Track:** Data Science & AI — InternCircle  
**Tools Used:** Python 3, Pandas, NumPy, JupyterLab

## Project Overview
This project explores the historical Titanic passenger dataset (`891` rows, `12` columns) to uncover demographic and socioeconomic factors associated with passenger survival.

## Data Cleaning Decisions
- **`Age` (177 missing values):** Imputed using the median age grouped by `Pclass` and `Sex` so age estimates reflect class demographics without distortion from extreme outliers.
- **`Cabin` (687 missing values):** Dropped because 77.10% of values were missing, making imputation unreliable.
- **`Embarked` (2 missing values):** Filled using the mode (`S` — Southampton).
- **Duplicates & Types:** Verified `0` duplicate records and cast `Sex`, `Pclass`, and `Embarked` to `category` types.

## Key Statistical Findings
| Factor | Highest Survival Group | Lowest Survival Group |
| :--- | :--- | :--- |
| **Sex** | Female (**74.20%**) | Male (**18.89%**) |
| **Ticket Class** | 1st Class (**62.96%**) | 3rd Class (**24.24%**) |
| **Age Band** | Child 0–12 (**57.97%**) | Senior 60+ (**22.73%**) |
| **Travel Group** | Small Family 2–4 (**57.88%**) | Large Family 5+ (**16.13%**) |

## How to Run
1. Clone this repository and ensure `Titanic-Dataset.csv` is in the root directory.
2. Install dependencies: `pip install pandas numpy jupyter`
3. Open the notebook in JupyterLab (`jupyter lab`) and select **Kernel > Restart Kernel and Run All Cells**.
