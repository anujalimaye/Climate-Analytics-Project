# Energy & Climate Analytics — Natural Capital and GDP

An econometric study of how different forms of natural and produced capital relate to economic output (GDP) across countries from 1995 to 2020. The notebook replicates a published Natural Capital paper on 126 countries and extends it with a fossil/mineral split on a 76-country subsample.

## What the project does

Estimates the **output elasticities** of six inputs in a Cobb-Douglas production function:

| Variable | Meaning |
|---|---|
| `K` | Physical (produced) capital — machines, buildings, infrastructure |
| `L` | Human capital — value of skills, education, and labor |
| `F` | Fossil fuel capital — coal + oil + natural gas |
| `M` | Mineral resources — metals and minerals sub-index |
| `N` | Non-renewable natural capital (`N = F + M`) |
| `R` | Renewable natural capital — forests, agricultural land, fisheries, hydropower, etc. |

The notebook is organized into three parts:

- **Part A — Paper replication (126 countries):** uses `K, L, N, R`. Includes global OLS, panel fixed effects, trend, first differences, CRS-restricted model, TFP, and growth decomposition.
- **Part B — Split extension (76 countries):** uses `K, L, F, M, R` to separately estimate fossil-fuel and mineral elasticities. Includes a same-sample comparison against KLNR.
- **Part C — Save outputs:** writes the cleaned panel data and elasticity summaries to `outputs/`.

## Repository layout

```
energy-climate-analytics/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── KLNFMR_single_file_analysis.ipynb   ← the main analysis
├── data/
│   ├── GDP_266_countries.csv               ← supplementary World Bank GDP data
│   └── GDP_266_countries_metadata.csv
├── outputs/                                ← analysis results (CSV)
│   ├── klnr_126_panel_data.csv
│   ├── klfmr_76_split_panel_data.csv
│   ├── country_growth_summary_126_klnr.csv
│   ├── global_klnr_statistics_126.csv
│   ├── growth_decomposition_126_klnr.csv
│   └── elasticity_summary_126_vs_76.csv
└── docs/
    └── NaturalCapital_report.pdf           ← background / methodology report
```

## Setup

### 1. Clone the repo

```bash
git clone <repo-url>
cd energy-climate-analytics
```

### 2. Create a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate     # macOS / Linux
# .venv\Scripts\Activate.ps1   # Windows PowerShell
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Provide the source data files

> ⚠️ **Two source CSVs are required to re-run the notebook end-to-end and are NOT included in this repository:**
>
> - `data/NC_Data.csv` — World Bank Natural Capital (Changing Wealth of Nations) wide-format CSV
> - `data/GDP_Chained_2019_126Countries.csv` — World Bank chained-2019 GDP series for the 126 paper countries
>
> Place both files in the `data/` folder before running the notebook. Without them, the notebook will raise a clear `FileNotFoundError`.
>
> The supplementary `GDP_266_countries.csv` *is* included for context but is not the file the main notebook consumes.

### 5. Run the notebook

```bash
jupyter notebook notebooks/KLNFMR_single_file_analysis.ipynb
```

Then `Kernel → Restart & Run All`. The notebook must be run top-to-bottom because later cells depend on variables defined earlier (loading → cleaning → building log variables → regressions → TFP → growth decomposition).

## Methodology in plain English

We fit a Cobb-Douglas production function:

```
Y = A · K^α · L^β · N^γ · R^δ
```

After taking logs:

```
ln(Y) = c + α·ln(K) + β·ln(L) + γ·ln(N) + δ·ln(R)
```

The exponents (`α, β, γ, δ`) become regression coefficients that can be interpreted directly as **output elasticities** — a 1% increase in the input is associated with an α%, β%, … change in GDP, holding the other inputs constant.

### Why N, F, and M aren't all in one regression

Because `N = F + M` by construction, putting all three in the same regression would double-count information and produce **multicollinearity**. The notebook therefore runs two separate model families:

- Paper-style:  `Y ~ K + L + N + R`
- Decomposed:   `Y ~ K + L + F + M + R`

## Outputs

The `outputs/` folder contains the analysis results that are saved by the final notebook cell:

| File | Contents |
|---|---|
| `klnr_126_panel_data.csv` | Cleaned 126-country panel (1995–2020) used in Part A |
| `klfmr_76_split_panel_data.csv` | Cleaned 76-country panel used in Part B |
| `global_klnr_statistics_126.csv` | Summary statistics of the 126-country sample |
| `elasticity_summary_126_vs_76.csv` | Side-by-side comparison of paper and split-extension elasticities |
| `growth_decomposition_126_klnr.csv` | Per-country contribution of each input to GDP growth |
| `country_growth_summary_126_klnr.csv` | Per-country growth summary statistics |

## Background materials

- `docs/NaturalCapital_report.pdf` — companion report with the underlying methodology and references.
- **Video walkthrough:** *(link to be added — e.g. YouTube / Vimeo / Google Drive)*

## Tech stack

- Python 3.10+
- pandas, numpy — data wrangling
- statsmodels — OLS, panel fixed-effects regressions
- matplotlib — plots
- Jupyter — interactive notebook

## License

This project is shared for portfolio and educational purposes.
