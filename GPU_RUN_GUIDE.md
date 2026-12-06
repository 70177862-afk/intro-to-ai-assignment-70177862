# Step-by-Step T4 GPU Execution Guide for Tasks C2 and C3

Because your current laptop has no NVIDIA GPU (Intel UHD Graphics 730 only), **do not run full C2 or C3 training locally on CPU**. Both `C2_notebook.ipynb` and `C3_notebook.ipynb` are built to run end-to-end on a free **NVIDIA T4 GPU** on **Kaggle Notebooks** or **Google Colab**, save checkpoints after every epoch, and export all figures and exact JSON metrics automatically.

---

## Task C2 (`C2_News_Summarisation/C2_notebook.ipynb`) — Recommended: Google Colab (or Kaggle) T4 GPU

**Estimated Runtime on T4 GPU:** ~20–28 minutes total (`EdinburghNLP/xsum` 20k/1k/1k, Model 1 Bi-GRU + Luong up to 10 epochs with early stopping, Model 2 `t5-small` 3 epochs + 1,000 test beam=4 generations).

### Step-by-Step on Google Colab (T4 GPU)
1. Open [https://colab.research.google.com](https://colab.research.google.com) and sign in.
2. Click **File → Upload notebook** and upload `C2_News_Summarisation/C2_notebook.ipynb`.
3. Enable the GPU: **Runtime → Change runtime type → Hardware accelerator: `T4 GPU` → Save**.
4. *(Recommended so checkpoints survive disconnects)* Add a top cell and run:
   ```python
   from google.colab import drive
   drive.mount('/content/drive')
   ```
   The notebook automatically detects `/content/drive/MyDrive` and saves every epoch's checkpoint to `MyDrive/AI101_70177862/C2_checkpoints/`.
5. Verify in Cell 3's output that:
   - `Device : cuda (Tesla T4)`
   - `SMOKE_TEST : False`
6. Click **Runtime → Run all** and wait for all cells to finish cleanly.
7. **Download outputs back to your laptop:**
   - Executed notebook (with all cell outputs saved): **File → Download → Download `.ipynb`** → replace `C2_News_Summarisation/C2_notebook.ipynb`.
   - From the Colab left file sidebar, download:
     - `figures/fig1_eda_xsum.png`, `figures/fig2_loss_and_rouge.png`, `figures/fig3_truncation_and_repetition.png` → place into `C2_News_Summarisation/figures/`.
     - `work_c2/c2_results.json` → place into `C2_News_Summarisation/work_c2/` (or share it with me).
8. *(Optional alternative: Kaggle Notebook)* Create a new notebook at [https://www.kaggle.com/code](https://www.kaggle.com/code) → **File → Import Notebook** (`C2_notebook.ipynb`) → right sidebar **Settings → Accelerator: `GPU T4 x2` (or `GPU P100`)**, **Internet: `On`** → **Run All** → **File → Download Notebook** + download `figures/` and `work_c2/c2_results.json` from `/kaggle/working/`.

---

## Task C3 (`C3_Image_Captioning/C3_notebook.ipynb`) — Recommended: Kaggle Notebook T4 GPU

**Why Kaggle is easiest for C3:** You attach `adityajn105/flickr8k` with one click—no Kaggle API key upload needed!  
**Estimated Runtime on T4 GPU:** ~6–10 minutes total (ResNet-50 + EfficientNet-B0 feature extraction & caching, 2 merge LSTM models up to 15 epochs with early stopping, Greedy + Beam $k=3$ + Beam $k=5$ decoding on 1,091 test images).

### Step-by-Step on Kaggle Notebook (T4 GPU)
1. Open [https://www.kaggle.com/code](https://www.kaggle.com/code) and click **New Notebook** (phone verification required once on Kaggle for GPU access).
2. Click **File → Import Notebook** and upload `C3_Image_Captioning/C3_notebook.ipynb`.
3. Attach the Flickr8k dataset: in the right sidebar under **Input**, click **+ Add Input**, search **`adityajn105/flickr8k`**, and click **Add**. (`C3_notebook.ipynb` auto-detects `/kaggle/input/flickr8k/` automatically!)
4. Enable GPU & Internet (needed once to download ImageNet pretrained weights for ResNet-50 & EfficientNet-B0):
   - Right sidebar **Settings → Accelerator → `GPU T4 x2`** (or `GPU P100`)
   - **Settings → Internet → `On`**
5. Click **Run All** and confirm Cell 3 prints `Device : cuda (Tesla T4)` and `Split by image -> Train: 6,000 | Val: 1,000 | Test: 1,091`.
6. **Download outputs back to your laptop:**
   - Executed notebook: **File → Download Notebook** (`.ipynb`) → replace `C3_Image_Captioning/C3_notebook.ipynb`.
   - From `/kaggle/working/` in the right **Output** panel, download:
     - `figures/fig1_eda_flickr8k.png`, `figures/fig2_loss_and_bleu.png`, `figures/fig3_caption_examples.png` → place into `C3_Image_Captioning/figures/`.
     - `work_c3/c3_results.json` → place into `C3_Image_Captioning/work_c3/`.

### Alternative: Running C3 on Google Colab (T4 GPU)
1. Upload `C3_notebook.ipynb` to Colab, set **Runtime → T4 GPU**, and mount Google Drive.
2. Upload your `kaggle.json` (from Kaggle → Account → Create New Token) and run one setup cell before Cell 4:
   ```bash
   mkdir -p ~/.kaggle && cp kaggle.json ~/.kaggle/ && chmod 600 ~/.kaggle/kaggle.json
   kaggle datasets download -d adityajn105/flickr8k --unzip -p data/
   ```
3. Click **Runtime → Run all**, then download the executed `.ipynb`, `figures/*.png`, and `work_c3/c3_results.json`.

---

## After You Bring Back the Executed Notebooks
Tell me once you drop the executed `C2_notebook.ipynb` / `C3_notebook.ipynb` (and their `figures/` + `results.json`) into the project folders. I will immediately:
1. Verify every single real number, figure, example, and the 20-summary C2 hallucination audit directly from your executed notebooks.
2. Fill in `70177862_C2_Report.tex` and `70177862_C3_Report.tex` with 100% genuine numbers and compile crisp 2-page IEEE PDFs (`70177862_C2_Report.pdf`, `70177862_C3_Report.pdf`).
3. Update `README.md` and `AI_DISCLOSURE.md` and help you make the final commits and `submission` tag.
