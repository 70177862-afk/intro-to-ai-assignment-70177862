# Task C1 Dataset — OPUS-100 English–Urdu (`en-ur`)

- **Source**: Hugging Face Datasets (`Helsinki-NLP/opus-100`, config `en-ur`)
- **URL**: https://huggingface.co/datasets/Helsinki-NLP/opus-100
- **Pretrained Comparison Model**: https://huggingface.co/Helsinki-NLP/opus-mt-en-ur
- **Citation**: Zhang, B., Williams, P., Titov, I., & Sennrich, R. (2020). Improving Massively Multilingual Neural Machine Translation and Zero-Shot Translation. *ACL 2020*.
- **License**: CC0 / OPUS public corpus terms (check dataset card)

## How to Download

No API token is needed. The dataset is loaded directly in Python using Hugging Face `datasets`:

```python
from datasets import load_dataset
en_ur = load_dataset("Helsinki-NLP/opus-100", "en-ur")
```
