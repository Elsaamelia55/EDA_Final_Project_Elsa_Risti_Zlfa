# Analisis Eksploratif Kebiasaan Belajar dan Penggunaan AI dalam Kaitannya dengan Performa Akademik Mahasiswa

> Project Exploratory Data Analysis · KMTI21133 · Prodi Teknik Informatika STT-NF
> Semester Ganjil 2026/2027

## Tim

| Nama | NIM | Peran utama |
|------|-----|-------------|
| Elsa Amelia | 0110223288 | Koordinator |
| Risty | 0110223294 | Data engineer pada M1 |
| Zalfa Khairunnisa | 0110223269 | Analis pada M1 |

### Pembagian peran per milestone

Peran bergilir setiap milestone. Isi tabel ini dan perbarui setiap kali berganti.

| Milestone | Koordinator | Data engineer | Analis | Penulis / visual |
|-----------|-------------|---------------|--------|------------------|
| M1        | Elsa        | Risty         | Zalfa  | Elsa             |
| M2        | Risty       | Zalfa         | Elsa   | Risty            |
| M3        | Zalfa       | Elsa          | Risty  | Zalfa            |
| M4        | Elsa        | Risty         | Zalfa  | Elsa             |
| M5        | Risty       | Zalfa         | Elsa   | Risty            |

## Latar belakang

Performa akademik mahasiswa dapat ditinjau melalui berbagai aspek, seperti durasi belajar, tingkat kehadiran, durasi tidur, dan pencapaian akademik sebelumnya. Penggunaan Artificial Intelligence (AI) juga memberikan alternatif untuk menunjang pembelajaran, seperti membantu memahami konsep materi, merangkum informasi, dan menyelesaikan tugas.

Proyek ini bertujuan mengeksplorasi pola hubungan kebiasaan belajar dan penggunaan AI dengan nilai ujian akhir pada dataset Student Study Habits & AI Impact on Grades. Analisis menggunakan Python dan KNIME untuk memeriksa kualitas data, memahami distribusi variabel, mengeksplorasi hubungan antarvariabel, serta membandingkan hasil kedua pendekatan. Hasil proyek ditujukan untuk pembelajaran EDA dalam konteks pendidikan, bukan sebagai bukti empiris mengenai mahasiswa nyata.

## Pertanyaan analisis

1. Pertanyaan payung: Bagaimana hubungan kebiasaan belajar dan penggunaan AI dengan nilai ujian akhir mahasiswa?
2. Pertanyaan turunan: Bagaimana hubungan durasi belajar, tingkat kehadiran, durasi tidur, dan IPK sebelumnya dengan nilai ujian akhir mahasiswa?
3. Pertanyaan turunan: Bagaimana pola hubungan durasi dan tujuan penggunaan AI dengan nilai ujian akhir mahasiswa?

## Data

| | |
|---|---|
| Sumber | eng. Ammar Atef, Kaggle  [Student Study Habits & AI Impact on Grades](https://www.kaggle.com/datasets/engammaratef/student-study-habits-and-ai-impact-on-grades) |
| Lisensi | [CC0: Public Domain](https://creativecommons.org/publicdomain/zero/1.0/) |
| Periode | Tidak tersedia karena dataset merupakan hasil simulasi. |
| Ukuran | 5.000 baris × 8 kolom |
| Tanggal unduh | 30 November |

Kamus data lengkap: [`data_dictionary.md`](data_dictionary.md)

### Penanganan data pribadi

| Kolom | Kategori | Tindakan |
|-------|----------|----------|
| Student_ID | tidak  | Dipertahankan untuk pemeriksaan keunikan |
| Study_Hours_Per_Day | tidak | Dipertahankan. |
| Attendance_Percentage | tidak | Dipertahankan. |
| AI_Tools_Usage_Hours | tidak | Dipertahankan. |
| AI_Usage_Purpose | tidak | Dipertahankan. |
| Sleep_Hours_Per_Night | tidak | Dipertahankan. |
| Previous_GPA | tidak | Dipertahankan. |
| Final_Exam_Score | tidak | Dipertahankan. |

[Bila data tidak memuat data pribadi sama sekali, tuliskan itu secara eksplisit
beserta dasarnya — jangan dikosongkan.]

## Struktur repositori

```
data/raw/          data asli, tidak pernah diubah
data/processed/    hasil pembersihan
notebooks/         01_quality · 02_cleaning · 03_univariate · 04_multivariate · 05_advanced
knime/             workflow .knwf
reports/           laporan, slide, dan figures/
```

## Cara menjalankan

```bash
git clone [URL repositori]
cd [nama-folder]

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter lab
```

Jalankan notebook **berurutan**, dari `01_quality.ipynb` sampai `05_advanced.ipynb`.
Setiap notebook membaca keluaran notebook sebelumnya dari `data/processed`.

Workflow KNIME: buka `knime/[nama].knwf` melalui *File → Import KNIME Workflow*.

## Temuan utama

[Diisi menjelang M5. Tiga sampai lima kalimat, satu per temuan terpenting.]

## Keterbatasan

[Spesifik pada data dan metode tim ini, bukan kalimat umum.]

## Catatan

- Penggunaan AI generatif dicatat di [`AI_usage_log.md`](AI_usage_log.md)
- Riwayat keputusan pembersihan ada di [`cleaning_log.md`](cleaning_log.md)
