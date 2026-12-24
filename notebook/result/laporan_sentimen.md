# Laporan Analisis Sentimen Tweet

## Ringkasan

Eksperimen mengklasifikasikan tweet ke dalam sentimen negative, neutral, dan positive. Evaluasi menggunakan hold-out test berstratifikasi; hasil di bawah berasal dari eksekusi notebook ini.

## Dataset dan persiapan

- File: `train.csv`
- Baris awal: 27,481
- Baris tidak valid (teks kosong atau label di luar tiga kelas): 1
- Baris dengan teks berlabel konflik yang dikeluarkan: 15
- Duplikat teks yang dikeluarkan: 73
- Baris akhir yang digunakan: 27,392
- Distribusi kelas setelah pembersihan:
- Negative: 7,769 tweet
- Neutral: 11,094 tweet
- Positive: 8,529 tweet
- Fitur model berasal hanya dari `text`; kolom `selected_text` dan metadata tidak digunakan.

## Metodologi

Teks dinormalisasi ke huruf kecil, URL dan mention diganti token, serta spasi dirapikan. Fitur dibentuk dengan TF-IDF unigram dan bigram (`min_df=2`, maksimum 80.000 fitur). Data dibagi 80:20 dengan stratifikasi dan `random_state=42`. Model yang dibandingkan adalah Multinomial Naive Bayes, Logistic Regression, dan Linear SVM.

## Hasil perbandingan

| Model | Accuracy | Precision macro | Recall macro | F1 macro | Waktu latih (detik) |
| --- | --- | --- | --- | --- | --- |
| Logistic Regression | 0.6914 | 0.7062 | 0.6853 | 0.6927 | 2.85 |
| Linear SVM | 0.6759 | 0.6832 | 0.6750 | 0.6784 | 1.69 |
| Multinomial Naive Bayes | 0.6284 | 0.6735 | 0.6092 | 0.6222 | 1.28 |

Model terbaik berdasarkan F1 macro adalah **Logistic Regression** (accuracy **0.6914**, F1 macro **0.6927**).

## Evaluasi model terbaik

### Metrik per kelas

| Kelas / metrik | precision | recall | f1-score | support |
| --- | --- | --- | --- | --- |
| negative | 0.7205 | 0.6120 | 0.6618 | 1554.0000 |
| neutral | 0.6280 | 0.7287 | 0.6746 | 2219.0000 |
| positive | 0.7702 | 0.7151 | 0.7416 | 1706.0000 |
| macro avg | 0.7062 | 0.6853 | 0.6927 | 5479.0000 |
| weighted avg | 0.6985 | 0.6914 | 0.6918 | 5479.0000 |

### Confusion matrix

| Aktual | Prediksi: negative | Prediksi: neutral | Prediksi: positive |
| --- | --- | --- | --- |
| Aktual: negative | 951 | 536 | 67 |
| Aktual: neutral | 305 | 1617 | 297 |
| Aktual: positive | 64 | 422 | 1220 |

## Kesimpulan

Pada pembagian data dan konfigurasi ini, **Logistic Regression** memperoleh F1 macro 0.6927. Nilai tersebut menggambarkan performa pada hold-out split ini, bukan jaminan performa pada tweet atau sumber data lain. Untuk klaim generalisasi yang lebih kuat, evaluasi lanjutan perlu menggunakan data uji independen yang berlabel dan representatif.
