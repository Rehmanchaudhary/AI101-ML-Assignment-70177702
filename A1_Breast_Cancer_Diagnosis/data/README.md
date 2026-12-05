# Dataset Access — Task A1: Breast Cancer Wisconsin (Diagnostic)

- **Source:** UCI Machine Learning Repository (ID 17) / `scikit-learn` built-in dataset
- **URL:** https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- **Citation:** W. N. Street, W. H. Wolberg, and O. L. Mangasarian, "Nuclear feature extraction for breast tumor diagnosis," *IS&T/SPIE International Symposium on Electronic Imaging*, 1993.

## How to Load
No manual download is required. The notebook loads the dataset directly via:
```python
from sklearn.datasets import load_breast_cancer
data = load_breast_cancer(as_frame=True)
```
Alternatively via UCI ML Repo:
```python
from ucimlrepo import fetch_ucirepo
dataset = fetch_ucirepo(id=17)
```
