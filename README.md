# Uncertainty Quantification for Lithium-Ion Battery SoH Estimation under Distribution Shift

MSc Data Science, AI and Digital Business Management — Module M598, Gisma University of Applied Sciences
Sandeep Jadhav

This repository contains the full analysis pipeline for my MSc dissertation. One notebook,
`SoH_Thesis_Final_Pipeline.ipynb`, goes from the prepared data files to every table and figure in Chapter 5:

- **Part A – Feature analysis** of the seven charge-only features.
- **Part B – Experiments** testing seven hypotheses on accuracy (H1, H7), prediction-interval coverage (H2, H3)
  and coverage under distribution shift (H4, H5, H6).

The notebook is saved with its outputs, so it can be read without running it.

## Research questions

1. How accurately can machine-learning models estimate SoH from charge-phase features alone on cells they have never seen?
2. Do prediction intervals reach their nominal coverage on unseen cells, and which method does this best?
3. Does interval calibration survive a change in operating conditions, when is a coverage figure under shift meaningful, and what causes coverage to fail?

## Data

The data is **not included** in this repository. Download it from the original sources:

| Dataset | Download | Reference |
|---|---|---|
| NASA PCoE Battery Data Set | [PCoE Data Set Repository (item 5)](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/) · [direct zip](https://phm-datasets.s3.amazonaws.com/NASA/5.+Battery+Data+Set.zip) | Saha & Goebel (2007) |
| NASA Randomized Battery Usage | [NASA Open Data Portal](https://data.nasa.gov/dataset/randomized-battery-usage-1-random-walk) (series "Randomized Battery Usage 1, 2, 3 …") | Bole, Kulkarni & Daigle (2014) |
| MIT–Stanford–Toyota | [data.matr.io/1](https://data.matr.io/1/) | Severson et al. (2019), *Nature Energy* 4, 383–391 |
| CALCE CS2 / CX2 | [CALCE Battery Data](https://calce.umd.edu/data) | He et al. (2011); Xing et al. (2013); Williard et al. (2013) |

The raw `.mat` / `.xlsx` files were converted into one CSV per dataset (one row = one reference charge cycle)
with my conversion scripts. The notebook expects these four files:

```
nasa_all_cells.csv
nasa_randomized_all_cells.csv
mit_all_cells.csv
calce_all_cells.csv
```

## How to run

```bash
pip install -r requirements.txt
```

1. Open `SoH_Thesis_Final_Pipeline.ipynb` in Jupyter or VS Code.
2. In **Section 1.1**, paste the path of each CSV (or put them in a `data/` folder next to the notebook).
3. Run all cells. A full run takes about 20–25 minutes; set `RUN_HEAVY = False` in Section 1.2 for a faster run.

All tables (CSV) and figures (PNG) are written to `results/`.

## Main findings

- Split conformal intervals reach nominal coverage on unseen cells when nothing shifts.
- Under operating-condition shift, four of five experiments have negative target R², so their coverage
  figures do not describe calibration; in the one interpretable case, coverage held.
- What breaks the intervals is training data that does not cover the SoH range of the test cells — shown in a
  controlled experiment on four datasets.
- Random cycle-level splitting inflates Random Forest accuracy 2.5× on NASA PCoE.
