# Analisis Sentimen Tweet

Proyek ini membangun dan mengevaluasi model klasifikasi sentimen tweet menjadi tiga kelas: **negative**, **neutral**, dan **positive**. Notebook utama dirancang agar dapat dijalankan di Kaggle maupun secara lokal.

## Dataset

Dataset berlabel yang digunakan adalah [`data/raw/train.csv`](data/raw/train.csv), dengan kolom `text` dan `sentiment`. File ini berisi 27.481 baris sebelum pembersihan:

| Sentimen | Jumlah |
| :-- | --: |
| Negative | 7.781 |
| Neutral | 11.118 |
| Positive | 8.582 |

Kolom `selected_text` tidak digunakan sebagai fitur agar model hanya belajar dari teks tweet dan tidak mengalami kebocoran target. Dataset lain di folder unduhan tidak dicampur karena memiliki format dan skema label berbeda. `test.csv` juga tidak digunakan sebagai data uji: sebagian barisnya tidak memiliki teks maupun label. Notebook membagi `train.csv` secara stratified menjadi data latih dan data uji.

## Menjalankan notebook di Kaggle

1. Buat notebook Kaggle dan tambahkan dataset yang berisi file berlabel `train.csv` melalui **Add Input**.
2. Buka atau unggah [`notebook/Summary.ipynb`](notebook/Summary.ipynb).
3. Jalankan semua sel. Notebook mencari file CSV dengan kolom `text` dan `sentiment`. Jika ada lebih dari satu file yang cocok, isi `DATA_PATH` pada sel konfigurasi dengan path yang benar.
4. Unduh laporan dan hasil dari direktori `/kaggle/working/results`.

## Menjalankan secara lokal

```bash
python -m venv .venv
```

Aktifkan virtual environment, lalu pasang dependensi dan jalankan Jupyter:

```bash
pip install -r requirements.txt
jupyter notebook notebook/Summary.ipynb
```

Notebook otomatis membaca `data/raw/train.csv` saat dijalankan dari root proyek.

## Alur analisis

1. Memvalidasi kolom, label, teks kosong, dan duplikasi.
2. Membersihkan URL, mention, dan spasi tanpa menghapus kata yang membawa sentimen.
3. Membagi data dengan `train_test_split` berstratifikasi dan `random_state=42`.
4. Mengubah teks menjadi fitur TF-IDF unigram dan bigram.
5. Membandingkan Multinomial Naive Bayes, Logistic Regression, dan Linear SVM.
6. Mengevaluasi accuracy, precision/recall/F1 macro, classification report, dan confusion matrix.
7. Membuat laporan Markdown serta menyimpan metrik, prediksi, confusion matrix, dan model terbaik.

## Hasil notebook

Setelah seluruh sel berhasil dijalankan, notebook membuat:

- `sentiment_metrics.csv`
- `classification_report.csv`
- `confusion_matrix.csv`
- `test_predictions.csv`
- `best_sentiment_model.joblib`
- `laporan_sentimen.md`

Secara lokal, hasil tersimpan di `result/`; di Kaggle, hasil tersimpan di `/kaggle/working/results/`. Nilai evaluasi dan kesimpulan laporan dihitung dari hasil eksekusi, bukan ditentukan sebelumnya.
