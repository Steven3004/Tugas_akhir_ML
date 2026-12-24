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
| Logistic Regression | 0.6928 | 0.7122 | 0.6844 | 0.6935 | 2.63 |
| Linear SVM | 0.6759 | 0.6832 | 0.6750 | 0.6784 | 1.39 |
| Multinomial Naive Bayes | 0.6284 | 0.6735 | 0.6092 | 0.6222 | 1.19 |

Model terbaik berdasarkan F1 macro adalah **Logistic Regression** (accuracy **0.6928**, F1 macro **0.6935**).

## Evaluasi model terbaik

### Metrik per kelas

| Kelas / metrik | precision | recall | f1-score | support |
| --- | --- | --- | --- | --- |
| negative | 0.7356 | 0.5978 | 0.6596 | 1,554 |
| neutral | 0.6230 | 0.7485 | 0.6800 | 2,219 |
| positive | 0.7781 | 0.7069 | 0.7408 | 1,706 |
| macro avg | 0.7122 | 0.6844 | 0.6935 | 5,479 |
| weighted avg | 0.7032 | 0.6928 | 0.6931 | 5,479 |

### Confusion matrix

| Aktual | Prediksi: negative | Prediksi: neutral | Prediksi: positive |
| --- | --- | --- | --- |
| negative | 929 | 561 | 64 |
| neutral | 278 | 1661 | 280 |
| positive | 56 | 444 | 1206 |

## Kesimpulan

Pada pembagian data dan konfigurasi ini, **Logistic Regression** memperoleh F1 macro 0.6935. Nilai tersebut menggambarkan performa pada hold-out split ini, bukan jaminan performa pada tweet atau sumber data lain. Untuk klaim generalisasi yang lebih kuat, evaluasi lanjutan perlu menggunakan data uji independen yang berlabel dan representatif.
