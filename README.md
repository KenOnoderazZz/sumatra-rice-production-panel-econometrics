# Rice Production Panel Econometrics — Sumatra Provinces (2010–2020)

> **Course:** Introduction to Econometrics · Institut Teknologi Sepuluh Nopember (ITS)  
> **Year:** 2025

[
[
[
[

***

## Research Question

> *Do rice prices, harvested area, and weather conditions (rainfall, humidity, temperature) significantly affect rice production **within** Sumatran provinces over time?*

***

## Key Result

Under the **Fixed Effects model** — selected by the Hausman test (χ²(6) = 23.08, p = 0.0008) — **rainfall is the only statistically significant driver** of within-province rice production.

| Variable | Coefficient (tons) | Std. Error | P-Value | Significant? |
|---|---|---|---|---|
| Price (Rp/kg) | 35.62 | 31.16 | 0.257 | ❌ No |
| Harvested Area (ha) | 1.59 | 1.05 | 0.132 | ❌ No |
| **Rainfall (mm)** | **187.87** | **79.25** | **0.020** | **✅ Yes** |
| Humidity (%) | −7,532.35 | 11,313.63 | 0.508 | ❌ No |
| Temperature (°C) | 42,489.25 | 104,230.41 | 0.685 | ❌ No |

**Interpretation:** A 1 mm increase in annual rainfall within a province is associated with approximately **188 additional tons** of rice production, holding province fixed effects constant.

***

## Dataset

| Variable | Description | Unit | Source |
|---|---|---|---|
| `production` | Annual rice production by province | Tons | Kaggle |
| `price` | Annual average producer price | Rp/kg | BPS Indonesia |
| `harvested_area` | Total area harvested for rice | Hectares | Kaggle |
| `rainfall` | Annual average precipitation | mm | Kaggle |
| `humidity` | Annual average relative humidity | % | Kaggle |
| `temperature` | Annual average temperature | °C | Kaggle |

- **Provinces:** Aceh, Sumatera Utara, Sumatera Barat, Riau, Jambi, Sumatera Selatan, Bengkulu, Lampung
- **Period:** 2010–2020 (11 years × 8 provinces = **88 observations**, balanced panel)
- **Data file:** `data/econometrics_data.xlsx`

***

## Analytical Flow

```
1. Data Loading & Inspection   →  understand raw structure, column names, types
2. Data Cleaning               →  rename columns, check missing values & duplicates, sort panel
3. Exploratory Data Analysis   →  descriptive stats, time trends, boxplots, correlation heatmap
4. Pre-Modelling Checks        →  normality (skewness = 0.311), multicollinearity (all VIF < 1.4)
5. Model Estimation            →  Pooled OLS → Demeaned OLS → Random Effects → Fixed Effects
6. Model Selection             →  Hausman Test (χ²=23.08, p=0.0008 → FE preferred)
7. Interpretation              →  coefficient analysis and economic intuition
8. Conclusion                  →  policy implications for water management
```

***

## Model Comparison

| Model | R² | Price Sig. | Harvested Area Sig. | Rainfall Sig. | Valid? |
|---|---|---|---|---|---|
| Pooled OLS | 0.829 (overall) | ✅ Yes | ✅ Yes | ❌ No | ❌ Biased — ignores province heterogeneity |
| Random Effects | 0.700 (overall), **−0.105 (within)** | ✅ Yes | ✅ Yes | ❌ No | ❌ Rejected by Hausman test |
| Demeaned OLS | 0.131 (within) | ❌ No | ❌ No | ✅ Yes | ✅ Conceptual FE benchmark |
| **Fixed Effects** | **0.131 (within)** | ❌ No | ❌ No | ✅ Yes | **✅ Preferred model** |

> **Why does Pooled OLS show high R²?** Its R²(between) = 0.984 — nearly all cross-province production variation is explained by price and harvested area acting as **province-size proxies**, not causal variables. The FE model strips this out.

> **Why is RE R²(within) negative?** The RE estimator pulls coefficient estimates toward the between-province structure. This means it actually fits *worse* within provinces than a simple mean — direct evidence that RE assumptions are violated.

***

## Multicollinearity Check (VIF)

| Variable | VIF |
|---|---|
| Price | 1.296 |
| Harvested Area | 1.101 |
| Rainfall | 1.300 |
| Humidity | 1.074 |
| Temperature | 1.391 |

All VIFs well below 5 — no multicollinearity concerns.

***

## Hausman Test

The Hausman test formally determines whether province-specific effects are correlated with regressors. If yes, Random Effects is inconsistent and Fixed Effects is required.

| Statistic | Value |
|---|---|
| χ² | 23.081 |
| Degrees of Freedom | 6 |
| p-value | 0.000770 |
| Decision | **Reject H₀ → Fixed Effects preferred** |

***

## How to Run

### Requirements

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels linearmodels openpyxl jupyter
```

### Run the notebook

```bash
git clone https://github.com/YOUR_USERNAME/rice-production-panel-econometrics
cd rice-production-panel-econometrics
jupyter notebook econometrics_panel_analysis.ipynb
```

> **Note:** The data file must be at `data/econometrics_data.xlsx`. The notebook cell for data loading reads from this path. Update the path in **Section 2** if your file is located elsewhere.

***

## Repository Structure

```
rice-production-panel-econometrics/
├── README.md
├── econometrics_panel_analysis.ipynb   ← Main analysis notebook
├── data/
│   └── econometrics_data.xlsx          ← Raw panel dataset (88 obs)
├── report/
│   └── econometrics_report.pdf         ← Full written report
└── figures/
    ├── fig1_correlation.png            ← Correlation heatmap
    ├── fig2_trends.png                 ← Production trends by province
    ├── fig3_boxplot.png                ← Production distribution boxplot
    ├── fig4_distribution.png           ← Normality check (histogram + Q-Q)
    └── fig5_fe_coefficients.png        ← Fixed Effects coefficient plot
```

***

## Team

| Name | Student ID |
|---|---|
| Razaki Andyatama Ken Onodera | 5003231098 |
| Fathi Akbar Firmansyah | 5003231097 |
| Jeremy Filippo Gabriel Givary | 5003201183 |
| Joanne Clarisse P. Jarena | 5999242040 |

**Institut Teknologi Sepuluh Nopember (ITS) · Surabaya · 2025**

***

## References

- Gujarati, D.N. & Porter, D.C. (2009). *Basic Econometrics* (5th ed.). McGraw-Hill.
- Ardika Satria (2020). [Dataset Tanaman Padi Sumatera](https://www.kaggle.com/datasets/ardikasatria/datasettanamanpadisumatera). Kaggle.
- BPS Statistics Indonesia (2010–2020). [Agriculture Production Statistics](https://www.bps.go.id).
- Lobell et al. (2011). Climate Trends and Global Crop Production Since 1980. *Science*, 333(6042).
- Naylor et al. (2007). Assessing the risks of climate variability for Indonesian rice agriculture. *PNAS*, 104(19).
