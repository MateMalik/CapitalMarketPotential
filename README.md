[README.md](https://github.com/user-attachments/files/36761072/README.md)
# Capital Market Potential in Latvia

How do Latvian companies differ in scale, earnings and capital structure? This Jupyter notebook uses fuzzy c-means (FCM) to group **2,442 companies** by turnover, operating earnings, equity and employment. The resulting profiles provide a starting point for studying the potential supply of equity issuers in Latvia.

The notebook covers company selection, clustering and validation. It prepares additional financial variables for similarity analysis. Ranking individual companies and assessing IPO readiness require further analysis and expert review.

[View the notebook and saved results](CapitalMarketPotential_JNotebook.ipynb) · [Download the input workbook](Dataset.xlsx)

## Quick start

Clone the repository and create a Python 3 virtual environment.

```bash
git clone https://github.com/MateMalik/CapitalMarketPotential.git
cd CapitalMarketPotential
python -m venv .venv
```

Activate it with `source .venv/bin/activate` on macOS or Linux, or `.\.venv\Scripts\Activate.ps1` in Windows PowerShell. Install the dependencies and open the notebook.

```bash
python -m pip install jupyterlab pandas numpy openpyxl matplotlib seaborn scipy scikit-learn scikit-fuzzy
python -m jupyterlab CapitalMarketPotential_JNotebook.ipynb
```

Keep `Dataset.xlsx` beside the notebook. The loading cell reads the first worksheet using a relative path. Select the virtual environment’s Python kernel and run the cells in order. Tables and plots appear inline.

## Company selection and features

A company enters the analysis when all four conditions hold.

| Workbook column | Required value |
| --- | --- |
| `LV_OR_NULL` | 1 |
| `VALSTS_VAI_PAŠVALDĪBA` | 0 |
| `PAŠU_KAPITĀLS_2023` | Positive equity |
| `TĪRĀ_PEĻŅA_2023` | Positive net profit |

The notebook uses `COMPANY_NAME` as the row index. It fits the clustering model on four features.

| Workbook column | Feature |
| --- | --- |
| `NETO_APGROZĪJUMS_2023` | Net turnover |
| `EBIT_2023` | Earnings before interest and taxes |
| `PAŠU_KAPITĀLS_2023` | Equity |
| `DARBINIEKU_SKAITS` | Employee count |

With `data_normalized = True`, the notebook scales each feature to $[0,1]$ using the filtered sample and rounds the result to four decimal places. This keeps monetary values from dominating employee counts solely because of their units. The original values remain available for interpreting cluster profiles.

The separate `dataset_similarities` table contains 2022 and 2023 net profit, turnover, assets, EBIT and equity, plus employee count. Changes to this table alone do not change the clustering inputs.

## Fuzzy c-means

FCM estimates a centre $v_j$ for each cluster and a membership $u_{ji}$ for each company $x_i$. It minimises the membership-weighted sum of squared distances

$$
J_m = \sum_{i=1}^{n}\sum_{j=1}^{c} u_{ji}^{m}\lVert x_i-v_j\rVert_2^2,
\qquad \sum_{j=1}^{c}u_{ji}=1.
$$

The fuzzifier $m>1$ controls how concentrated the memberships are. For the descriptive tables and pair plot, the notebook assigns each company to the cluster with its highest membership. A company with memberships of 0.51 and 0.49 in its two strongest clusters is less clearly assigned than one with 0.99 and 0.01.

### Model settings

| Analysis | Clusters | Fuzzifier | Tolerance |
| --- | ---: | ---: | ---: |
| Elbow plot | 1–10 | 1.5 | 0.001 |
| Company profiles | 4 | 2.0 | 0.001 |
| Validation | 2–10 | 1.5 | 0.00001 |

All three stages use seed 42 and a maximum of 1,000 iterations. The four-cluster validation row and the four-cluster company profiles come from separate fits.

**Check the elbow plot before interpreting it.** The current elbow loop passes companies as rows to `cmeans`, which expects observations as columns. This makes the loop cluster the four features. To evaluate companies consistently with the later cells, replace the first argument of that call with `dataset_clustering_final.to_numpy(dtype=float).T` and rerun the loop and plot.

## Results in the saved notebook

### Company profiles

The four-cluster fit gives the following assignments. Median turnover is calculated in the original units and displayed in millions.

| Cluster | Companies | Share | Median turnover (millions) |
| ---: | ---: | ---: | ---: |
| 0 | 370 | 15.15% | 16.43 |
| 1 | 15 | 0.61% | 323.44 |
| 2 | 1,985 | 81.29% | 4.47 |
| 3 | 72 | 2.95% | 69.17 |

Cluster 2 accounts for more than four fifths of the sample. Cluster 1 contains just 15 companies and has the highest median turnover. Cluster IDs identify groups and carry no ranking of issuer quality.

### Validation

The notebook compares two through ten clusters. The first four rows of `validation_df` show how the scores change around the selected four-cluster profile.

| Clusters | Silhouette ↑ | Fuzzy partition coefficient ↑ | Partition entropy ↓ | Xie–Beni ↓ |
| ---: | ---: | ---: | ---: | ---: |
| 2 | 0.9265 | 0.9927 | 0.0124 | 0.0139 |
| 3 | 0.8169 | 0.9726 | 0.0472 | 0.0972 |
| 4 | 0.7872 | 0.9651 | 0.0607 | 0.1171 |
| 5 | 0.6173 | 0.9127 | 0.1498 | 0.6335 |

Silhouette measures separation using the dominant labels. The fuzzy partition coefficient and partition entropy describe membership concentration. Xie–Beni compares within-cluster dispersion with the separation of the closest centres.

**Two clusters score best on all four criteria** in the saved validation sweep. Four clusters provide a more detailed breakdown for profiling. To validate the exact model used for the profiles, align the fuzzifier and tolerance across both fits and pass the same fuzzifier to `xie_beni_index`.

## Inspect individual memberships

The validation loop reuses `u` and `cntr` for every candidate cluster count. To preserve the four-cluster memberships, insert this cell immediately after the four-cluster fit, before running validation.

```python
memberships = pd.DataFrame(
    u.T.copy(),
    index=dataset_clustering_4C.index,
    columns=[f"membership_{j}" for j in range(n_clusters)],
)
profiles = pd.concat([dataset_clustering_4C, memberships], axis=1)
profiles["max_membership"] = memberships.max(axis=1)
profiles.sort_values("max_membership").head(10)
```

The first rows show companies with the least decisive assignments. Review their memberships alongside the original financial values. Membership measures similarity to a cluster profile and does not estimate the probability of a successful IPO.
