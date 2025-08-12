# 💳 Credit Card Default Prediction (Taiwan) — Full Repo

End‑to‑end ML pipeline using the **UCI Default of Credit Card Clients (Taiwan)** dataset.  
Includes EDA, preprocessing, clustering, binary & multi‑class classification, SHAP explanations, and model tuning.

## 📦 What's inside
- `notebooks/` — your original Jupyter notebook(s) (main: `CT7205_4415500_1.ipynb`)
- `data/raw/` — original UCI dataset files (unzipped here for convenience)
- `reports/figures/` — extracted plots from the notebook (47 images)
- `proofs/` — coursework write‑up (`CT7205_4415500_2.docx`)
- `requirements.txt` — Python dependencies
- `.gitignore` — keeps repo clean

## ▶️ Quickstart
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```
Open the notebook in `notebooks/` and run all cells. Data is already available in `data/raw/`.

## 📝 Dataset
- **Source**: UCI ML Repository — Default of Credit Card Clients (Taiwan)
- **Rows** ≈ 30,000 | **Target**: `default_payment_next_month` (binary)

## 🔍 Verify
- Notebook: `notebooks/CT7205_4415500_1.ipynb`
- Proof: `proofs/CT7205_4415500_2.docx`

## 📄 License
MIT
