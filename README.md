# Google Play Store Apps: EDA & Feature Engineering

**Author:** `<Your Name>` | **USN:** `<USN>` | **Section:** `<SECTION>`

This project runs exploratory data analysis and feature engineering on **10,841 Google Play Store app listings**:
it profiles and cleans the raw CSV, analyses what drives an app's reach (installs) and quality (rating), and builds
20 validated, leakage-audited features. All of the work is in one reproducible notebook.

## Dataset

| | |
|---|---|
| **Name** | Google Play Store Apps (scraped August 2018) |
| **Source** | https://raw.githubusercontent.com/krishnaik06/playstore-Dataset/main/googleplaystore.csv (from the assignment's dataset list; originally published on Kaggle as *"Google Play Store Apps"* by Lavanya Gupta) |
| **Size** | 10,841 rows x 13 columns, 1.36 MB on disk |
| **Domain** | Mobile app marketplace / product analytics |

Each row is one app listing: `App`, `Category`, `Rating` (1 to 5), `Reviews`, `Size`, `Installs` (a bracket such as
`10,000+`), `Type` (Free/Paid), `Price`, `Content Rating`, `Genres`, `Last Updated`, `Current Ver`, `Android Ver`.
The full attribute dictionary is in section 1.2 of the notebook.

## Objectives
1. Load and inspect the data (dimensions, types, memory).
2. Find and fix data-quality problems: missing values, duplicates, wrong types, inconsistent labels, invalid records, outliers.
3. Run univariate, bivariate and multivariate EDA, with statistical tests, and document at least 10 insights.
4. Engineer at least 10 meaningful features, validate them, and audit them for data leakage.
5. Document the findings and export the processed dataset.

## Repository structure
```
├── EDA_Feature_Engineering.ipynb      # all code, outputs and explanations (Tasks 1-5)
├── data/
│   ├── googleplaystore.csv            # original dataset (unchanged)
│   └── googleplaystore_processed.csv  # cleaned data + 20 engineered features (9,659 x 33)
├── figures/                           # the 16 charts produced by the notebook
├── requirements.txt
└── README.md
```

## How to run
```bash
pip install -r requirements.txt
jupyter notebook EDA_Feature_Engineering.ipynb      # then: Kernel -> Restart & Run All
```
* The notebook reads the CSV **directly from the source URL**. If there is no internet connection, it falls back to `data/googleplaystore.csv`.
* Running it regenerates `data/googleplaystore_processed.csv` and everything in `figures/`.
* Tested with Python 3.13 on pandas 2.2.3 and pandas 3.0 (both produce an identical processed CSV), seaborn 0.13 and scipy 1.18.
  It also runs on Google Colab: upload the notebook and run all cells.

## Methodology

### Data cleaning (Task 2)
| Issue found | Evidence | Action |
|---|---|---|
| Column-shifted corrupted record | Row 10472: `Category = "1.9"`, `Rating = 19.0`, `Reviews = "3.0M"` | Dropped (Category & Genres unrecoverable) |
| Numbers stored as text | `"10,000+"`, `"$4.99"`, `"19M"` / `"201k"`, `"January 7, 2018"` | Converted to int / float (MB) / datetime |
| Disguised missing values | `Varies with device` in 1,695 sizes and 1,362 Android versions | Set to NaN and kept as flag features |
| Rating missing (13.6%) | **Missing not at random**: 100% missing at 0 reviews, 0.1% above 1K reviews | Not imputed; `rating_missing` flag added |
| 483 exact duplicates and 698 repeat snapshots | Same app scraped at different times; 34% of rows for 10M+ apps were repeats | Kept the latest (max-review) row per app |
| Inconsistent label | `Music & Audio` (1 app) vs `Music` (22 apps) | Standardised to `Music` |
| Apparent invalid rows | 11 apps with reviews > installs | Kept: valid once checked against the next install bracket |
| Outliers | 1,981 installs / 1,659 reviews flagged by IQR on the raw scale, 0 on the log scale; $400 "I am rich" apps | Kept (real values); handled with log transforms and price bins |

**Result:** 10,841 x 13 changes to 9,659 x 13 (one row per app), and then to 9,659 x 33 after feature engineering.

### EDA (Task 3)
The EDA covers descriptive statistics, distributions, category and price comparisons, correlation heatmaps (Spearman,
which is robust to the skew), and a category x popularity heatmap. Statistical tests: Mann-Whitney U (free vs paid rating), Kruskal-Wallis
(rating across categories) and Spearman correlations.

## Key findings
1. **Ratings are high and compressed.** Median 4.3, and 77% of apps rate 4.0 or above, so a 4.0 rating is below average.
2. **Reach follows a power law.** The median app has 100K+ installs, while 20 apps have 1B+. Mean reviews (216,804) are about 220x the median (969).
3. **Reviews almost copy installs** (Spearman rho = 0.97), so they are redundant and would leak into any popularity target.
4. **Popularity barely predicts rating overall (rho = 0.03), but it does within categories.** 10M+ apps out-rate <100K apps
   in 11 of 11 large categories (for example HEALTH_AND_FITNESS 3.89 to 4.46).
