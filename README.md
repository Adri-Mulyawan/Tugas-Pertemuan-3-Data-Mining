# Tugas Pertemuan 3 – Preprocessing & Modeling (Versi Terbaru)

Dataset: **`dataset_perusahaan_klien_telat_20.csv`**  
Bahasa: Indonesia

Notebook ini mengikuti alur di PPT: *load → cek data → preprocessing (imputasi, encoding, scaling) → split → modeling → evaluasi (report, confusion matrix, grafik akurasi)*.

## 📂 Berkas Penting
- `dataset_perusahaan_klien_telat_20.csv` — dataset sumber (20 baris)
- `Tugas_Pertemuan3_Preprocessing_Modeling_FINAL.ipynb` — notebook versi terbaru
- `confusion_matrix_models.png` — confusion matrix (LogReg & Decision Tree)
- `perbandingan_akurasi.png` — grafik perbandingan akurasi model
- `requirements.txt` — dependensi Python

## 📌 Deskripsi Dataset
Atribut:
- **ID** – Nomor unik klien
- **Batas_Kredit** – Limit kredit/pinjaman
- **Jenis_Kelamin** – Laki-laki / Perempuan *(kategorikal)*
- **Pendidikan** – Kode tingkat pendidikan (1,2,3)
- **Status_Pernikahan** – Menikah / Belum Menikah *(kategorikal)*
- **Umur** – Usia klien
- **Riwayat_Pembayaran_BulanLalu** – Status bayar bulan lalu (-1, 0, 1, 2)
- **Tagihan_Bulan1** – Nominal tagihan terakhir
- **Pembayaran_Bulan1** – Nominal pembayaran terakhir
- **Status_Pembayaran** – **Target** (Tepat / Telat)

Total: **20 baris**.

## 🛠️ Langkah Preprocessing
- **Numerik** → Imputasi *median* + *StandardScaler*
- **Kategorikal** → Imputasi *most_frequent* + *OneHotEncoder*
- **Target** → `LabelEncoder` (Telat/Tepat → 1/0)
- **Split** → Train/Test = 80/20 dengan `stratify`

## 🤖 Modeling
- **Logistic Regression**
- **Decision Tree** (`max_depth=3`)

Metrik evaluasi: **Accuracy**, **Precision**, **Recall**, **F1-score**.

## 📊 Hasil Visual
Confusion Matrix (otomatis tersimpan setelah menjalankan notebook):
![Confusion Matrix](confusion_matrix_models.png)

Perbandingan Akurasi:
![Perbandingan Akurasi](perbandingan_akurasi.png)

## 🚀 Cara Menjalankan
1. Buat & aktifkan *virtual environment* (opsional tapi disarankan)
2. Instal dependensi:
   ```bash
   pip install -r requirements.txt
