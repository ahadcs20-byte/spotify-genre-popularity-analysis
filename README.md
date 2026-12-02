# Spotify Genre Popularity Analysis (R)

**A statistical analysis of how track popularity differs across 114 genre labels, with validated data, clustered robust inference and multiple-comparison correction.**

The dataset has a structural catch: the same track can appear under several genres, so the rows are not independent. A naive analysis would treat them as independent and report overly confident results. This project detects that problem, adjusts the inference for it, and exports reproducible reports.

> **Project context:** Individual Objective 1 contribution to a university Programming for Data Analytics (PDFA) group project. This repository documents my analysis work and does not claim the whole group assignment was done individually.

## Highlights

| What it demonstrates | How |
|---|---|
| **Data validation before analysis** | The script checks required columns, missing values, numeric types and duplicate track-genre pairs, and stops if they fail |
| **Spotting a hidden data problem** | 17.49% of track IDs appear under multiple genres, so rows are not independent |
| **Correct statistical handling** | HC1 cluster-robust covariance by `track_id` (`sandwich::vcovCL()`) |
| **Multiple-comparison control** | 6,441 pairwise tests with Holm-adjusted p-values and Bonferroni simultaneous confidence intervals |
| **Numerical care** | Tiny p-values are calculated in log form so they do not underflow to a false zero |
| **Reproducible output** | One script produces every CSV and chart |
| **Honest interpretation** | Results are stated as associations, with limitations listed |

## Results at a glance

| Measure | Result |
|---|---:|
| Track-genre rows analysed | 111,361 |
| Unique track IDs | 88,835 |
| Genre labels | 114 |
| Track IDs assigned to multiple genres | 15,536 (17.49%) |
| Maximum genre labels for one track ID | 9 |
| Genre-only model R² | 0.2579 |
| Overall clustered Wald test | 166,278.23 (113 df), *p* < 0.001 |
| Pairwise genre comparisons | 6,441 |
| Significant after Holm adjustment | 5,326 (about 82.7%) |
| Highest mean popularity | `pop-film` at 59.26 |
| Lowest mean popularity | `iranian` at 2.22 |

These come from the successful local run of `analysis/03_obj1_genre_ahad.R`. A p-value shown as `< 0.001` is a reporting threshold, not a claim that the probability is exactly zero.

## 1. Questions explored

- How is the dataset distributed across genre labels?
- Which genres have the highest and lowest average popularity?
- How do popularity distributions compare between high-mean and low-mean genres?
- Is there an overall difference in mean popularity across genres?
- Which genre pairs differ most, and which differences survive multiple-comparison adjustment?

## 2. How it works

```mermaid
flowchart TD
    A[CSV: track_id, track_genre, popularity] --> B[Validate input]
    B --> C[Per-genre descriptive statistics]
    B --> D[Check track reuse across genres]
    C --> E[Charts: top/bottom 10, boxplots, Q-Q plots]
    D --> F[Fit linear model: popularity ~ track_genre]
    F --> G[Cluster-robust covariance by track_id]
    G --> H[Overall Wald test]
    G --> I[6,441 pairwise contrasts]
    I --> J[Holm adjustment + Bonferroni confidence intervals]
    E --> K[CSV and PNG outputs]
    H --> K
    J --> K
```

### Step by step, in plain words

1. **Validate the input.** The script checks that the three required columns exist, that nothing is missing, that popularity is numeric, and that no track-genre pair is duplicated. Bad data is caught before any statistics run.
2. **Describe each genre.** For every genre it calculates the row count, mean, median, standard deviation and quartiles. This gives a first picture of which genres are popular and how spread out they are.
3. **Check for repeated tracks.** It counts unique track IDs and how many appear under more than one genre. This is how the independence problem is discovered: 15,536 IDs repeat, and one appears under nine genres.
4. **Visualise.** It draws the ten highest and lowest mean genres, boxplots for five high-mean and five low-mean genres, and Q-Q plots for four selected genres.
5. **Fit a linear model.** `popularity ~ track_genre` estimates each genre's mean popularity. R² is about 0.26, so genre label alone explains roughly a quarter of the variation in this sample.
6. **Correct the uncertainty.** Because one track can appear in several genres, the covariance matrix is clustered by `track_id`. Standard errors then reflect that repeated rows from the same track are related, and the overall Wald test checks whether all genre means could be equal.
7. **Compare every pair of genres.** With 114 genres there are 6,441 pairwise comparisons. Testing that many at the 5% level would produce many false positives by chance, so the p-values are Holm-adjusted and confidence intervals use a Bonferroni correction. After that, 5,326 comparisons remain significant.

### Why cluster by `track_id`?

If the same track contributes rows to several genres, treating every row as independent understates uncertainty. Clustering adjusts the covariance estimate for dependence within a track. It does not make genre labels mutually exclusive and does not remove every possible source of bias.

### Why log-scale p-values?

Some tail probabilities are so small that ordinary floating-point numbers round them to exactly 0. The script computes them in log form and applies the Holm adjustment in log space. The CSVs include readable fields (for example `< 0.001`) next to the log fields. A zero in a convenience numeric column is a computer limit, not a true zero probability.

## 3. Findings and interpretation

