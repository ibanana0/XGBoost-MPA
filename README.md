# IDS Research: UNSW-NB15 + XGBoost + MPA

Reproduksi paper deteksi intrusi menggunakan:
- **XGBoost** untuk seleksi fitur (42 → 19 fitur)
- **Marine Predators Algorithm (MPA)** untuk optimasi hyperparameter
- **5 Classifier**: ANN, Logistic Regression, kNN, SVM, Decision Tree
- **Dataset**: UNSW-NB15 (binary & multiclass classification)

---

## Struktur Direktori

```
cyber-ids/
├── README.md
├── requirements.txt
├── ids_mpa_xgboost.ipynb          # notebook utama
└── UNSW-NB15_Training-Testing/
    ├── UNSW_NB15_training-set.csv  # 175.341 baris
    └── UNSW_NB15_testing-set.csv   #  82.332 baris
```

Output yang dihasilkan setelah run:
```
results.csv                # semua metrik per skenario
feature_importance.png     # bar chart XGBoost FI
comparison_binary.png      # Phase 1 vs Phase 2 (binary)
comparison_multiclass.png  # Phase 1 vs Phase 2 (multiclass)
cm_Phase1_Binary.png       # confusion matrices
cm_Phase2_Binary.png
cm_Phase1_Multiclass.png
cm_Phase2_Multiclass.png
scaler.pkl                 # MinMaxScaler tersimpan
```

---

## Prerequisites

- Python **3.9+**
- pip

---

## Setup

### 1. Clone / Download project

```bash
cd cyber-ids
```

### 2. (Opsional) Buat virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate        # Mac/Linux
# .venv\Scripts\activate         # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

> Paket yang diinstall: `numpy`, `scipy`, `pandas`, `matplotlib`, `seaborn`,
> `scikit-learn`, `xgboost`, `mealpy>=3.0.0`, `joblib`, `ipykernel`

### 4. Install Jupyter (jika belum ada)

```bash
pip install jupyterlab
```

---

## Menjalankan Notebook

### 5. Buka JupyterLab

```bash
jupyter lab
```

Browser akan terbuka otomatis. Jika tidak, buka manual: `http://localhost:8888`

### 6. Buka notebook

Klik file `ids_mpa_xgboost.ipynb` di panel kiri.

### 7. Set intensitas MPA (opsional)

Di **Cell pertama (Config)**, ubah nilai `INTENSITY`:

```python
INTENSITY = "fast"    # ~15–30 menit  → epoch=30,  pop_size=20
INTENSITY = "medium"  # ~1–2 jam      → epoch=50,  pop_size=30
INTENSITY = "full"    # ~4–8 jam      → epoch=100, pop_size=50
```

> **Rekomendasi pertama kali**: gunakan `"fast"` untuk validasi pipeline.

### 8. Jalankan semua cell

```
Menu → Run → Run All Cells
```

atau keyboard shortcut: **Shift+Enter** tiap cell, atau **Ctrl+Shift+Enter** untuk run all.

---

## Alur Pipeline (per cell block)

| Stage | Yang terjadi |
|-------|-------------|
| **Config** | Set INTENSITY, DATA_DIR, SEED |
| **Imports** | Load semua library |
| **Stage 1–2: Preprocessing** | Load CSV → drop `id` → fill missing → one-hot encode `proto/service/state` → split 75/25 → MinMax scale (fit hanya di TRAIN-1) |
| **Stage 3: Feature Selection** | XGBoost fit di TRAIN-1 → hitung Feature Importance → pilih 19 fitur teratas |
| **Stage 4–5: Model + MPA** | Definisi 5 model dengan search space → fitness function → MPA optimizer |
| **Stage 6: Eksperimen** | 4 skenario: Phase1 (42 feat) + Phase2 (19 feat) × Binary + Multiclass |
| **Stage 7: Evaluasi** | Accuracy/Precision/Recall/F1 → confusion matrix → perbandingan dengan paper |

---

## 4 Skenario Eksperimen

| Skenario | Fitur | Label |
|----------|-------|-------|
| Phase1\_Binary | 42 (semua) | 0=Normal, 1=Attack |
| Phase2\_Binary | 19 (top XGBoost) | 0=Normal, 1=Attack |
| Phase1\_Multiclass | 42 (semua) | 10 kelas serangan |
| Phase2\_Multiclass | 19 (top XGBoost) | 10 kelas serangan |

> **Note:** SVM dilewati di skenario multiclass (kernel RBF terlalu lambat untuk 175K baris).

---

## Hyperparameter Search Space (MPA)

| Model | Parameter Dioptimasi | Range |
|-------|---------------------|-------|
| ANN | jumlah neuron, learning rate | neuron: [5, 100], lr: [0.0001, 0.1] |
| LR | C (regularisasi) | [0.01, 10] |
| kNN | n_neighbors | [3, 11] — hanya bilangan ganjil |
| SVM | C | [0.1, 10], kernel RBF fixed |
| DT | max_depth | [2, 9] |

---

## Benchmark Paper

Hasil paper asli (sebagai acuan):

| Skenario | Model | Akurasi |
|----------|-------|---------|
| Phase2\_Binary | Decision Tree | 90.85% |
| Phase2\_Multiclass | ANN | 77.51% |

Perbandingan otomatis ditampilkan di cell terakhir notebook.

---

## Troubleshooting

**`ModuleNotFoundError`**
```bash
pip install -r requirements.txt
```

**Kernel tidak muncul di Jupyter**
```bash
python3 -m ipykernel install --user --name=cyber-ids
```
Lalu di Jupyter: *Kernel → Change Kernel → cyber-ids*

**MPA terlalu lambat**
Set `INTENSITY = "fast"` di cell Config.

**Memory error (RAM habis)**
Dataset besar (~175K baris × 194 fitur setelah OHE). Butuh minimal **8 GB RAM**. Tutup aplikasi lain.
