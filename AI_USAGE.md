# AI Usage — Mini-Project #1

## Tools Used
I used **Gemini** as a coding and drafting assistant while working on **MiniProject_1**, covering both **Q1** (modeling and analyzing neural spike patterns) and **Q2** (`Q2_laptop_analysis.ipynb` on `laptop_price_dataset.csv`).

## What I Used AI For
* **Q1 (Neural Spike Patterns):** Structuring spike-train generation for regular, irregular, and bursting neurons over 5 seconds, planning raster and inter-spike interval (ISI) comparisons, and outlining temporal, statistical, edge-case, and multi-realization checks.
* **Q2 (Laptop Market EDA):** Inspecting dataset columns and values for Part B (`OS_clean` and `Storage type`), writing code (`numpy`, `pandas`, and `matplotlib` only, without `scipy`) refining Markdown sections for Parts A–E, and turning plots and summary stats into clear explanations of what each graph shows and what can be understood from it.

## Examples of Key Code and Suggestions
* **Q1:** Generating spike times for regular, irregular, and bursting firing regimes over 5 seconds, comparing spike timing and ISI distributions alongside firing rate and variability summaries, testing model behavior across checks and new realizations, and distinguishing firing patterns from observed activity.
* **Q2:** Standardizing `OpSys` into `OS_clean` and extracting `Storage type` (`Hybrid`, `SSD`, `HDD`, `Flash Storage`) from `Memory` (including combined `SSD + HDD` / `Hybrid` strings), plotting univariate distributions of `RAM (GB)` and `Price (Euro)` before examining their relationship using Spearman rank correlation ($\rho$) via ranks without `scipy`, and running a before-vs.-after sensitivity check on high-price IQR outliers (> €2,827.75).

## How I Verified the Results
* Ran the notebooks from start to finish in a clean environment, inspected the generated figures and tables, and checked that the code reflected the intended modeling and analytical assumptions rather than merely running without errors.
* In Q2, checked row counts, missing values, cross-tabulations, `value_counts()`, and summary statistics directly against `laptop_price_dataset.csv`.

## Where I Questioned, Changed, or Tested Things
* **Q2 — Questioning repeats and file checks:** Pushed back when earlier suggestions felt generic or repeated outputs across cells, leading to cleaner separation between data loading and Part A/B checks grounded in the actual dataset.
* **Q2 — Challenging statistical choices and libraries:** Asked why Spearman rank correlation fits better than Pearson for discrete RAM tiers and skewed prices, insisted on using `numpy`/`pandas`/`matplotlib` without `scipy`, and focused Q1 correlation reporting on Spearman ($\rho$).
* **Q2 — Pushing back on errors and complexity:** Hit a `TypeError` on `labels=` in `ax.boxplot()` during notebook execution (requiring `tick_labels=` for the active `matplotlib` version), and pushed back when explanations or Part D felt too complicated or overly academic—asking for simpler, natural wording, clear "what the graph shows / what we can understand from it" takeaways, and a simpler Part D before-vs.-after comparison.