# CMPortal-Analyses

Analysis notebooks behind CMPortal, a curated database of human iPSC-derived cardiomyocyte (hiPSC-CM) differentiation and maturation protocols. Each study in the literature corpus is recorded as a row of protocol parameters (cell line, Wnt induction and inhibition timing, insulin handling, purification, 2D/3D format, tissue composition) paired with the maturation endpoints that study reported (sarcomere length, cell area, contractile force and stress, calcium flux kinetics, action potential properties, isoform ratios such as MYH7/MYH6).

The notebooks run in order, 0 through 4: each one consumes the output of the previous one.

## Notebooks

### `0_Formatting_Database_15Mar26.ipynb`
Turns the raw curation spreadsheet into the cleaned analysis table. Free-text entries are normalised through lookup dictionaries and regex, related terms are grouped into annotation categories by substring matching, and categorical columns are one-hot encoded into binary features. Continuous endpoints are binned into quantiles (Q1 = most mature) so they can be treated the same way as categorical features downstream. Includes PCA and UMAP views of the resulting feature space as a sanity check on structure. Output: the cleaned database CSV plus the one-hot contingency table used everywhere else.

### `1_FeatureEnrichments_30Jul26.ipynb`
Asks which protocol features associate with better maturation outcomes. Two complementary approaches:

- **Fisher's exact tests** on each protocol-feature × endpoint-quantile pair, producing odds ratios with confidence intervals, rendered as forest plots.
- **Random forest classifiers** trained per endpoint, with permutation importance scored against a null distribution built from randomly sampled feature sets, so importance values carry an empirical p-value.

Seeded at 42 for reproducibility. Output: the permuted-importance table that drives notebooks 3 and 4.

### `2_EndpointAnalyses_28Feb25.ipynb`
Relationships among the maturation endpoints themselves. Computes Spearman correlations for every pairwise combination of quantitative endpoints, splits pairs by significance, and plots them as batched scatter grids with regression lines, recording the sample size available for each pair.

### `3_DatabaseApplication.ipynb`
The scoring engine that the web tool uses. A user's protocol and measured endpoints (read from a filled `MaturationForm.pdf` or supplied directly) are mapped onto the database quantiles, then scored against the enrichment results: features linked to top-quantile outcomes contribute positively, features linked to bottom-quantile outcomes contribute negatively. Produces a per-endpoint maturity profile and ranked suggestions of which protocol parameters to change.

### `4_WebsiteDatasets_17Apr25.ipynb`
Reshapes the analysis outputs into the flat CSVs the website loads: target parameters by category, positive odds enrichments, and the significance-filtered contingency tables.

## Running the notebooks

Paths at the top of each notebook point at the HPC scratch directories where the analyses were run; set `new_directory` and the input paths to match your own layout before running.

Dependencies: `pandas`, `numpy`, `scipy`, `scikit-learn`, `matplotlib`, `seaborn`, `umap-learn`, `PyPDF2`.

```bash
pip install pandas numpy scipy scikit-learn matplotlib seaborn umap-learn PyPDF2
```

Figures are written as PDFs with `pdf.fonttype = 42` so text stays editable in vector software.
