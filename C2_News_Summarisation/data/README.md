# Task C2 Dataset — XSum (Extreme Summarisation, BBC News)

- **Source:** Hugging Face Datasets (`EdinburghNLP/xsum`)
- **URL:** https://huggingface.co/datasets/EdinburghNLP/xsum
- **Paper / Citation:** Narayan, S., Cohen, S. B., & Lapata, M. (2018). Don't Give Me the Details, Just the Summary! Topic-Aware Convolutional Neural Networks for Extreme Summarization. *Proceedings of EMNLP 2018*, pp. 1797–1807. https://aclanthology.org/D18-1206/
- **License:** MIT License (code/metadata); BBC News articles for non-commercial academic research (see dataset card on Hugging Face).
- **Full Dataset Size:** 226,711 BBC news articles paired with single-sentence abstractive summaries (`204,045` train / `11,332` validation / `11,334` test).
- **Assignment Subset:** Fixed-seed (`SEED = 42`) random sample of `20,000` train, `1,000` validation, and `1,000` test articles drawn strictly from the official splits.

## How to Download

No API token is required. Load directly in Python via Hugging Face `datasets`:

```python
from datasets import load_dataset
xsum = load_dataset("EdinburghNLP/xsum")
# Fallback for newer `datasets` versions that require parquet revision:
# xsum = load_dataset("EdinburghNLP/xsum", revision="refs/convert/parquet")
```

Do **not** commit raw dataset files or trained checkpoints (`> 50 MB`) to GitHub.
