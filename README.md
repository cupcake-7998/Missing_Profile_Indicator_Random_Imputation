# Missing Profile Indicator and Random Imputation

This project marks missing number values and tries filling them with random values taken from the training data. It uses made-up retail data for practice.

## What this project does

- Adds a flag to show which values were missing.
- Fills gaps using values seen in the training data.
- Keeps test data separate from training data.
- Checks the model on the test data.

## Project files

- `Missing_Profile_Indicator_Random_Imputation.ipynb` — steps, code, and results.
- `retail_customer_orders_practice.csv` — the practice data.
- `results.png` — model scores from the test data.
- `workflow_diagram.png` — a simple view of the project steps.

## Run it

1. Install Python.
2. Run `pip install -r requirements.txt`.
3. Open the notebook in Jupyter.
4. Run each cell from top to bottom. Keep the CSV beside the notebook.

## Test results

| MAE | RMSE | R-squared |
| ---: | ---: | ---: |
| 979.91 | 1,614.02 | 0.927 |

Lower MAE and RMSE are better. R-squared closer to 1 is better. These scores are examples from this practice data, not a promise of results on other data.

![Test results](results.png)

![Project workflow](workflow_diagram.png)
