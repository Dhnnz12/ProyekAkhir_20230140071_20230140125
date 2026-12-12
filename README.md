# ProyekAkhir_20230140071_20230140125
# Klasifikasi Kategori Transaksi Kartu Kredit Berdasarkan Pola Waktu, Nominal, dan Perilaku Historis Menggunakan Apache Spark MLlib

**Mata Kuliah:** Analisis Big Data (Kelas B)  
**Anggota Kelompok:**
1. Hibrizi Fathin Dhonan (`20230140071`)
2. Jihadut Tolibin (`20230140125`)

---

## 1. Deskripsi Singkat Proyek
Proyek ini mengimplementasikan *pipeline* analitik *big data* ujung-ke-ujung (*end-to-end*) menggunakan **Apache Spark 4.0.5 (PySpark MLlib)** pada **1.296.675** baris transaksi kartu kredit (**1.281.120** baris bersih) untuk mengklasifikasikan **14 kategori transaksi** (`category`) tanpa memanfaatkan kolom `merchant` (untuk mencegah *label leakage*).

Fitur masukan terdiri atas **17 fitur numerik** (11 fitur nominal, waktu siklik, usia, populasi kota, jarak Haversine, serta 6 fitur perilaku historis kausal berbasis PySpark `Window` masa lalu) dan **2 fitur kategorikal** (`gender`, `state`). Dengan pembagian data berbasis waktu (*temporal split*) **70/30** (`895.995` latih; `385.125` uji), model **Decision Tree** meraih kinerja terbaik berdasarkan **F1 Makro (0,3526)** dan akurasi **39,81%** (**3,9×** *baseline* kelas mayoritas 10,1%). Uji ablasi menggunakan Random Forest membuktikan bahwa penambahan 6 fitur historis kausal meningkatkan F1 Makro dari **0,2845** menjadi **0,3198**.

---

## 2. Sumber Data & Cara Mendapatkannya
- **Nama Dataset:** Credit Card Transactions Dataset
- **Penyedia:** Priyam Choksi (Kaggle)
- **Tautan:** https://www.kaggle.com/datasets/priyamchoksi/credit-card-transactions-dataset
- **Lisensi:** Apache 2.0 License
- **Generator Asal:** Data simulasi (sintetis) pihak ketiga dari generator terbuka *Sparkov Data Generation* karya Brandon Harris (https://github.com/namebrandon/Sparkov_Data_Generation), bukan data riil nasabah perbankan.
- **Berkas:** `credit_card_transactions_1.csv` (`354.147.665` byte / `337,74 MiB`, `1.296.675` baris, `24` kolom, periode `2019-01-01 00:00:18` s.d. `2020-06-21 12:13:37`).

**Cara Mendapatkan Data:**
1. Unduh berkas `credit_card_transactions_1.csv` dari tautan Kaggle di atas.
2. Unggah berkas tersebut ke Google Drive pada lokasi `/MyDrive/credit_card_transactions_1.csv` (berkas mentah tidak disertakan di repositori ini karena melebihi batas ukuran GitHub 100 MB; contoh 100 baris pertama tersedia di `data/sample_100_rows.csv`).

---

## 3. Kebutuhan / Dependensi
Lingkungan utama yang digunakan adalah **Google Colab (Python 3)** dengan pustaka pada `requirements.txt`:
- `pyspark==4.0.5`
- `numpy`
- `pandas`
- `matplotlib`
- **Visualisasi:** Tableau Public / Desktop (menggunakan 12 CSV agregasi pada folder `Dashboard/`)

---

## 4. Langkah Menjalankan (*Step by Step*)
1. Buka Google Colab (`https://colab.research.google.com`) dan unggah notebook `notebooks/Klasifikasi_Kategori_Transaksi_Kartu_Kredit_Spark.ipynb`.
2. Pastikan `credit_card_transactions_1.csv` sudah berada di `/content/drive/MyDrive/credit_card_transactions_1.csv`.
3. Pada sel konfigurasi (Bagian 1), biarkan `DATA_SOURCE = "drive"`, `USE_HIST_FEATURES = True`, `RUN_ABLATION = True`, dan `RUN_TUNING = False` (sesuai hasil laporan).
4. Jalankan seluruh sel secara berurutan (**Runtime → Run all**) dan beri izin akses Google Drive saat diminta.
5. Di akhir eksekusi (Bagian 11), notebook akan otomatis mengunduh `export_tableau.zip` (12 berkas CSV agregasi) serta menyimpan `hasil_evaluasi_final.csv`, `kinerja_per_kategori_final.csv`, dan folder model `model_terbaik_final/`.
6. Buka 12 CSV hasil ekspor (tersedia juga di folder `Dashboard/`) di Tableau Desktop/Public untuk menelusuri 3 dashboard interaktif (*Profil Data*, *Evaluasi Model*, dan *Analisis Kesalahan*).

---

## 5. Ringkasan Hasil Utama
| Model | Akurasi | F1 Makro | Presisi Makro | Recall Makro | AUC Makro (OvR) |
|---|---:|---:|---:|---:|---:|
| Logistic Regression (`maxIter=50`) | 0,3255 | 0,2490 | 0,2832 | 0,2859 | 0,8208 |
| Random Forest (`numTrees=40, maxDepth=14`) | 0,3944 | 0,3335 | 0,4152 | 0,3660 | **0,8731** |
| **Decision Tree (`maxDepth=12`)** | **0,3981** | **0,3526** | **0,4183** | **0,3676** | 0,8676 |
| Baseline Kelas Mayoritas (`gas_transport`) | 0,1008 | - | - | - | 0,5000 |

---

## 6. Struktur Folder Repositori
```text
ProyekAkhir_20230140071_20230140125/
├── README.md
├── requirements.txt
├── notebooks/
│   └── Klasifikasi_Kategori_Transaksi_Kartu_Kredit_Spark.ipynb
├── Dashboard/                           # 12 CSV agregasi hasil Spark untuk Tableau
├── data/
│   ├── sources.md
│   └── sample_100_rows.csv
├── models/
│   └── README.md                        # Ringkasan parameter & catatan artefak model Colab
└── docs/
    ├── fig_arsitektur_final.png         # Diagram arsitektur pipeline
    ├── fig_ablasi_final.png             # Grafik uji ablasi 4 kelompok fitur
    ├── colab_eda_4panel.png
    ├── colab_viz1_perbandingan_model.png
    ├── colab_viz2_confusion_matrix.png
    ├── colab_viz3_kinerja_per_kategori.png
    ├── colab_viz4_feature_importance.png
    └── colab_viz5_top10_kesalahan.png
```
