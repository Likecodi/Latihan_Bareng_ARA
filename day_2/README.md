# Latihan 2: Prediksi Harga Mobil Bekas

## 1. Dataset

| Hal | Keterangan |
|---|---|
| Kompetisi | [Playground Series S4E9](https://www.kaggle.com/competitions/playground-series-s4e9) |
| Satu baris | Satu mobil bekas |
| Target | `price`: harga mobil (angka) |
| Metrik | RMSE, semakin kecil semakin baik |
| File | `train.csv` (sekitar 188.500 baris), `test.csv`, `sample_submission.csv` |

**Kelompok kolom (11 fitur)**

| Kelompok | Kolom |
|---|---|
| Identitas mobil (3) | `brand`, `model`, `model_year` |
| Pemakaian dan riwayat (3) | `milage`, `accident`, `clean_title` |
| Teknis (3) | `fuel_type`, `engine`, `transmission` |
| Warna (2) | `ext_col`, `int_col` |

**Perhatikan:**

- `milage` memang tertulis demikian (bukan `mileage`). Salin nama kolom dari output.
- Beberapa kolom berupa teks. Satu teks dapat memuat lebih dari satu informasi.
- Data Kaggle bersifat sintetis. Cocokkan nama kolom, tipe, satuan, jumlah baris, dan nilai kosong saat data dimuat.

## 2. Instalasi environment

Bila environment `ara` dari latihan sebelumnya sudah ada, cukup jalankan `conda activate ara`. Bila belum, jalankan di Anaconda Prompt, dari folder yang berisi `requirements.txt`:

```bash
conda create -n ara python=3.12 -y
conda activate ara
pip install -r requirements.txt
```

Setelah itu, pilih `ara` sebagai kernel notebook.

## 3. Perintah Git

| Kapan | Perintah | Fungsi |
|---|---|---|
| Sekali di awal | `git config --global user.name "Nama"` | Mencatat nama pada commit |
| | `git config --global user.email "email-github"` | Menghubungkan commit dengan akun GitHub |
| | `git clone URL_REPO` | Mengunduh repo pertama kali, cukup sekali |
| Mulai bekerja | `git status` | Memeriksa pekerjaan yang belum di-commit |
| | `git pull --no-rebase --no-edit` | Mengambil versi terbaru tanpa menggandakan file |
| Selesai bekerja | `git add -A` | Memilih semua perubahan |
| | `git status` | Memastikan data dan `kaggle.json` tidak ikut |
| | `git commit -m "keterangan"` | Menyimpan perubahan di laptop |
| | `git pull --no-rebase --no-edit` | Menggabungkan perubahan yang sudah ada di GitHub |
| | `git push` | Mengirim ke GitHub |
| Ada masalah | `git restore --staged nama_file` | Membatalkan file yang salah dipilih |
| | `git merge --abort` | Membatalkan penggabungan saat terjadi konflik |

- Tutup notebook sebelum `pull`, lalu buka kembali dan jalankan Run All.
- Bila `push` ditolak, ulangi `pull`, lalu `push`.

## 4. Alur penyelesaian

**1. Pahami soal**
- Pastikan arti satu baris, target, metrik, dan format submission.
- Pisahkan `id` dan `price` dari fitur.

**2. EDA**
- Periksa jumlah baris, tipe kolom, nilai kosong, duplikat, dan nilai yang tidak masuk akal. Cari juga teks pengganti nilai kosong, misalnya tanda hubung atau keterangan tidak diketahui.
- Lihat sebaran `price` (ringkasan statistik dan histogram). RMSE menghukum galat besar lebih berat, jadi perhatikan nilai yang sangat jauh dari yang lain.
- Kolom numerik: lihat sebarannya dan hubungannya dengan `price` lewat scatter plot atau rata-rata harga per rentang.
- Kolom kategori: hitung jumlah nilai unik, lalu bandingkan median harga antar kategori beserta jumlah barisnya.
- Kolom teks: baca contoh isinya, lalu catat informasi apa saja yang dapat dipisahkan.
- Periksa kolom yang membawa informasi serupa, serta perbedaan antara `train` dan `test`.

**3. Data cleaning**
- Tangani hanya masalah yang ditemukan pada EDA.
- Terapkan aturan yang sama pada `train` dan `test`.
- Jangan menghapus baris di `test`. Bila ingin membuang harga yang ekstrem, lakukan hanya pada bagian latih setiap fold dan bandingkan skornya.

**4. Feature engineering**
- Turunkan ide fitur dari temuan EDA, disertai dugaan mengapa fitur itu membantu.
- Pertahankan fitur hanya bila skor CV membaik.

**5. Validasi**
- Gunakan K-Fold dengan 5 fold, `shuffle=True`, dan seed 42.
- Pakai pembagian fold yang sama untuk semua model agar skornya dapat dibandingkan.
- Hitung RMSE bila semua mobil ditebak dengan rata-rata harga data latih. Angka itu menjadi batas yang harus dilewati model.

**6. Preprocessing dan encoding**
- Sesuaikan encoding dan scaling dengan kebutuhan model.
- Kolom kategori dengan banyak nilai unik perlu perlakuan khusus, misalnya menggabungkan kategori yang jarang, memakai dukungan kategori bawaan model, atau target encoding.
- Semua yang belajar dari data, termasuk target encoding, di-`fit` hanya pada bagian latih setiap fold.

**7. Training**
- Mulai dari baseline sederhana, lalu buat satu submission untuk memastikan alurnya berjalan.
- Coba keluarga model lain. Ubah satu hal pada setiap percobaan dan catat skornya.
- Bila mencoba transformasi target (misalnya `log1p`), kembalikan prediksi ke skala harga sebelum menghitung RMSE, lalu bandingkan dengan tanpa transformasi.
- Simpan prediksi OOF dan prediksi test dari setiap model.

**8. Evaluasi**
- Bandingkan skor rata-rata dan simpangan baku antar fold, bukan hanya satu angka.
- Lihat plot prediksi terhadap harga asli dan sebaran residual.
- Cari rentang harga atau kelompok mobil dengan galat terbesar.

**9. Penggabungan dan submission**
- Rata-ratakan prediksi OOF beberapa model (boleh dengan bobot), lalu pastikan RMSE-nya lebih kecil daripada model terbaik.
- Pilih model akhir berdasarkan skor CV, bukan skor publik Kaggle.
- Periksa prediksi yang tidak masuk akal, misalnya harga negatif.
- Cocokkan format file dengan `sample_submission.csv` sebelum mengirim.

**Penutup setiap tahap:** tulis Temuan (dengan angka), Keputusan, dan Alasan.
