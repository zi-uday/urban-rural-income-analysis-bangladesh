# Urban vs. Rural Household Income in Bangladesh

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-analysis-150458?logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-t--test-8CAAE6?logo=scipy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?logo=jupyter&logoColor=white)

**CSE303 (Statistics for Data Science) mini project · Group 05 · East West University · Spring 2026**

A statistical comparison of household income between urban areas (Dhaka, Chattogram, Khulna,
Rajshahi, Sylhet, Gazipur) and rural districts (Kurigram, Sunamganj, Gaibandha, Bhola, Netrakona,
Nilphamari) across **10,000 records**, covering descriptive statistics, distributions,
correlation, sampling and a two-sample t-test.

> The dataset is **simulated** in the notebook (fixed random seed 42) from normal distributions:
> urban income ~ N(55,000, 18,000²) BDT and rural income ~ N(22,000, 9,000²) BDT, clipped to
> 5,000–500,000 BDT. It illustrates the statistical methods; it is not survey data.

## Key findings

| Measure | Urban | Rural |
|---|---:|---:|
| Records | 4,582 | 5,418 |
| Mean income (BDT) | **55,140.88** | **22,193.05** |

- Overall: mean 37,290 BDT, median 30,838 BDT, standard deviation 21,402 BDT. The mean is above the
  median, so the distribution is right-skewed.
- Correlation between income and area (urban = 1): **r ≈ 0.77**.
- Two-sample t-test: **t = 119.56, p < 0.001**, so the null hypothesis of equal means is rejected.
  Urban income is significantly higher than rural income.

| Income distribution | Urban vs. rural |
|---|---|
| ![Income distribution](figures/income_distribution.png) | ![Box plot](figures/urban_vs_rural_boxplot.png) |
| ![Urban distribution](figures/urban_income_distribution.png) | ![Rural distribution](figures/rural_income_distribution.png) |

## Analysis steps

1. **Dataset creation** — 10,000 rows with `Area`, `Place` and `Income` (saved as
   [`data/income_dataset.csv`](data/income_dataset.csv))
2. **Quick overview** — head, data types, missing values
3. **Frequency analysis** — area and place counts, income histogram
4. **Distribution analysis** — overall, urban and rural histograms
5. **Relationship analysis** — mean income by area, box plot
6. **Correlation** — income vs. encoded area, heatmap
7. **Statistical measures** — mean, median, standard deviation, range, quartiles
8. **Sampling** — 10 % simple random sample
9. **Hypothesis testing** — independent two-sample t-test (α = 0.05)

## Getting started

```bash
git clone https://github.com/zi-uday/urban-rural-income-analysis-bangladesh.git
cd urban-rural-income-analysis-bangladesh
pip install -r requirements.txt
jupyter notebook urban_rural_income_analysis.ipynb
```

The notebook also runs as-is in Google Colab.

## Project structure

```
urban-rural-income-analysis-bangladesh/
├── urban_rural_income_analysis.ipynb   full analysis with saved outputs
├── data/income_dataset.csv             the 10,000-row dataset the notebook generates
├── figures/                            exported charts
├── report/Group-5_Report.docx          project report
└── requirements.txt
```

## Team — Group 05

| Name | ID |
|---|---|
| Zahidul Islam Uday | 2023-2-60-007 |
| Jannatul Afnan Afrin | 2023-2-60-008 |
| Chayan Das | 2023-2-60-167 |

Supervised by **Dr. Nafis Sadeq**, Assistant Professor, Department of Computer Science and
Engineering, East West University.
