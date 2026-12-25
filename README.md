# Concrete Strength Experiment Analysis

Python analysis of 1,030 concrete lab tests, looking at what is linked to strong concrete and which mixes are strong while using less cement.

## Key findings
- **Cement** has the strongest link with 28-day strength (correlation 0.66). **Water** has the strongest negative link (-0.38).
- The same 115 mixes were about **51% stronger** at 28 days than at 7 days.
- Lower-water mixes were **7.6 MPa stronger** on average (Welch's t-test, p < 0.001, 95% CI 4.9 to 10.2).
- **14 strong tests** (top 25% for strength) used less cement than average, **19% less** on average. All of them used slag or fly ash.

![Correlation of each ingredient with strength](images/correlation.png)

![Water against strength](images/water_vs_strength.png)

## Files
| File | Contents |
|---|---|
| `concrete_analysis.ipynb` | Full analysis with code, outputs and explanations |
| `Concrete_Analysis_Report.pdf` | The same analysis as a readable report |
| `data/` | Original dataset and its description |

## Run it
```
pip install -r requirements.txt
```
Then open `concrete_analysis.ipynb` in VS Code or Jupyter and run all cells.

## Tools
Python, pandas, matplotlib, seaborn, SciPy

## Limitations
The results show links, not proof of cause, because ingredients change together. Some mixes are very similar, so the tests are not fully independent. The data has no cost or CO2 figures.

## Data source
Yeh, I-Cheng. *Concrete Compressive Strength*. UCI Machine Learning Repository. https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
