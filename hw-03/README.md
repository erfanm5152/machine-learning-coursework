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

### Experimental design

The classification exercises use labels for training or evaluation. In the clustering sections, points are assigned to centroids or connected through density neighborhoods. For pixel quantization, the points are colors and the assigned centroid becomes the pixel's output color.

![Illustration comparing centroid and density clustering with pixel quantization](clustering-methods.png)

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

The notebook copy includes the source cells and starts with cleared outputs.

## Data access

The course package contains Pima Indians Diabetes and the Compound, D31, Pathbased and Spiral clustering examples. See the [UCI Pima Indians Diabetes record](https://archive.ics.uci.edu/dataset/34/pima%2Bindians%2Bdiabetes) and the [SIPU clustering datasets](https://cs.joensuu.fi/sipu/datasets/) for their origins. Use the supplied course filenames and splits to match the submitted experiments.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)

### Synthetic image quantization

The notebook opens the [generated RGB pattern](synthetic-palette.png) from the notebook directory or repository root. Its 72 × 48 pixels form three color bands with different patches and gradients. Run the image experiment cells to compare an image reconstructed from cluster centroids at different palette sizes.
