# Job-posting data exploration

## Problem

Make job-posting records usable for analysis and examine how their fields are distributed.

## Approach

Inspect missing values and inconsistent formats, parse and derive features, then explore distributions and categories through histograms, box plots and treemaps.

```mermaid
flowchart LR
    A["Inspect schema and missing values"]
    B["Clean and derive fields"]
    C["Group or summarize records"]
    D["Visualize distributions"]
    A --> B --> C --> D
```

### Experimental design

Start with the original CSV so that every transformation can be traced from its input fields. Inspect missing values and shape after each cleaning step, then follow the derived features into the plot cells. A frequency plot represents records that remain after its own filter, which can differ across views.

## Results and examples

Check which records enter each chart and which transformations change the denominators.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

Python, pandas, NumPy and Plotly. The notebook reads the course file exp.csv.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
