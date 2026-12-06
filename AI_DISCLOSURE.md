# AI Use Disclosure

- **Student Name:** Ahmad
- **Roll Number:** `70177862`
- **Section:** `[SECTION]`
- **Repository:** `https://github.com/[USERNAME]/AI101-ML-Assignment-70177862`

I used **Antigravity (powered by Google Gemini)** for writing boilerplate ML/PyTorch/Hugging Face pipeline code, plotting scripts, checkpointing utilities, notebook structuring, repository auditing, and IEEE LaTeX report drafting/formatting. The following parts were generated or substantially assisted by AI: notebook code cells across `A1_notebook.ipynb`–`C3_notebook.ipynb` (EDA visualizations, leakage-free preprocessing pipelines, hyperparameter grids, seq2seq/captioning model definitions, evaluation/metric tables) and LaTeX report formatting/drafting in `<TaskID>/report/source/70177862_<TaskID>_Report.tex`. I verified this content by executing all nine notebooks top-to-bottom on the real datasets, inspecting all saved figures and captioned/summarised examples (including auditing 20 Model 2 summaries in C2 for hallucinations and 6 captioned images in C3), and checking every reported metric against saved notebook outputs [CONFIRM BEFORE SUBMISSION]. All experiments, results and analysis in this report were produced and checked by me, and I take full responsibility for this work.

## Task-by-Task Breakdown

| Task ID | AI Tool & Model | Assisted Notebook Cells / Report Sections | Student Verification Method |
|---|---|---|---|
| **A1** | Antigravity (Google Gemini) | Code cells (EDA plots, Pipeline/GridSearchCV, threshold sweep, collinearity pruning) & LaTeX report sections 1–7 | Executed `A1_notebook.ipynb` top-to-bottom; verified all numbers/plots against outputs |
| **A2** | Antigravity (Google Gemini) | Code cells (EDA, feature engineering, 5-fold CV regression, residual & importance plots) & LaTeX report sections 1–7 | Executed `A2_notebook.ipynb` top-to-bottom; verified all numbers/plots against outputs |
| **A3** | Antigravity (Google Gemini) | Code cells (EDA/PCA, 7-class validation tuning, class-weight ablation, PCA sweep) & LaTeX report sections 1–7 | Executed `A3_notebook.ipynb` top-to-bottom; verified all numbers/plots against outputs |
| **B1** | Antigravity (Google Gemini) | Code cells (`ColumnTransformer` mixed pipeline, threshold tuning, ablation, FP examples) & LaTeX report sections 1–7 | Executed `B1_notebook.ipynb` top-to-bottom; verified all numbers/plots against outputs |
| **B2** | Antigravity (Google Gemini) | Code cells (pre-split de-duplication, mixed regression ablations, score-band MAE, leakage check) & LaTeX report sections 1–7 | Executed `B2_notebook.ipynb` top-to-bottom; verified all numbers/plots against outputs |
| **B3** | Antigravity (Google Gemini) | Code cells (leakage exclusion of `Recommended IND`, 5-class & 3-class models, ablation, error samples) & LaTeX report sections 1–7 | Executed `B3_notebook.ipynb` top-to-bottom; verified all numbers/plots against outputs |
| **C1** | Antigravity (Google Gemini) | Code cells (OPUS-100 cleaning funnel, SentencePiece BPE, Bi-GRU+Luong, MarianMT eval, RTL rendering, portable path guards) & LaTeX report sections 1–7 | Executed `C1_notebook.ipynb` top-to-bottom; verified all BLEU/chrF metrics, attention maps, and 10 Urdu examples |
| **C2** | Antigravity (Google Gemini) | Code cells (20k/1k/1k XSum loader, EDA stats, Lead-1, Bi-GRU+Luong, `t5-small` fine-tuning, ROUGE & hallucination-audit scripts) & LaTeX report sections 1–7 | Executed `C2_notebook.ipynb` top-to-bottom on real XSum; audited 20 Model 2 summaries for hallucination (12/20); checked all ROUGE numbers & figures against saved outputs |
| **C3** | Antigravity (Google Gemini) | Code cells (by-image Flickr8k split, vocab pruning, cached ResNet-50 & EfficientNet-B0 encoders, merge LSTM, greedy & beam `k=3,5` decoding, BLEU-1..4 & 6-image grid) & LaTeX report sections 1–7 | Executed `C3_notebook.ipynb` top-to-bottom on real Flickr8k (6k/1k/1k); inspected all 6 captioned test images & error breakdown; checked all BLEU & distinct-word numbers against saved outputs |
