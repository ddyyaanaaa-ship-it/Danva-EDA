# DANVA — Exploratory Data Analysis

## Topik proyek
**Analisis Pola Penjualan Supermarket Berdasarkan Produk, Kota, Pelanggan, dan Metode Pembayaran**

## Anggota kelompok
1. Diyanatul Fauziyah
2. Nasya Awaliyah
3. Raveska Hinayah
4. Asysyifa Ainaya Zahra

##  Rotasi Peran, & Kebijakan Kontribusi

## Anggota Kelompok DANVA
| Nama Anggota | NIM | Fokus Analisis & Kontribusi Utama |
| --- | --- | --- |
| **Diyanatul Fauziyah** | 0110225132 | Pipeline *data quality* & *data cleaning* (`01_quality`, `02_cleaning`), desain arsitektur workflow KNIME, pemodelan lanjut (`05_advanced`), pengelolaan Git, serta analisis **Pertanyaan Turunan 2** |
| **Nasya Awaliyah** | 0110225147 | Penyusunan dokumen laporan utama (M1–M5), kurasi visualisasi eksplanatori & *data storytelling*, sintesis **Pertanyaan Payung**, serta desain slide presentasi |
| **Raveska Hinayah** | 0110225178 | Penyusunan kamus data (`data_dictionary.md`), audit log transparansi AI (`AI_usage_log.md`), validasi angka perbandingan M4, serta analisis **Pertanyaan Turunan 1** |
| **Asy Syifa Ainaya Zahra** | 0110225135 | Eksplorasi dan analisis data (EDA), interpretasi hasil visualisasi, dokumentasi hasil analisis, serta analisis **Pertanyaan Turunan 3** |

## Rotasi Peran Resmi per Milestone (M1–M5)
Sesuai ketentuan proyek, peran **Koordinator**, **Data Engineer**, **Analis**, dan **Penulis / Visual Designer** digilir pada setiap milestone agar seluruh anggota menguasai keseluruhan alur proyek menjelang *oral defense*:

| Milestone | Koordinator | Data Engineer | Analis | Penulis / Visual Designer |
| --- | --- | --- | --- | --- |
| **M1** (Proposal & Akuisisi) | Diyanatul Fauziyah | Nasya Awaliyah | Raveska Hinayah | Asy Syifa Ainaya Zahra |
| **M2** (Data Quality Report) | Nasya Awaliyah | Raveska Hinayah | Asy Syifa Ainaya Zahra | Diyanatul Fauziyah |
| **M3** (EDA Tahap 1) | Raveska Hinayah | Asy Syifa Ainaya Zahra | Diyanatul Fauziyah & Nasya Awaliyah | Raveska Hinayah |
| **M4** (Workflow KNIME) | Asy Syifa Ainaya Zahra | Diyanatul Fauziyah | Nasya Awaliyah | Raveska Hinayah |
| **M5** (Produk Akhir) | Diyanatul Fauziyah | Nasya Awaliyah | Raveska Hinayah | Asy Syifa Ainaya Zahra |

## Deskripsi singkat
Proyek ini menganalisis data transaksi supermarket untuk memahami pola nilai transaksi, kelompok produk, kota/cabang, tipe pelanggan, dan metode pembayaran.

## Struktur repository
```text
Danva-EDA/
├── data/
│   ├── raw/          # Dataset asli; jangan diubah
│   ├── simulated/    # Salinan dengan kontaminasi terkontrol untuk latihan M2
│   └── processed/    # Dataset hasil pembersihan
├── notebooks/        # Notebook resmi starter kit dan notebook praktikum anggota
├── reports/
│   └── figures/      # Grafik hasil analisis
├── knime/            # File workflow KNIME untuk milestone berikutnya
├── README.md
├── data_dictionary.md
├── cleaning_log.md
├── AI_usage_log.md
├── PENGOTORAN_DATASET.md
└── requirements.txt
```

## Urutan pengerjaan
- **M1:** rumusan masalah/pertanyaan analisis, sumber dan asal data, data dictionary, serta pemeriksaan privasi.
- **M2:** diagnosis kualitas data, pembersihan data, validasi, dan cleaning log.
- **M3:** analisis univariat, bivariat, dan multivariat.
- **M4–M5:** dikerjakan setelah materi dan instruksi dosen untuk milestone tersebut diberikan.

## Catatan dataset
- `data/raw/supermarket_sales_original.csv` adalah salinan data asli yang diterima kelompok. Jangan mengubah atau menimpanya.
- `data/simulated/supermarket_sales_dirty.csv` adalah salinan yang diberi kesalahan secara terkontrol untuk latihan M2.
- Hasil pembersihan nantinya disimpan di `data/processed/`.
- Kelompok perlu memastikan kembali tautan sumber asli dan lisensi dataset dari tempat file pertama kali diunduh sebelum laporan akhir.

## Cara menjalankan
Buka notebook dari folder `notebooks/` menggunakan Jupyter atau Google Colab. Sesuaikan path relatif bila menjalankan dari lingkungan yang berbeda. Jalankan notebook sesuai instruksi milestone dan pastikan hasil akhir disimpan pada folder repository, bukan di lokasi sementara.
