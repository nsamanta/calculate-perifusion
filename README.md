# calculate-perifusion

R script for batch processing perifusion time-series data from HPAP donors. Computes insulin and glucagon secretion metrics (area under the curve and stimulation index) across five stimulus phases and generates per-donor summary CSV files.

---

## Requirements

- R (4.0 or higher)
- R package: [`readr`](https://readr.tidyverse.org/)

Install the required package in R:

```r
install.packages("readr")
```

---

## Input

Place donor perifusion CSV files in the `perifusion_input_files/` directory. Each file must follow the naming convention:

```
HPAP-XXX_Perifusion_data.csv
```

Expected columns:

| Column | Description |
|---|---|
| `TIME` | Time point (minutes) |
| `STIMULUS` | Stimulus applied at that time point |
| `INSULIN_PER_100_ISLETS` | Insulin secretion per 100 islets |
| `GLUCAGON_PER_100_ISLETS` | Glucagon secretion per 100 islets |
| `ISLET_NUMBER` | Number of islets (first row only) |
| `DNA_CONTENT` | DNA content (first row only) |
| `INSULIN_CONTENT` | Insulin content (first row only) |
| `GLUCAGON_CONTENT` | Glucagon content (first row only) |

---

## Usage

Update the `input_dir` and `output_dir` paths at the top of the script, then run:

```bash
Rscript calc_and_csv_perifusion_260602.R
```

The script will process all `*_Perifusion_data.csv` files in `input_dir` and print progress to the console:

```
Done: HPAP-150
Done: HPAP-151
Skipping HPAP-152: output already exists
ERROR processing HPAP-XXX: <error message>
```

---

## Output

One summary CSV per donor written to `perifusion_output_files/`:

```
HPAP-XXX_Perifusion_summary_with_inputs.csv
```

### Computed metrics (per stimulus phase)

Five stimulus phases: `aam`, `Glu3`, `G16.7`, `ibmx`, `kcl`

| Metric | Formula |
|---|---|
| `I_AUC` | `sum(insulin_test) - mean(insulin_base) × n_test` |
| `I_SI` | `max(insulin_test) / mean(insulin_base)` |
| `G_AUC` | `sum(glucagon_test) - mean(glucagon_base) × n_test` |
| `G_SI` | `min(glucagon_test) / mean(glucagon_base)` for Glu3 and G16.7; `max / mean` for all others |

---

## Script behavior

- **Skips existing outputs** — if a summary CSV already exists for a donor in `perifusion_output_files/`, that donor is skipped. Delete the output file to reprocess.
- **Error handling** — if a file fails to process, an error message is printed and the script continues to the next file.
- **NA handling** — metrics that cannot be computed (e.g., missing glucagon data) are written as blank cells in the output CSV.

---

## Related resources

- [HPAP (Human Pancreas Analysis Program)](https://hpap.pmacs.upenn.edu/)
- [faryabiLab](https://github.com/faryabiLab)
