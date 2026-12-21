# Cleaning Log

> **Template M2 — Exploratory Data Analysis (KMTI21133).**
> Hapus seluruh teks dalam blok kutip seperti ini sebelum mengumpulkan.
> Berkas ini diletakkan di **akar repositori** dengan nama persis `cleaning_log.md`.


# Cleaning Log

**Tim:** Capybara  
**Dataset:** Student Study Habits and AI Impact on Grades  
**Baris mentah:** 5.000 → **Baris bersih:** 5.000  
**Terakhir diperbarui:** 21 Desember 2026

## Urutan Langkah

| No. | Langkah | Kolom | Baris terdampak | Keputusan | Alasan |
|---|---|---|---:|---|---|
| 1 | Pemeriksaan tipe data | Seluruh kolom | 0 | Pertahankan | Tipe data sudah sesuai dengan karakteristik variabel. |
| 2 | Pemeriksaan konsistensi kategori | Student_ID, AI_Usage_Purpose | 0 | Pertahankan | Tidak ditemukan inkonsistensi penulisan kategori. |
| 3 | Pemeriksaan placeholder | Seluruh kolom | 0 | Pertahankan | Tidak ditemukan placeholder yang diperiksa. |
| 4 | Pemeriksaan duplikasi | Seluruh kolom | 0 | Tidak dihapus | Tidak ditemukan duplikasi baris maupun Student_ID. |
| 5 | Pemeriksaan validitas | Kolom numerik | 0 | Pertahankan | Tidak ditemukan pelanggaran aturan rentang yang diperiksa. |
| 6 | Pengisian durasi AI kategori Not Used | AI_Tools_Usage_Hours | 14 | Isi dengan 0 | Kategori Not Used menunjukkan mahasiswa tidak menggunakan AI. |
| 7 | Imputasi durasi AI | AI_Tools_Usage_Hours | 61 | Median per kategori | Mempertimbangkan perbedaan durasi berdasarkan tujuan penggunaan AI. |
| 8 | Imputasi durasi belajar | Study_Hours_Per_Day | 75 | Median 4,53 | Median relatif tahan terhadap nilai ekstrem. |
| 9 | Imputasi kehadiran | Attendance_Percentage | 75 | Median 81,79 | Mempertahankan record tanpa menghapus informasi lainnya. |
| 10 | Imputasi durasi tidur | Sleep_Hours_Per_Night | 75 | Median 7,00 | Mengurangi pengaruh nilai ekstrem terhadap imputasi. |
| 11 | Imputasi IPK | Previous_GPA | 75 | Median 3,00 | Mempertahankan kelengkapan data tanpa menghapus record. |

Penghapusan baris tidak dipilih karena akan menghilangkan 367 record yang masih memiliki informasi lain. Mekanisme kekosongan diduga MCAR berdasarkan pemeriksaan awal, tetapi belum dapat dipastikan.

## Peta Keputusan Manual

| Nilai asal | Diubah menjadi | Dasar keputusan |
|---|---|---|
| Durasi AI kosong pada kategori Not Used | 0 | Kesesuaian antara tujuan dan durasi penggunaan AI. |

## Yang Sengaja Tidak Diubah

| Masalah | Mengapa dibiarkan | Akibat bagi analisis |
|---|---|---|
| Satu record menggunakan AI tetapi berdurasi 0 | Kemungkinan pembulatan belum dapat dipastikan. | Menjadi keterbatasan analisis durasi AI. |
| Nilai ekstrem yang masih valid | Tidak terdapat bukti bahwa nilai tersebut salah. | Variasi data tetap dipertahankan. |

## Pertanyaan yang Belum Terjawab

- Apakah durasi AI bernilai 0 pada kategori pengguna AI disebabkan oleh pembulatan?
- Apakah mekanisme missing values benar-benar MCAR?

## Dampak Keseluruhan

| Ukuran | Sebelum | Sesudah |
|---|---:|---:|
| Jumlah baris | 5000 | 5000 |
| Jumlah kolom | 8 | 8 |
| Total sel kosong | 375 | 0 |
| Baris duplikat | 0 | 0 |
| Kategori tujuan penggunaan AI | 4 | 4 |
| Rata-rata durasi belajar | 4,5151 | 4,5153 |
| Median durasi belajar | 4,53 | 4,53 |

Imputasi tidak menyebabkan perubahan distribusi yang mencolok pada durasi belajar.

## Reproduktibilitas

- [x] Menggunakan path relatif.
- [x] Pembersihan dilakukan pada salinan data mentah.
- [x] Validasi akhir menggunakan assert dan menunjukkan hasil lulus.
- [x] Dataset bersih tersedia dalam repositori.
- [ ] Restart & Run All pada environment baru belum diverifikasi ulang.
- [ ] Pemeriksaan dengan cek_m2.py belum dikonfirmasi.
ta/processed/`
- [ ] `python cek_m2.py` berjalan tanpa status GAGAL
