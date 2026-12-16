# Classification, clustering, and image quantization

## Problem

Compare supervised and unsupervised baselines on tables and synthetic cluster shapes, then apply clustering to image compression.

## Approach

Explore centroid and density-based clustering with K-means and DBSCAN, compare classification including SVM, and replace each pixel with its assigned palette center.

```mermaid
flowchart LR
    A["Prepare labeled data, point clouds or pixels"]
    B["Fit the relevant classifier or clustering method"]
    C["Assign labels, clusters or colors"]
    D["Inspect results and animations"]
    A --> B --> C --> D
```

## Results and examples

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

The notebook copy includes the source cells and starts with cleared outputs.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
