# Steam Cross-Genre Sentiment Analysis with SVM

Analisis generalisasi cross-domain antar-genre pada sentimen ulasan Steam menggunakan Support Vector Machine (SVM).

*Cross-genre generalization analysis of Steam review sentiment using Support Vector Machine (SVM).*

Repositori ini berisi kode dan dataset akhir dari penelitian skripsi yang menguji apakah model sentimen yang dilatih pada ulasan satu genre gim tetap bekerja pada genre lain.

## Ringkasan

- Data: ulasan berbahasa Inggris dari Steam API (diambil September 2026) untuk tiga gim:
  - Resident Evil Requiem (Horror)
  - Meccha Chameleon (Casual)
  - Stardew Valley (Simulation)
- Dataset akhir seimbang: 9.000 ulasan (3.000 per gim, 1.500 positif dan 1.500 negatif per gim).
- Label sentimen berasal dari kolom rekomendasi pengguna Steam (`recommended`).
- Fitur: TF-IDF. Model: SVM kernel linear.
- Tiga skenario eksperimen:
  1. Within-Genre (baseline): latih dan uji pada genre yang sama.
  2. Combined-Genre: seluruh genre digabung.
  3. Leave-One-Genre-Out (LOSO): latih pada dua genre, uji pada genre ketiga.
- Analisis tambahan: cakupan kosakata (OOV), kemiripan kosakata (Jaccard), pergeseran polaritas kata, dan analisis kesalahan klasifikasi.

## Struktur Repositori

```
.
├── README.md
├── data/
│   └── dataset_final.csv
├── notebooks/
│   ├── 01_crawling.ipynb
│   ├── 02_preprocessing.ipynb
│   └── 03_svm_modeling_evaluation.ipynb
└── LICENSE
```

## Isi Notebook

| Notebook | Fungsi |
|---|---|
| `01_crawling.ipynb` | Pengambilan ulasan dari Steam API |
| `02_preprocessing.ipynb` | Pembersihan teks, normalisasi, penghapusan duplikat, deteksi bahasa, dan penyeimbangan dataset |
| `03_svm_modeling_evaluation.ipynb` | TF-IDF, pelatihan SVM, ketiga skenario, pengulangan lima random seed, analisis vocabulary shift, dan error analysis |

## Dataset

`data/dataset_final.csv` memuat 9.000 ulasan dengan kolom:

| Kolom | Keterangan |
|---|---|
| `review_id` | ID ulasan dari Steam |
| `review` | Teks ulasan asli |
| `recommended` | Rekomendasi pengguna (True/False) |
| `timestamp_created`, `review_date_utc` | Waktu ulasan dibuat |
| `game`, `genre` | Gim dan genre |
| `normalized_review` | Teks setelah normalisasi |
| `cleaned_review` | Teks setelah pembersihan (dipakai model) |
| `sentiment` | Label sentimen (`positive` / `negative`) |

Data mentah hasil crawling (sekitar 340 ribu ulasan) tidak disertakan karena ukurannya besar.

## Cara Menjalankan

Notebook ditulis untuk Google Colab.

1. Buka notebook di Google Colab.
2. Unggah `data/dataset_final.csv` ke Google Drive atau ke sesi Colab.
3. Sesuaikan `BASE_DIR` dan `DATA_DIR` pada sel konfigurasi agar menunjuk ke lokasi file Anda.
4. Jalankan sel secara berurutan.

Jalankan `03_svm_modeling_evaluation.ipynb` saja jika hanya ingin mereproduksi hasil eksperimen. Notebook 01 dan 02 diperlukan jika ingin mengulang pengambilan dan pembersihan data dari awal.

Konfigurasi utama: `random_state = 42` dan lima seed tambahan (42, 7, 21, 100, 2024) untuk skenario Within-Genre dan Combined-Genre. Skenario LOSO tidak dipengaruhi seed karena tidak memakai pembagian acak.

## Pustaka

Python 3, pandas, numpy, scikit-learn, matplotlib, seaborn, wordcloud, langdetect.

## Catatan

- Dataset berasal dari ulasan publik Steam dan dipakai untuk tujuan akademik.
- Kunci API atau kredensial tidak disertakan dalam repositori ini.
- Hasil yang dilaporkan pada skripsi diperoleh dari versi kode pada rilis `v1.0-skripsi`.