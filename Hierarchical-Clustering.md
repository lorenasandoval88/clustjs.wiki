# Hierarchical Clustering (`hclust_plot`)

`hclust_plot` renders a clustered heatmap with row and column dendrograms. Its clustering
pipeline reproduces R's workflow:

```r
x_scaled <- scale(x)
row_dist <- dist(x_scaled, method = "euclidean")
row_hc   <- hclust(row_dist, method = "complete")
```

including the way R handles **missing values** (`NA`). The central idea is that a missing value is
**never** turned into a number. Instead, each row-to-row distance is computed only from the
variables that both rows actually have.

```javascript
const sdk = await import("https://lorenasandoval88.github.io/clustjs/dist/sdk.mjs");

await sdk.hclust_plot({
  divId: "myHclust",
  data: sdk.irisData,      // array of objects (mixed numeric + categorical) or a 2D array
  width: 600,
  height: 400
});
```

Missing values in the input may be `null`, `undefined`, `NaN`, non-numeric strings, or a sentinel
you declare via `missingValue`.

---

## The three stages

Missing values are handled in three separate stages: **scaling**, **pairwise distance**, and
**hierarchical clustering**.

### 1. Scaling (R's `scale()`)

Enabled by default (`scaleData: true`). Each column is standardized using its **observed values
only**:

$$z_i = \frac{x_i - \bar{x}}{s}, \qquad s = \sqrt{\frac{\sum_{i=1}^{n}(x_i-\bar{x})^2}{n-1}}$$

- The mean $\bar{x}$ and the **sample** standard deviation $s$ (with the $n-1$ denominator) are
  computed from the finite entries only.
- A missing value stays missing — it receives no invented z-score.
- A **constant / zero-variance column** cannot produce a valid z-score ($s = 0$), so its values
  become missing and it is excluded from every distance (this mirrors R, where `scale()` yields
  `NaN` for such a column).

Set `scaleData: false` to cluster the raw values, like base `hclust(dist(x))`.

### 2. Pairwise distance with the `P / q` correction

For each pair of rows, only the dimensions observed in **both** rows contribute. Let:

- $P$ = total number of variables,
- $O_{ij}$ = variables observed in both rows $i$ and $j$,
- $q_{ij} = |O_{ij}|$ = number of jointly observed variables.

The Euclidean distance is:

$$d_{ij} = \sqrt{\frac{P}{q_{ij}} \sum_{k \in O_{ij}} (z_{ik} - z_{jk})^2}$$

The factor $P/q$ scales the distance up to compensate for the dimensions that could not be
compared. When everything is observed, $q = P$, so $P/q = 1$ and this is ordinary Euclidean
distance. `manhattan` (`cityblock`) is supported with the analogous correction
$\frac{P}{q}\sum|z_{ik}-z_{jk}|$; other metrics are rejected.

**Why `P / q`?** A pair that shares only 2 of 20 variables would otherwise accumulate fewer
differences and look artificially close, merely because there were fewer opportunities to differ.
Rescaling by $P/q$ puts every pair on a comparable footing.

#### Worked example

Five variables, so $P = 5$:

```
            C1    C2    C3     C4     C5
Row A       0.2   1.1   NA    -0.3   0.5
Row B       0.4   0.8   0.2   -0.1   NA
```

A and B share only C1, C2, C4, so $q = 3$:

$$S = (0.2-0.4)^2 + (1.1-0.8)^2 + (-0.3-(-0.1))^2 = 0.04 + 0.09 + 0.04 = 0.17$$

$$d_{AB} = \sqrt{\frac{5}{3}\times 0.17} = \sqrt{0.2833} \approx 0.532$$

Using only the 3 shared dimensions without correction would give $\sqrt{0.17} \approx 0.412$; the
$P/q$ factor raises it to $\approx 0.532$.

#### Shared missingness does **not** create similarity

```
Person A    0.2   NA   1.1   NA
Person B    0.3   NA   1.0   NA
```

Only C1 and C3 are compared; the shared `NA`s contribute **zero** information. This is very
different from imputing a constant (e.g. `-1`), which would make the two artificial values match
and make the people look artificially similar. For this reason `hclust_plot` keeps `NA` as `NA`
and does **not** reserve any numeric sentinel by default.

#### Unavailable pairs

If a pair has **no** jointly observed variables (or fewer than `minOverlapRatio`), the distance is
undefined — exactly the `NA` that R's `dist()` returns. Rather than invent a value, `hclust_plot`
throws an error before clustering.

### 3. Clustering

The precomputed row and column distance matrices are passed to `ml-hclust` (`agnes`,
`isDistanceMatrix: true`) with the chosen linkage (`complete` by default). Linkage then operates
purely on the distance matrix — the original `NA`s are no longer consulted. With complete linkage,
for example:

$$d(\{A,B\}, C) = \max\big[d(A,C),\, d(B,C)\big]$$

The heatmap still receives the original data, so missing cells are drawn as **"missing"** while the
dendrograms reflect the missing-aware distances.

---

## Options

Selected `hclust_plot` options related to missing values and clustering:

| Option | Default | Description |
| --- | --- | --- |
| `data` | `irisData` | Array of objects (mixed numeric/categorical) or a 2D numeric array. |
| `displayData` | `null` | Optional matrix shown in the heatmap; defaults to the scaled clustering matrix. |
| `scaleData` | `true` | Standardize columns (R's `scale()`) before clustering. |
| `missingValue` | `null` | Value treated as missing in the input (e.g. `-1` if your data encodes missing that way). Non-finite values are always missing. |
| `clusteringDistanceRows` | `"euclidean"` | Row distance metric. Supported: `euclidean`, `manhattan` (`cityblock`). |
| `clusteringDistanceCols` | `"euclidean"` | Column distance metric. Same supported set. |
| `clusteringMethodRows` | `"complete"` | Row linkage method (passed to `agnes`). |
| `clusteringMethodCols` | `"complete"` | Column linkage method. |
| `clusterRows` | `true` | Toggle the row (left) dendrogram. |
| `clusterCols` | `true` | Toggle the column (top) dendrogram. |
| `title` | `"Hierarchical Clustering"` | Title centered above the heatmap (extra top margin is reserved automatically). Pass your own string, or `null`/`""` to hide it. |
| `removeMissingBy` | `"none"` | `"row"` or `"col"` drops rows/columns that contain any missing value before clustering. |
| `minOverlapRatio` | `0` | Require at least this fraction ($q/P$) of jointly observed variables per pair; pairs below it are rejected. `0` reproduces R behavior (only fully unobservable pairs are rejected). |

### In one equation

$$\boxed{\,d_{ij} = \sqrt{\frac{P}{q_{ij}} \sum_{k \in O_{ij}} (z_{ik} - z_{jk})^2}\,}$$

---

## A statistical caveat

The $P/q$ correction does not recover missing information — it assumes the unobserved dimensions
would differ, on average, like the observed ones. A distance from 19 of 20 variables is fairly
robust; a distance from 2 of 20 ($P/q = 10$) is a much stronger extrapolation. For sparse data,
consider setting `minOverlapRatio` (for example `0.7`) so that two samples must share a minimum
fraction of variables before their clustering distance is trusted.

## Note on dendrogram orientation

`hclust_plot` derives leaf order from the `ml-hclust` / D3 tree. The topology and merge heights can
match R while the drawn dendrogram is mirrored or ordered differently. That is a rendering choice,
not a missing-value difference.
