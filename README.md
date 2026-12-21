# Tugas Akhir Machine Learning — Replikasi Paper Sentiment Analysis

Repository ini berisi implementasi **replikasi paper** untuk proyek kelompok Tugas Akhir mata kuliah Machine Learning:

> **Paper Referensi:**  
> Lilis Nur Hayati, Fitrah Yusti Randana, & Herdianti Darwis (2025).  
> *"An In-depth Exploration of Sentiment Analysis on Hasanuddin Airport using Machine Learning Approaches"*.  
> Jurnal RESTI (Rekayasa Sistem dan Teknologi Informasi), Vol. 9, No. 2, hlm. 195–208.  
> DOI: https://doi.org/10.29207/resti.v9i2.6253  
> File paper: [reference/docs/ritakomalasari,+2.+FIX+fitrah+195+-+208.pdf](reference/docs/ritakomalasari,+2.+FIX+fitrah+195+-+208.pdf)

---

## Anggota Kelompok

| No | Nama Lengkap | NIM | Peran / Pembagian Tugas |
| :-: | :--- | :--- | :--- |
| 1 | [Nama Anggota 1] | [NIM 1] | Pengumpulan Data, Labeling & Preprocessing (`src/preprocessing.py`) |
| 2 | [Nama Anggota 2] | [NIM 2] | Ekstraksi Fitur TF-IDF, SMOTE & Training Model (`src/train.py`) |
| 3 | [Nama Anggota 3] | [NIM 3] | Evaluasi, Cross-Validation & Ekspor Hasil CSV (`src/evaluate.py`) |
| 4 | [Nama Anggota 4] | [NIM 4] | Analisis Visualisasi (`notebook/Summary.ipynb`) & Dokumentasi |

---

## Struktur Proyek

```text
Tugas_akhir_ML/
├── data/
│   ├── raw/                                        # Dataset ulasan mentah (CSV)
│   └── pre-processed/                              # Dataset hasil preprocessing (sastrawi, manual, gabungan)
├── notebook/
│   └── Summary.ipynb                               # Notebook ringkasan, tabel perbandingan & visualisasi dari result/*.csv
├── reference/
│   └── docs/
│       └── ritakomalasari,+2.+FIX+fitrah+195+-+208.pdf  # Paper referensi utama
├── result/
│   ├── *.csv                                       # Hasil evaluasi (hold-out & Stratified K-Fold CV)
│   └── *.(joblib|md5)                              # Model tersimpan & file checksum .md5
├── src/
│   ├── __init__.py
│   ├── config.py                                   # Konfigurasi path, rasio split, K-Fold, & grid parameter (Tabel 2 paper)
│   ├── preprocessing.py                            # Cleaning, case folding, normalisasi slang, Sastrawi stemming, stopword, tokenisasi
│   ├── train.py                                    # TF-IDF, SMOTE vs Non-SMOTE, tuning & simpan model SVM, Naive Bayes, KNN
│   └── evaluate.py                                 # Hitung Accuracy, Precision, Recall, F1-Score, Confusion Matrix -> result/*.csv
├── .gitignore
├── requirements.txt
└── README.md
```

---

## Ringkasan Metodologi Replikasi

Mengikuti alur penelitian pada paper referensi:

1. **Data Collection & Manual Labeling (`data/raw/`)**  
   Ulasan pengguna (sentimen **positif** dan **negatif**) disimpan dalam format `.csv` di `data/raw/`.
2. **Text Preprocessing (`src/preprocessing.py` -> `data/pre-processed/`)**
   - Cleaning (hapus simbol, angka, emoji) & Case Folding
   - Normalisasi kata tidak baku (kamus slangword)
   - Stemming Bahasa Indonesia menggunakan `PySastrawi`
   - Filtering & Stopword Removal dalam 3 skenario: `sastrawi`, `manual`, dan `sastrawi_manual` (mempertahankan kata penting penentu sentimen seperti `"tidak"`, `"baik"`, `"sangat"`)
   - Tokenization (unigram)
3. **Feature Extraction & Balancing (`src/train.py`)**
   - Ekstraksi fitur teks menggunakan **TF-IDF**
   - Perbandingan eksperimen **dengan SMOTE** dan **tanpa balancing (Non-SMOTE)**
4. **Skenario Splitting & Validasi (`src/config.py`)**
   - **Hold-out Split (Train:Val:Test):** `50:25:25`, `60:20:20`, `70:20:10`
   - **Stratified K-Fold Cross-Validation:** `k = 4`, `k = 5`, `k = 10`
5. **Model & Hyperparameter Tuning (Tabel 2 Paper)**
   - **SVM (Linear Kernel):** `C` ∈ `{0.0001, 0.001, 0.01, 0.1, 1, 10, 100, 1000, 10000}`
   - **Multinomial Naive Bayes:** `alpha` ∈ `{0.0001, 0.001, 0.01, 0.1, 0.5, 1.0, 5.0, 10.0}`
   - **K-Nearest Neighbor (Euclidean):** `n_neighbors` ∈ `{1, 2, ..., 31}`
6. **Evaluasi & Ringkasan (`src/evaluate.py` -> `result/*.csv` -> `notebook/Summary.ipynb`)**
   - Metrik: **Accuracy, Precision, Recall, F1-Score**, dan **Confusion Matrix**
   - Hasil seluruh skenario diekspor ke `result/*.csv` dan dianalisis di `notebook/Summary.ipynb`.

---

## Cara Menjalankan

### 1. Clone Repository & Buat Virtual Environment

```bash
git clone https://github.com/RikiFauziaNurjaman/Tugas_akhir_ML.git
cd Tugas_akhir_ML
python -m venv .venv
```

Aktifkan virtual environment:
- **Windows (PowerShell):**
  ```powershell
  .\.venv\Scripts\Activate.ps1
  ```
- **Linux / macOS:**
  ```bash
  source .venv/bin/activate
  ```

### 2. Install Dependensi

```bash
pip install -r requirements.txt
```

### 3. Jalankan Pipeline Eksperimen

```bash
python src/preprocessing.py
python src/train.py
python src/evaluate.py
```

### 4. Buka Notebook Ringkasan

```bash
jupyter notebook notebook/Summary.ipynb
```

---

## Target Pembanding (Hasil Paper Referensi)

| Algoritma | Best F1-Score pada Paper |
| :--- | :---: |
| Support Vector Machine (SVM Linear) | 98.4% |
| Multinomial Naive Bayes | 93.9% |
| K-Nearest Neighbor (KNN Euclidean) | 92.0% |
