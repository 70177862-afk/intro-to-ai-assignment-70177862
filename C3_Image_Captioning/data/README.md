# Task C3 Dataset — Flickr8k Image Captioning

- **Source:** Kaggle (`adityajn105/flickr8k`) or Hugging Face Karpathy split (`jxie/flickr8k`)
- **URL:** https://www.kaggle.com/datasets/adityajn105/flickr8k (mirror: https://huggingface.co/datasets/jxie/flickr8k)
- **Original Paper / Citation:** Hodosh, M., Young, P., & Hockenmaier, J. (2013). Framing Image Description as a Ranking Task: Data, Models and Evaluation Metrics. *Journal of Artificial Intelligence Research (JAIR)*, 47, 853–899. https://doi.org/10.1613/jair.3994
- **License:** Research / Non-Commercial (check the Kaggle dataset page and University of Illinois Flickr8k terms).
- **Size & Structure:** `8,091` JPEG images in the full Kaggle release (`40,455` captions; `6,000 / 1,000 / 1,091` split) or `8,000` Karpathy-split images in `jxie/flickr8k` (`40,000` captions; `6,000 / 1,000 / 1,000` split), each with `5` independent human captions.
- **Split Strategy:** Split strictly **by image** (`SEED = 42`) so all five captions of an image remain in the same split with zero image overlap.

## How to Download

### Option 1: Automatic Hugging Face Download (Used in Executed Notebook)
If no local Kaggle folder is found, `C3_notebook.ipynb` automatically loads the Karpathy split (`6,000` train / `1,000` val / `1,000` test images, 5 captions each) via `datasets.load_dataset("jxie/flickr8k")` without needing Kaggle credentials.

### Option 2: Kaggle Notebook (Optional — Free T4 GPU)
Attach the dataset directly in the Kaggle Notebook sidebar:
1. Click **Add Input** → search `adityajn105/flickr8k` → click **Add**.
2. The dataset is automatically mounted at `/kaggle/input/flickr8k/` (or `/kaggle/input/datasets/adityajn105/flickr8k/`), which `C3_notebook.ipynb` auto-detects.

### Option 3: Google Colab or Local Machine (Kaggle CLI)
Place your Kaggle API credentials in `~/.kaggle/kaggle.json` (on Windows: `%USERPROFILE%\.kaggle\kaggle.json`), then run:

```bash
kaggle datasets download -d adityajn105/flickr8k --unzip -p data/
```

Expected local layout inside `C3_Image_Captioning/data/`:
```text
data/
├── README.md
├── captions.txt
└── Images/
    ├── 1000268201_693b08cb0e.jpg
    └── ... (8,091 images)
```

Do **not** commit image files, cached feature arrays, or model checkpoints (`> 50 MB`) to GitHub.
