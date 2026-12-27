# CountCompare

A lightweight, standalone web app for comparing frequency distributions from observed categorical counts.

**[Open CountCompare](https://abnadas83ssk.github.io/CountCompare/)**

## Usage

1. Enter integer counts for each group and category, or paste a spreadsheet table (with header and group names).
2. Select the control group and a pairwise method.
3. Choose a multiple-testing correction (Holm by default) and significance threshold.
4. Calculate results, inspect the frequency chart and expected counts, and export the results CSV.

## Statistical methods

- Overall Pearson chi-square test of independence (no continuity correction), degrees of freedom, upper-tail P value and Cramér's V.
- Pairwise Pearson chi-square tests, or two-sided Fisher's exact tests for two categories.
- Holm, Bonferroni, or no correction across all planned non-control comparisons.
- Warning if any expected count is below 1, or more than 20% are below 5.

Counts must be independent observations. For example, multiple cells within one root are often correlated and may require a binomial mixed model. Zero-total groups or globally empty categories are rejected. Pairwise comparisons with only one observed category are reported as not testable; the planned comparison is still included in the correction family.

Limits: 2–30 groups, 2–10 categories, 0–100,000 observations per cell. Extremely small P values can underflow in double-precision arithmetic.

## 日本語

カテゴリー別の観測数（割合ではなく整数）を入力し、全群のカイ二乗検定、対照群との個別比較、多重比較補正を一括で実行できます。右上から日本語に切り替えられます。計算はすべてブラウザ内で実行され、データは送信・保存されません。

## Implementation

Single HTML file; no packages, external scripts, server, or tracking. You can also download `index.html` and open it offline. Numerical routines were checked against SciPy on 68 tables, including sparse and large-count examples.
