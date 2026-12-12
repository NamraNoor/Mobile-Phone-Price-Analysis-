# Mobile Phone Price Analysis & Data Visualization

An exploratory study of mobile phone prices and specifications, with a focus on the relationships between hardware features, brands and price segments in a dataset priced in Pakistani rupees (PKR).

## Analysis

| Approach | Examples |
| --- | --- |
| Data preparation | Missing values, duplicates, categorical encoding and scaling |
| Univariate analysis | Price, storage, brand and battery distributions |
| Bivariate analysis | Price versus RAM, storage, camera capabilities and refresh rate |
| Multivariate analysis | Connectivity combinations, display features and price segments |

The notebook includes histograms, boxplots, scatter plots, violin plots, bar charts and correlation analysis.

## Notebook

[Open the mobile phone analysis notebook](Data%20Visualization%20Assignment%2001%20%281%29.ipynb)

## Reproduce the analysis

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter
jupyter notebook
```

The notebook expects `mobiles_prices_prediction.csv` in the working directory. This dataset is not currently included in the repository; obtain the original dataset before running all cells.

## Interpretation

This is exploratory analysis of the available sample. Brand frequencies describe the dataset, not independently verified market share. Relationships between specifications and price are descriptive rather than causal.

## Technologies

Python · Pandas · Matplotlib · Seaborn · SciPy · Scikit-learn

## Author

[Namra Noor](https://github.com/NamraNoor)
