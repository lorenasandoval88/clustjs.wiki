# Plot Functions & Parameters

All plot functions take a **single options object** and render into the div you name with
`divId`. Every parameter is optional — sensible defaults are used when omitted.

```javascript
const sdk = await import("https://lorenasandoval88.github.io/clustjs/dist/sdk.mjs");
await sdk.pca_plot({ data: sdk.irisData, divId: "myPCA", width: 600, height: 400 });
```

## Common parameters

These work the same across `pca_plot`, `tsne_plot`, `umap_plot`, `scatter_plot`, and `pairs_plot`:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `divId` | string | `""` | Id of the container div. If empty, a new div is created and appended. |
| `data` | array of objects | iris (spiral for scatter) | Rows with mixed numeric and text columns, e.g. `{ species: "setosa", sepal_length: 5.1, ... }`. Numeric columns are plotted; the first text column is used for coloring/legend. |
| `width` | number | varies (see below) | Total SVG width in px, **including margins**. |
| `height` | number | varies (see below) | Total SVG height in px, including margins. |
| `colors` | string[] | `["red", "blue", "orange", "green", "purple", "pink", "yellow"]` | Categorical palette, assigned to groups in order. |
| `margin` | object | varies (see below) | Inner margins. Merge-style: pass only the sides you want to change, e.g. `margin: { right: 100 }`. The large default `right` reserves room for the legend. |
| `title` | string | plot name, e.g. `"PCA Plot"` | Title centered above the plot. Pass your own string, or `null`/`""` to hide it. |

## `pca_plot(options)`

Principal component analysis (via `ml-pca`), plotted as PC1 × PC2 with explained variance.

| Parameter | Default |
|-----------|---------|
| `width` × `height` | 600 × 300 |
| `margin` | `{ top: 25, right: 170, bottom: 45, left: 45 }` |

```javascript
await sdk.pca_plot({ data, divId: "myPCA", margin: { right: 100 } }); // shrink legend space
```

## `tsne_plot(options)`

t-SNE 2-D embedding.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `width` × `height` | 600 × 300 | |
| `margin` | `{ top: 25, right: 170, bottom: 45, left: 45 }` | |
| `perplexity` | `30` | Balance between local and global structure. |
| `epsilon` | `10` | Learning rate. |
| `iterations` | `1000` | Number of optimization steps. |

## `umap_plot(options)`

UMAP 2-D embedding.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `width` × `height` | 600 × 300 | |
| `margin` | `{ top: 25, right: 170, bottom: 45, left: 45 }` | |
| `nNeighbors` | `15` | Neighborhood size; smaller = more local detail. |
| `minDist` | `0.1` | Minimum spacing of points in the embedding. |
| `nComponents` | `2` | Output dimensions. |

## `scatter_plot(options)`

Simple 2-D scatter of two numeric columns.

| Parameter | Default | Description |
|-----------|---------|-------------|
| `data` | spiral dataset | |
| `width` × `height` | 600 × 460 | |
| `margin` | `{ top: 25, right: 170, bottom: 45, left: 45 }` | |
| `xCol` | first numeric column | Column name for the x-axis. |
| `yCol` | second numeric column | Column name for the y-axis. |

## `pairs_plot(options)`

Scatterplot matrix of all numeric columns (needs at least 2).

| Parameter | Default |
|-----------|---------|
| `width` × `height` | 1000 × 1000 |
| `margin` | `{ top: 60, right: 150, bottom: 40, left: 60 }` |

## `heatmap_plot(options)`

Standalone heatmap (no clustering). Takes a numeric matrix rather than objects.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `data` | number[][] | iris values | Row-major numeric matrix. |
| `rowNames` / `colNames` | string[] | iris labels | Axis labels. |
| `width` / `height` | number | auto | Plot size in px. |
| `color` | string[3] | `['#4575b4', '#ffffbf', '#d73027']` | Low / middle / high colors. |
| `colorScale` | d3 scale | `null` | Custom scale; overrides `color`. |
| `title` | string | `"Heatmap"` | Title centered above the heatmap (top margin grows automatically). Pass `null`/`""` to hide. |
| `marginTop` / `marginBottom` / `marginLeft` / `marginRight` | number | `0` | Margins (bottom grows automatically to fit rotated labels). |
| `missingValue` | any | `-1` | Sentinel rendered as a "missing" cell. |
| `bottomLabelAngle` | number | `-90` | Column label angle: `-90` vertical, `-45` diagonal, `0` horizontal. |
| `maxLabelLength` | number | `20` | Truncate longer tick labels with an ellipsis. |
| `denseLabelThreshold` / `denseLabelBoost` | number | `49` / `1.8` | Shrink-fitting for label-dense plots. |
| `legendOffsetX` | number | `0` | Horizontal legend nudge. |
| `tooltip_decimal` / `tooltip_fontFamily` / `tooltip_fontSize` | — | `2` / `monospace` / `14px` | Hover tooltip formatting. |

## `distance_plot(options)`

Pairwise distance matrix rendered as a heatmap.

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `data` | matrix or objects | iris | Array of arrays or array of objects (numeric columns auto-detected). |
| `axis` | `"rows"` \| `"cols"` | `"cols"` | Compare rows to rows, or columns to columns. |
| `metric` | string | `"euclidean"` | Distance metric. |
| `standardize` | boolean | `true` | z-score columns before computing distances (like R's `scale()`). |
| `rowNames` / `colNames` | string[] | auto | Labels. |
| `title` | string \| null | auto | Defaults to e.g. `"Row distances (euclidean, standardized)"`; pass your own string, or `null` to hide. |
| `marginLeft` | number | `20` | Breathing room on the left edge. |
| `color` | string[3] | heatmap default | Low / middle / high colors. |
| ...rest | — | — | Any other option is forwarded to `heatmap_plot` (e.g. `marginTop`, `bottomLabelAngle`). |

## `hclust_plot(options)`

Clustered heatmap with dendrograms and interactive branch selection — see the dedicated
**[Hierarchical Clustering](Hierarchical-Clustering)** page for its full parameter list,
R-compatibility notes, and the selection API.
