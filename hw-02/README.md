# Regularized regression and weighted neighbors

## Problem

Compare predictive regressors and assess whether weighting distances improves nearest-neighbor prediction.

## Approach

The notebook compares linear and regularized models with kernel ridge and gradient boosting, explores PCA and fits feature weights for k-NN, including a reduced-feature experiment.

```mermaid
flowchart LR
    A["Load and split data"]
    B["Scale or reduce features"]
    C["Fit the model or distance weights"]
    D["Compare predictions on held-out data"]
    A --> B --> C --> D
```

### Experimental design

The initial tasks compare regressors on numeric predictions. The nearest-neighbor section uses a weighted distance so some feature differences matter more than others. Compare the full feature set against the top-weight feature subset at matched k and split settings. The notebook uses separate course tables for house prices, song sales and the third task.

## Results and examples

Interpret metrics separately for each dataset and see how performance changes as only the highest-weight features remain.

### Worked example with two features

![Two candidate neighbors and the distances before and after increasing the first feature weight](weighted-knn-example.png)

Take the query (0, 0), candidate A at (2, 0) and candidate B at (0, 3). With equal weights A is nearer. The notebook computes the square root of the sum of squared coordinate differences multiplied by their weights. With weights (4, 1), A's distance rises to 4 and B's stays at 3. At k = 1 the prediction switches to B's class. At larger k the implementation counts class labels across the first k candidates. This constructed example isolates the effect of the distance weights. The archived chart above contains the submitted evaluation.

## Reproduce the work

Open the submitted notebook in Jupyter or Colab. Install its imported dependencies, obtain the data described below, then execute the cells in order. Update the original course or Colab paths to your local copies.

NumPy, pandas, SciPy, scikit-learn and Plotly. The three input sets are grouped in the course ML-HW2.zip archive.

## Submitted artifacts

- [notebook.ipynb](notebook.ipynb)
