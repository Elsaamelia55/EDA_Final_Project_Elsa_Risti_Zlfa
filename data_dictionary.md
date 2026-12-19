# Kamus Data

Sumber data : eng. Ammar Atef, Kaggle — [Student Study Habits & AI Impact on Grades](https://www.kaggle.com/datasets/engammaratef/student-study-habits-and-ai-impact-on-grades)  
Lisensi     : CC0: Public Domain  
Berkas      : `data/raw/student_study_habits_ai_impact.csv`  
Jumlah baris: 5.000 · Jumlah kolom: 8  
Diunduh     : [Isi sesuai tanggal pengunduhan dataset]

## Daftar variabel

| Nama kolom | Tipe | Satuan | Deskripsi | Nilai yang mungkin | Data pribadi? | Sumber |
|------------|------|--------|-----------|--------------------|---------------|--------|
| Student_ID | String (identifier) | — | Kode unik untuk membedakan setiap record mahasiswa simulasi. | S00001–S05000; unik. | tidak | CSV Kaggle |
| Study_Hours_Per_Day | Float (numerik kontinu) | jam/hari | Durasi belajar mahasiswa dalam satu hari. | 0–11,57 (rentang teramati); dapat kosong. | tidak | CSV Kaggle |
| Attendance_Percentage | Float (numerik kontinu) | % | Persentase kehadiran mahasiswa dalam kegiatan pembelajaran. | 0–100 secara konseptual; rentang teramati 40–100; dapat kosong. | tidak | CSV Kaggle |
| AI_Tools_Usage_Hours | Float (numerik kontinu) | jam | Durasi penggunaan perangkat atau aplikasi AI. | 0–6 (rentang teramati); dapat kosong. | tidak | CSV Kaggle |
| AI_Usage_Purpose | String (kategorikal nominal) | — | Tujuan penggunaan AI dalam kegiatan pembelajaran. | Not Used, Concept Understanding, Summarization, Direct Assignment Solving. | tidak | CSV Kaggle |
| Sleep_Hours_Per_Night | Float (numerik kontinu) | jam/malam | Durasi tidur mahasiswa dalam satu malam. | 4–10 (rentang teramati); dapat kosong. | tidak | CSV Kaggle |
| Previous_GPA | Float (numerik) | skala 4 | Indeks prestasi kumulatif (IPK) sebelumnya. | 2–4 (rentang teramati); dapat kosong. | tidak | CSV Kaggle |
| Final_Exam_Score | Float (numerik) | skala 0–100 | Nilai ujian akhir mahasiswa yang menjadi variabel utama analisis. | 32,2–100 (rentang teramati). | tidak | CSV Kaggle |

## Tindakan penanganan data pribadi

| Kolom | Kategori | Tindakan | Alasan |
|-------|----------|----------|--------|
| Student_ID | tidak | Dipertahankan untuk pemeriksaan keunikan; tidak digunakan dalam analisis statistik. | Kode merupakan identitas sintetis dan tidak terhubung dengan identitas individu nyata. |
| Study_Hours_Per_Day | tidak | Dipertahankan. | Durasi belajar hasil simulasi. |
| Attendance_Percentage | tidak | Dipertahankan. | Persentase kehadiran hasil simulasi. |
| AI_Tools_Usage_Hours | tidak | Dipertahankan. | Durasi penggunaan AI hasil simulasi. |
| AI_Usage_Purpose | tidak | Dipertahankan. | Kategori tujuan penggunaan AI hasil simulasi. |
| Sleep_Hours_Per_Night | tidak | Dipertahankan. | Durasi tidur hasil simulasi. |
| Previous_GPA | tidak | Dipertahankan. | Nilai IPK hasil simulasi. |
| Final_Exam_Score | tidak | Dipertahankan. | Nilai ujian akhir hasil simulasi. |

Dataset tidak memuat data pribadi individu nyata karena seluruh record dihasilkan secara sintetis. Oleh karena itu, tindakan anonimisasi tambahan tidak diperlukan selama tidak terdapat penggabungan dengan data identitas individu nyata.

## Catatan tambahan

- Satu baris merepresentasikan satu record mahasiswa simulasi. Dataset bukan hasil survei terhadap mahasiswa nyata dan tidak memiliki periode pengamatan empiris.
- Rentang teramati merujuk pada nilai minimum dan maksimum dalam CSV awal, bukan batas validitas mutlak.
- Terdapat 375 sel kosong pada lima variabel numerik, masing-masing 75 sel (1,5% dari jumlah baris). Menurut deskripsi pembuat dataset, nilai kosong tersebut sengaja diperkenalkan dalam proses pembuatan data. Penanganannya dibahas pada M2.
- Deskripsi dataset tidak menetapkan periode pengukuran durasi penggunaan AI secara eksplisit. Satuan dicatat sebagai jam tanpa mengasumsikan periode harian.
- Nilai ujian akhir dihasilkan melalui formula simulasi yang memasukkan beberapa variabel lain. Hubungan statistik tidak dapat diperlakukan sebagai bukti empiris atau hubungan sebab-akibat terhadap mahasiswa nyata.
- Sumber seluruh variabel adalah file CSV yang disebutkan di bagian identitas dataset.
