# Latihan 1: Klasifikasi Status Akademik Mahasiswa

## 1. Dataset

| Hal | Keterangan |
|---|---|
| Kompetisi | [Playground Series S4E6](https://www.kaggle.com/competitions/playground-series-s4e6) |
| Arti kode kolom | [Data asal di UCI](https://archive.ics.uci.edu/dataset/697) |
| Satu baris | Satu mahasiswa |
| Target | `Target`: `Graduate`, `Enrolled`, atau `Dropout` pada akhir masa studi normal |
| Metrik | Accuracy |
| File | `train.csv` (sekitar 76.500 baris), `test.csv`, `sample_submission.csv` |

**Kelompok kolom (36 fitur)**

| Kelompok | Kolom |
|---|---|
| Pendaftaran dan pendidikan sebelumnya (7) | `Application mode`, `Application order`, `Course`, `Daytime/evening attendance`, `Previous qualification`, `Previous qualification (grade)`, `Admission grade` |
| Hasil semester 1 dan 2 (12) | `Curricular units 1st sem` dan `Curricular units 2nd sem`, masing-masing dengan akhiran `(credited)`, `(enrolled)`, `(evaluations)`, `(approved)`, `(grade)`, `(without evaluations)` |
| Demografi (7) | `Marital status`, `Nacionality`, `Gender`, `Age at enrollment`, `International`, `Displaced`, `Educational special needs` |
| Keluarga (4) | `Mother's qualification`, `Father's qualification`, `Mother's occupation`, `Father's occupation` |
| Keuangan (3) | `Debtor`, `Tuition fees up to date`, `Scholarship holder` |
| Ekonomi makro (3) | `Unemployment rate`, `Inflation rate`, `GDP` |

**Perhatikan:**

- Sebagian angka adalah kode kategori. `Course` 9500 berarti Nursing, bukan nilai yang lebih besar dari 9119.
- `Nacionality` memang tertulis demikian. Salin nama kolom dari output.
- Data Kaggle bersifat sintetis. Cocokkan nama kolom, jumlah baris, dan nilai kosong saat data dimuat.

## 2. Instalasi environment

Jalankan di Anaconda Prompt, dari folder yang berisi `requirements.txt`:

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
- Pisahkan `id` dan `Target` dari fitur.

**2. EDA**
- Periksa jumlah baris, tipe kolom, nilai kosong, duplikat, dan nilai yang tidak masuk akal.
- Hitung proporsi setiap kelas. Proporsi kelas terbanyak menjadi skor minimal yang harus dilewati model.
- Tentukan kolom yang benar-benar numerik dan kolom yang berupa kode kategori.
- Kolom numerik: bandingkan selisih rata-rata antar kelas dengan simpangan bakunya.
- Kolom kategori: bandingkan proporsi kelas di setiap kategori dengan proporsi seluruh data, dan perhatikan jumlah barisnya.
- Periksa kolom yang membawa informasi serupa, serta perbedaan antara `train` dan `test`.

**3. Data cleaning**
- Tangani hanya masalah yang ditemukan pada EDA.
- Bila data bersih, tuliskan bahwa tidak ada tindakan beserta buktinya.

**4. Feature engineering**
- Turunkan ide fitur dari temuan EDA, disertai dugaan mengapa fitur itu membantu.
- Pertahankan fitur hanya bila skor CV membaik.

**5. Validasi**
- Gunakan Stratified K-Fold dengan 5 fold dan seed 42.
- Pakai pembagian fold yang sama untuk semua model agar skornya dapat dibandingkan.

**6. Preprocessing dan encoding**
- Sesuaikan encoding dan scaling dengan kebutuhan model.
- Lakukan `fit` hanya pada bagian latih setiap fold agar tidak terjadi kebocoran.

**7. Training**
- Mulai dari baseline sederhana, lalu buat satu submission untuk memastikan alurnya berjalan.
- Coba keluarga model lain. Ubah satu hal pada setiap percobaan dan catat skornya.
- Simpan prediksi OOF dan prediksi test dari setiap model.

**8. Evaluasi**
- Bandingkan skor rata-rata dan simpangan baku antar fold, bukan hanya satu angka.
- Lihat confusion matrix untuk menemukan kelas yang paling sering tertukar.

**9. Penggabungan dan submission**
- Gabungkan prediksi OOF beberapa model, lalu pastikan hasilnya lebih baik daripada model terbaik.
- Pilih model akhir berdasarkan skor CV, bukan skor publik Kaggle.
- Cocokkan format file dengan `sample_submission.csv` sebelum mengirim.

**Penutup setiap tahap:** tulis Temuan (dengan angka), Keputusan, dan Alasan.
