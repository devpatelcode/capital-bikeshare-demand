# Predicting hourly bike-share demand in Washington, D.C.

[Read the final report](bike-share-project-report.pdf) · [Open the notebook](bike-demand.ipynb)

I compared ridge regression and random forest with a simple average for the same hour and day type. The average came closest on the final three months of Capital Bikeshare data.

## Run the notebook

From the repository folder, run these commands with Python 3.8.20:

```sh
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter notebook bike-demand.ipynb
```

On Windows, activate the environment with `.venv\Scripts\activate`. In Jupyter, restart the Python kernel and run all cells in order.

The notebook saves three charts and two prediction files in the same folder. To check your run, look for 2,168 rows in `test-predictions.csv`. The mean absolute error should be 79.95 rentals per hour for the historical average, 88.92 for ridge, and 81.41 for the forest.

## Data

Fanaee-T, Hadi. *Bike Sharing*. UCI Machine Learning Repository, 2013. https://doi.org/10.24432/C5W894. Redistributed in the original archive under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
