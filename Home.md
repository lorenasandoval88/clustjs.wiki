# clustjs wiki

**clustjs** is a JavaScript library for multivariate statistical visualization — PCA, t-SNE,
UMAP, hierarchical clustering, and heatmaps — built on D3.js and machine-learning libraries.

- Live demo: https://lorenasandoval88.github.io/clustjs
- Source: https://github.com/lorenasandoval88/clustjs

## Getting started

Load the SDK from the CDN (ES module) or install from npm:

```javascript
const sdk = await import("https://lorenasandoval88.github.io/clustjs/dist/sdk.mjs");
await sdk.hclust_plot({ data: sdk.irisData, divId: "myHclust", width: 600, height: 400 });
```

```bash
npm install clustjs
```

## Pages

- **[Plot Functions & Parameters](Plot-Functions)** — user-friendly reference for every plot
  function (`pca_plot`, `tsne_plot`, `umap_plot`, `scatter_plot`, `pairs_plot`,
  `heatmap_plot`, `distance_plot`) with defaults, including the configurable `margin` option.
- **[Hierarchical Clustering](Hierarchical-Clustering)** — `hclust_plot` and R-style missing-value
  handling (scaling, pairwise distance, clustering).

## SDK exports

- Datasets: `irisData`, `spiralData`
- Plots / UI / state: `hclust_plot`, `hclust_UI`, `hclustDt`, `pca_plot`, `pca_UI`, `pcaDt`,
  `tsne_plot`, `tsne_UI`, `tsneDt`, `umap_plot`, `umap_UI`, `umapDt`, `scatter_plot`,
  `scatter_UI`, `scatterDt`, `pairs_plot`, `pairs_UI`, `pairsDt`, `heatmap_plot`
- Utilities: all exports from `otherFunctions.js`
- Metadata: `version`