- `pop-film` has the highest observed mean popularity (59.26) and `iranian` the lowest (2.22).
- Genre alone gives R² of about 0.2579. This is an in-sample statistic, not a measure of performance on unseen data.
- The clustered Wald test gives *p* < 0.001, which is evidence that not all genre means are equal under this model.
- 5,326 of 6,441 pairwise comparisons remain significant after Holm adjustment.

These are **associations** within this dataset. They do not show that a genre causes a track to be more or less popular.

## 4. Visualisations

### Mean popularity: top and bottom ten genres

![Top and bottom ten genres](outputs/obj1_top_bottom_genres.png)

### Popularity distributions: selected high- and low-mean genres

![Selected genre boxplots](outputs/obj1_selected_genre_boxplots.png)

### Q-Q plots: selected genre distributions

![Q-Q plots for selected genres](outputs/obj1_genre_qq_plots.png)

These plots show raw popularity distributions for `pop-film`, `k-pop`, `pop` and `latin`. They are exploratory checks, not Q-Q plots of the fitted model's residuals.

## 5. Dataset

The analysis reads `data/obj1_genre_popularity.csv` with three required columns:

| Column | Meaning |
|---|---|
| `track_id` | Track identifier, used to detect repeated tracks and to cluster the covariance |
| `track_genre` | Genre label for the row |
| `popularity` | Integer popularity score, 0 to 100 |

**Data provenance and licence:** The original source, publisher and redistribution licence were not included with the project materials. Verify and record them before publishing the raw CSV. If redistribution is not allowed, leave the CSV out of GitHub and explain where to obtain it.

## 6. Run the analysis

### Step 1: Install R

- **Windows:** download R from **https://cran.r-project.org**, choose *Download R for Windows*, then *base*, and run the installer, clicking **Next** through each screen.
- **macOS:** download the `.pkg` for your Mac from **https://cran.r-project.org**, open it and click **Continue** until it finishes.
- **Linux:**
  - Ubuntu/Debian: `sudo apt update && sudo apt install -y r-base`
  - Fedora: `sudo dnf install -y R`
  - Arch/CachyOS: `sudo pacman -S --needed r`

Check it worked by opening a terminal (or Command Prompt) and running `R --version`. You should see a version number.

### Step 2: Get the project and open a terminal inside it

```bash
git clone <your-repository-url>
cd PDFA_R_Analytics
```

Make sure `data/obj1_genre_popularity.csv` exists in this folder.

### Step 3: Install the required package (once)

```bash
Rscript -e 'install.packages("sandwich", repos="https://cloud.r-project.org")'
```

### Step 4: Run the script from the project folder

```bash
Rscript analysis/03_obj1_genre_ahad.R
```

Or, inside an R session started from the project folder:

```r
source("analysis/03_obj1_genre_ahad.R")
```

The script reads from `data/` and creates (or overwrites) the reports in `outputs/`.

**Common problems**

| Problem | Fix |
|---|---|
| `Rscript` not found | Close and reopen the terminal, or reinstall R and tick the option to add it to PATH (Windows) |
| "cannot open file data/..." | You are in the wrong folder. `cd` into the project root |
| "there is no package called sandwich" | Repeat Step 3 |

## 7. Generated outputs

| File | Contents |
|---|---|
| `obj1_genre_summary.csv` | Per-genre sample sizes and descriptive statistics |
| `obj1_track_structure.csv` | Track reuse across genre labels |
| `obj1_top_bottom_genres.png` | Mean popularity for the top and bottom ten genres |
| `obj1_selected_genre_boxplots.png` | Popularity distributions for selected genres |
| `obj1_genre_qq_plots.png` | Q-Q plots for four selected genres |
| `obj1_overall_genre_test.csv` | Overall clustered Wald test and p-value fields |
| `obj1_pairwise_genre_comparisons.csv` | All pairwise contrasts, p-values, Holm adjustments and confidence intervals |
| `obj1_largest_genre_differences.csv` | Ten largest absolute estimated genre differences |
| `obj1_key_results.csv` | Compact summary of key results |

## 8. Limitations

- **Observational data:** shows differences and associations, not causal effects.
- **Overlapping genre membership:** clustering accounts for repeated track IDs in inference, but genre groups still overlap.
- **Limited predictors:** the model includes genre only. Artist, release date, track features, promotion and playlist exposure are not adjusted for.
- **Score characteristics:** popularity is bounded and discrete, and the Q-Q plots alone do not establish that a linear model is appropriate.
- **No out-of-sample evaluation:** R² is in-sample, with no holdout set.
- **Data provenance:** the source and reuse licence still need verification.

## 9. Roadmap

- [ ] Add a model with more predictors (for example track features) and compare it against the genre-only model
- [ ] Add a holdout evaluation to report out-of-sample performance
- [ ] Add residual diagnostics for the fitted model
- [ ] Add an automated check that the script reproduces the key results table
- [ ] Reproduce the pipeline in Python with SQL aggregation
- [ ] Verify and document the dataset source and licence

## 10. My contribution

I wrote most of the R analysis for this Objective 1 component: input checks, descriptive summaries, visualisations, the genre-level linear model, track-clustered robust inference, pairwise comparisons, Holm adjustment and export of results. I can explain the repeated-track issue, the statistical workflow and the limits of the findings.

---

Part of university coursework in Programming for Data Analytics.
