# Task A2 Dataset — Concrete Compressive Strength

- **Source**: UCI Machine Learning Repository (ID 165)
- **URL**: https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength
- **Citation**: Yeh, I-Cheng (1998). Concrete Compressive Strength. UCI Machine Learning Repository. https://doi.org/10.24432/C5PK67
- **License**: CC BY 4.0

## How to Download

No manual download or API key is needed. The dataset is fetched directly in Python via `ucimlrepo`:

```python
from ucimlrepo import fetch_ucirepo
concrete = fetch_ucirepo(id=165)
X = concrete.data.features
y = concrete.data.targets
```
