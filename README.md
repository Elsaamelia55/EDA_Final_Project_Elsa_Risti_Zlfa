# Analisis Eksploratif Kebiasaan Belajar dan Penggunaan AI dalam Kaitannya dengan Performa Akademik Mahasiswa

> Project Exploratory Data Analysis · KMTI21133 · Prodi Teknik Informatika STT-NF  
> Semester Ganjil 2026/2027

## Tim

**Nama tim: Capybara**

| Nama | NIM | Peran utama |
|---|---|---|
| Elsa Amelia | 0110223288 | Koordinasi pengerjaan, analisis data Python, workflow KNIME, dan penyusunan laporan |
| Risty | 0110223294 | Pemeriksaan kesesuaian angka dan tabel perbandingan Python–KNIME |
| Zalfa Khairunnisa | 0110223269 | Dokumentasi visualisasi serta pemeriksaan kelengkapan dan tata letak laporan |

### Pembagian peran per milestone

Tabel berikut merupakan rencana rotasi peran dalam proposal M1, sesuai template dosen.

| Milestone | Koordinator | Data engineer | Analis | Penulis / visual |
|---|---|---|---|---|
| M1 | Elsa | Risty | Zalfa | Elsa |
| M2 | Risty | Zalfa | Elsa | Risty |
| M3 | Zalfa | Elsa | Risty | Zalfa |
| M4 | Elsa | Risty | Zalfa | Elsa |
| M5 | Risty | Zalfa | Elsa | Risty |



## Latar belakang

Performa akademik mahasiswa dapat ditinjau melalui beberapa aspek, seperti durasi belajar, tingkat kehadiran, durasi tidur, dan pencapaian akademik sebelumnya. Penggunaan Artificial Intelligence (AI) juga memberikan alternatif untuk menunjang pembelajaran, antara lain membantu memahami konsep, merangkum informasi, dan menyelesaikan tugas.

Proyek ini bertujuan mengeksplorasi pola hubungan kebiasaan belajar dan penggunaan AI dengan nilai ujian akhir pada dataset Student Study Habits & AI Impact on Grades. Analisis menggunakan Python melalui Google Colab dan KNIME untuk memeriksa kualitas data, memahami distribusi, mengeksplorasi hubungan antarvariabel, serta membandingkan hasil kedua alat. Temuan dapat menjadi bahan pembelajaran EDA dan dasar merumuskan hipotesis untuk penelitian pendidikan berikutnya.

## Pertanyaan analisis

1. **Pertanyaan payung:** Bagaimana hubungan kebiasaan belajar dan penggunaan AI dengan nilai ujian akhir mahasiswa?
2. **Pertanyaan turunan:** Bagaimana hubungan durasi belajar, tingkat kehadiran, durasi tidur, dan IPK sebelumnya dengan nilai ujian akhir mahasiswa?
3. **Pertanyaan turunan:** Bagaimana pola hubungan durasi dan tujuan penggunaan AI dengan nilai ujian akhir mahasiswa?

## Data