5. **Ratings of small apps are noise-prone.** Rating std is 0.80 for <10K-install apps vs 0.20 for 100M+, and 99.7% of
   apps rated exactly 1.0 or 5.0 have fewer than 10K installs.
6. **Paid apps rate a little higher but reach 100x fewer users.** Median rating 4.4 vs 4.3 (p = 8e-11); median installs 1K vs 100K.
7. **Maintenance matters.** Recently updated apps rate higher (rho = 0.18) and have more installs (rho = 0.33).
8. **Category sets the reach ceiling.** Median installs range from 1K (BUSINESS, MEDICAL, EVENTS) to 1M (GAME, VIDEO_PLAYERS, ...), a 1,000x spread.
9. **Bigger apps reach more people.** Median size is 8 MB for <10K-install apps and 50 MB for 100M+ apps. Apps whose size "varies with device" have a median of 5M installs vs 50K for the rest.
10. **Monetisation share by category (MEDICAL and PERSONALIZATION are about 21% paid) is unrelated to rating** (rho = 0.03 across categories).

The notebook lists 13 observations, each tied to the output that supports it (section 3.5).

| | |
|---|---|
| ![Rating by category and popularity](figures/14_rating_category_x_installs.png) | ![Feature signal](figures/15_feature_signal.png) |
| ![Rating by popularity and type](figures/10_rating_by_popularity_and_type.png) | ![Correlation heatmap](figures/12_correlation_heatmap.png) |

## Engineered features (Task 4)
| # | Feature | Type | Logic | Why it is useful |
|---|---|---|---|---|
| 1 | `update_year` | date | year of last update | Age group of the app |
| 2 | `days_since_update` | date | snapshot date (2018-08-08) minus last update | Maintenance signal: rho = -0.18 with rating |
| 3 | `update_recency` | binning | <=1 month / 1-6 months / 6-12 months / 1-2 years / >2 years | Readable groups with a non-linear effect |
| 4 | `updated_on_weekend` | date | update released on Saturday or Sunday | Weekend-updated apps have 10x lower median installs (hobby developers) |
| 5 | `log_installs` | math | log10(installs + 1) | Removes the power-law skew |
| 6 | `log_reviews` | math | log10(reviews + 1) | Same reason |
| 7 | `reviews_per_install` | ratio | reviews / installs | **Engagement: the strongest rating signal (rho = 0.38)** |
| 8 | `est_min_revenue_usd` | domain | price x installs | Lower bound on paid-download revenue |
| 9 | `is_paid` | encoding | binary encoding of Type | Model-ready |
| 10 | `price_tier` | binning | Free / <=$0.99 / $1-4.99 / $5-19.99 / >=$20 | Price points behave as groups; isolates the novelty apps |
| 11 | `primary_genre` | categorical | first genre token | Clean single-label genre (47 values) |
| 12 | `n_genres` | categorical | 1 or 2 genres | Separates apps tagged with two genres (for example kids' games) |
| 13 | `min_age` | ordinal encoding | Everyone=0 ... Adults 18+=18 | Keeps the order of content ratings in one column |
| 14 | `installs_tier` | binning | Niche / Emerging / Popular / Blockbuster | Ready classification target (balanced classes) |
| 15 | `min_android` | domain | parsed minimum Android version | Device-compatibility reach |
| 16 | `android_varies` | flag | Android version "Varies with device" | Marks big-publisher apps (rho = 0.30 with installs) |
| 17 | `size_varies` | flag | size "Varies with device" | Keeps information lost to NaN; 100x higher median installs |
| 18 | `category_app_count` | aggregation | number of apps in the category | Competition / frequency encoding |
| 19 | `installs_vs_category` | aggregation | log_installs minus the category median | Popularity relative to peers |
| 20 | `rating_missing` | flag | rating is NaN | Missing-not-at-random indicator |

**Validation:** dtype, missing-value and range report, 12 assertion checks, and Spearman signal against rating and installs.
**Reported honestly:** `category_app_count` and `min_age` carry almost no monotonic signal, and `installs_vs_category`
is highly correlated with `log_installs` (rho = 0.90).
**Leakage:** no feature uses `rating` except the `rating_missing` row filter. Features derived from installs or reviews are
flagged as unsafe if installs is the target. Category aggregates must be refitted on the training split before modelling
(full audit table in section 4.8).

## Assumptions and limitations
* The snapshot date is assumed to be the latest `Last Updated` value (2018-08-08). The data is from 2018, so absolute numbers are out of date.
* `Installs` is a bracket lower bound, so `reviews_per_install` and `est_min_revenue_usd` are approximations. The revenue
  estimate ignores refunds, in-app purchases and ads ("I am rich" scores an implausible $40M).
* De-duplication keeps one category per app (85 apps were listed in two categories).
* Correlations are not causal (for example, publisher size can drive both recency and rating).
