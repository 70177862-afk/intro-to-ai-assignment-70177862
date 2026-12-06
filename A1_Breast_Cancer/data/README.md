# Task A1 Dataset — Breast Cancer Wisconsin (Diagnostic)

- **Source**: UCI Machine Learning Repository (ID 17) & `scikit-learn` (`sklearn.datasets.load_breast_cancer`)
- **URL**: https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- **Citation**: Wolberg, W., Mangasarian, O., Street, N., & Street, W. (1993). Breast Cancer Wisconsin (Diagnostic). UCI Machine Learning Repository. https://doi.org/10.24432/C5DW2B
- **License**: CC BY 4.0

## How to Download

No manual download or API key is needed. The dataset is loaded directly in Python using either `scikit-learn` or `ucimlrepo`:

```python
from sklearn.datasets import load_breast_cancer
data = load_breast_cancer(as_frame=True)
```

Or via `ucimlrepo`:

```python
from ucimlrepo import fetch_ucirepo
dataset = fetch_ucirepo(id=17)
```