| Atribut | Keterangan |
|---|---|
| **Sumber** | eng. Ammar Atef, Kaggle — [Student Study Habits & AI Impact on Grades](https://www.kaggle.com/datasets/engammaratef/student-study-habits-and-ai-impact-on-grades) |
| **Lisensi** | [CC0: Public Domain](https://creativecommons.org/publicdomain/zero/1.0/) (berdasarkan dokumentasi sumber pada M1) |
| **Periode pengamatan** | Tidak ditetapkan pada dataset |
| **Ukuran data awal** | 5.000 baris × 8 kolom |
| **Ukuran data bersih** | 5.000 baris × 8 kolom |
| **Tanggal unduh** | Tanggal persis belum tercatat; data telah digunakan pada pengerjaan M1 tanggal 19 Desember 2026. |
| **Jenis data** | Data simulasi |
| **Berkas mentah** | [student_study_habits_ai_impact.csv](data/raw/student_study_habits_ai_impact.csv) |
| **Berkas bersih** | [data_bersih.csv](data/processed/data_bersih.csv) |

Kamus data lengkap: [data_dictionary.md](data_dictionary.md).

### Penanganan data pribadi

| Kolom | Kategori data pribadi | Tindakan |
|---|---|---|
| Student_ID | Bukan identitas individu nyata | Dipertahankan untuk pemeriksaan keunikan, tidak digunakan sebagai variabel analisis statistik. |
| Study_Hours_Per_Day | Tidak | Dipertahankan. |
| Attendance_Percentage | Tidak | Dipertahankan. |
| AI_Tools_Usage_Hours | Tidak | Dipertahankan. |
| AI_Usage_Purpose | Tidak | Dipertahankan. |
| Sleep_Hours_Per_Night | Tidak | Dipertahankan. |
| Previous_GPA | Tidak | Dipertahankan. |
| Final_Exam_Score | Tidak | Dipertahankan. |

Dataset tidak memuat nama, alamat, atau pengenal individu nyata. Student_ID adalah kode unik dalam data simulasi. Karena itu, tidak diperlukan anonimisasi tambahan.

### Ringkasan kualitas dan penyiapan data (M2)

| Indikator | Sebelum cleaning | Sesudah cleaning |
|---|---:|---:|
| Jumlah baris | 5.000 | 5.000 |
| Jumlah kolom | 8 | 8 |
| Nilai kosong (sel) | 375 | 0 |
| Baris duplikat | 0 | 0 |

Sebanyak 375 sel kosong ditangani tanpa menghapus baris. Durasi penggunaan AI yang kosong pada kategori Not Used diisi 0 (14 sel), sedangkan 61 sel kosong durasi AI lainnya diisi dengan median berdasarkan tujuan penggunaan. Empat variabel numerik lainnya masing-masing memiliki 75 sel kosong dan diisi menggunakan median kolom. Nilai ekstrem yang masih berada dalam rentang valid dipertahankan. Keputusan lengkap didokumentasikan dalam [cleaning_log.md](cleaning_log.md).

## Struktur repositori

```text
README.md                  informasi proyek dan panduan eksekusi
requirements.txt           dependensi Python
data_dictionary.md         kamus data
cleaning_log.md             catatan keputusan pembersihan
AI_usage_log.md            catatan penggunaan AI generatif
.gitignore                 pengaturan berkas Git
data/
├── raw/
│   └── student_study_habits_ai_impact.csv
└── processed/
    └── data_bersih.csv
notebooks/
├── 01_quality.ipynb
├── 02_cleaning.ipynb
├── 03_univariate.ipynb
├── 04_multivariate.ipynb
└── 05_advanced.ipynb
knime/                     workflow .knwf (M4)
reports/                   laporan M2, perbandingan M4, kamus data, dan laporan akhir M5
└── figures/               dokumentasi visualisasi dan screenshot
```

Slide presentasi akhir ditempatkan di `reports/` setelah selesai.

## Cara menjalankan

### 1. Python (JupyterLab)

Clone repositori, buat environment, dan pasang dependensi.

```bash
git clone https://github.com/Elsaamelia55/EDA_Final_Project_Elsa_Risti_Zlfa.git
cd EDA_Final_Project_Elsa_Risti_Zlfa
python -m venv .venv
```

Aktifkan environment sesuai sistem operasi:

**Windows (Command Prompt)**

```cmd
.venv\Scripts\activate
```

**Linux/macOS**

```bash
source .venv/bin/activate
```

Kemudian jalankan:

```bash
pip install -r requirements.txt
jupyter lab
```

Buka notebook melalui folder `notebooks/`. Pastikan konfigurasi path pada sel awal sesuai direktori kerja: `AKAR = Path('..')` jika direktori kerja adalah `notebooks/`, atau `AKAR = Path('.')` jika direktori kerja adalah root repositori. Gunakan path relatif dan jangan mengubah dataset mentah.

### 2. Google Colab

Metode yang digunakan selama proyek adalah membuka notebook dari GitHub dan menyiapkan dataset pada runtime Colab. Untuk menjalankan ulang:

1. Buka notebook melalui menu GitHub di Google Colab.
2. Siapkan struktur folder proyek di runtime, termasuk `data/raw/`, `data/processed/`, dan `reports/figures/`. Dataset mentah ditempatkan di `data/raw/`, bukan di folder acak.
3. Jalankan `01_quality.ipynb` dan `02_cleaning.ipynb`. Pastikan hasil cleaning tersimpan sebagai `data/processed/data_bersih.csv`.
4. Untuk `03_univariate.ipynb` sampai `05_advanced.ipynb`, gunakan dataset bersih hasil langkah sebelumnya. Jika runtime berbeda atau telah direset, unggah kembali data yang diperlukan ke folder yang sesuai.
5. Periksa konfigurasi `AKAR`, `RAW`, `PROCESSED`, dan `FIGURES` pada sel awal agar sesuai dengan struktur folder runtime. Gunakan `Path('.')` bila direktori kerja merupakan root proyek.
6. Lakukan Restart & Run All setelah data dan path siap; cocokkan hasil utama dengan laporan.

### 3. Urutan notebook

| Notebook | Input | Hasil utama |
|---|---|---|
| [01_quality.ipynb](notebooks/01_quality.ipynb) | Data mentah | Diagnosis lima dimensi kualitas data |
| [02_cleaning.ipynb](notebooks/02_cleaning.ipynb) | Data mentah | Pembersihan, validasi, dan penyimpanan data bersih |
| [03_univariate.ipynb](notebooks/03_univariate.ipynb) | Data bersih | Statistik deskriptif, histogram, box plot, analisis outlier, dan kategori |
| [04_multivariate.ipynb](notebooks/04_multivariate.ipynb) | Data bersih | Pearson dan Spearman, scatter plot, crosstab, Cramér's V, faceting, serta kandidat perancu |
| [05_advanced.ipynb](notebooks/05_advanced.ipynb) | Data bersih | Regresi linear sederhana, visualisasi garis regresi, dan pemeriksaan residual |

Clustering dan PCA tidak dipertahankan karena tidak sesuai dengan fokus pertanyaan analisis tentang hubungan variabel dengan nilai ujian.

### 4. KNIME Analytics Platform

1. Unduh berkas workflow `.knwf` dari [folder knime](knime/).
2. Impor workflow melalui **File → Import KNIME Workflow**, atau menu impor yang tersedia pada versi KNIME yang digunakan.
3. Periksa CSV Reader. Workflow menggunakan dataset **mentah** dan menempatkan salinannya pada current workflow data area; pastikan berkas CSV tersedia dengan nama yang benar.
4. Jalankan workflow dari awal. Tiga kelompok node utama adalah **Data Preparation**, **Analisis Univariat**, dan **Analisis Bivariat**.
5. Periksa jumlah baris, nilai kosong, statistik deskriptif, dan hasil Linear Correlation.

Workflow mereplikasi keputusan cleaning, statistik, visualisasi utama, dan korelasi Pearson dari Python. Eksekusi lokal telah berhasil; pengujian lintas komputer masih perlu dilakukan.

## Temuan utama

1. **Durasi belajar memiliki hubungan positif paling kuat dengan nilai ujian akhir.** Korelasi Pearson sebesar **0,808** (Spearman 0,792). Regresi linear sederhana menghasilkan R² = **0,652**, sehingga sekitar 65,2% variasi nilai dalam dataset dijelaskan oleh model durasi belajar.
2. **Durasi penggunaan AI memiliki hubungan positif yang lemah dengan nilai ujian akhir.** Pearson sebesar **0,145** (Spearman 0,153); durasi penggunaan AI saja tidak cukup untuk menjelaskan variasi nilai ujian.
3. **Tujuan penggunaan AI memberikan konteks tambahan.** Kelompok Concept Understanding memiliki rata-rata nilai ujian tertinggi (72,84), sedangkan Direct Assignment Solving terendah (65,69). Asosiasi tujuan penggunaan AI dengan kategori nilai ujian lemah (Cramér's V = 0,171).
4. **Hasil Python dan KNIME konsisten pada indikator yang dibandingkan.** Sebanyak 12 indikator pada catatan perbandingan M4 sesuai pada presisi tiga desimal, termasuk statistik deskriptif dan korelasi Pearson.

Temuan lengkap dan rekomendasi tersedia dalam [Laporan Akhir EDA](reports/Laporan_Akhir_EDA_Capybara.pdf). Seluruh hubungan ditafsirkan secara eksploratif, bukan sebagai hubungan sebab-akibat.

## Keterbatasan

- **Cakupan:** Data berasal dari simulasi, tidak dari pengamatan mahasiswa nyata pada institusi atau periode tertentu. Temuan tidak dapat digeneralisasikan langsung ke populasi mahasiswa.
- **Kualitas data:** Imputasi 375 sel kosong menggantikan nilai yang tidak diketahui dengan estimasi. Mekanisme MCAR belum terbukti, dan imputasi dapat memengaruhi variasi serta hubungan antarvariabel.
- **Definisi variabel:** Periode pengukuran durasi AI tidak disebutkan; satu record kategori Summarization memiliki durasi AI nol yang penyebabnya belum diketahui.
- **Kesimpulan:** Nilai ujian pada data simulasi dibangkitkan dengan melibatkan variabel lain. Regresi sederhana tidak mengendalikan faktor lain dan nilai dugaan dapat melampaui batas 100. Korelasi maupun asosiasi tidak membuktikan hubungan kausal.
- **Cakupan perbandingan:** KNIME tidak mereplikasi seluruh metode Python; Spearman, asosiasi kategorikal, faceting, dan regresi tidak termasuk dalam perbandingan lintas alat.

## Catatan

- Penggunaan AI generatif, cara verifikasi, dan pembagian tanggung jawab didokumentasikan di [AI_usage_log.md](AI_usage_log.md).
- Keputusan pembersihan dicatat di [cleaning_log.md](cleaning_log.md).
- Data mentah dipertahankan dan tidak ditimpa oleh hasil cleaning.
- Angka utama laporan telah dicocokkan dengan keluaran Colab dan KNIME yang tersedia. Grafik laporan dibuat kembali dari CSV mengikuti keputusan cleaning; kesesuaian dengan eksekusi ulang notebook serta reproduksi pada komputer lain masih perlu diverifikasi.
- Pemeriksaan akhir versi dependensi, path relatif, kontribusi anggota, dan pengujian lintas komputer dilakukan sebelum pengumpulan dan pemberian tag `m5`.
