# AI Usage Log

**Tim:** Capybara — Elsa Amelia, Risty, Zalfa Khairunnisa  
**Periode:** 19–20 Desember 2026 (M1–M5)

## Catatan penggunaan AI

AI digunakan sebagai pendamping pembelajaran dan pengerjaan proyek untuk membantu memahami konsep, menyusun dan memperbaiki kode, mendiskusikan keputusan analisis, serta menyusun draf dokumentasi. Saran AI tidak langsung diterima tanpa pertimbangan. Pengguna menjalankan kode dan workflow, membandingkan hasil, serta mengajukan pertanyaan ketika metode atau interpretasi belum dipahami.

Catatan ini merangkum konsultasi yang memiliki tujuan serupa. Prompt merupakan ringkasan, tidak bukan kutipan persis; rentang tanggal digunakan ketika tanggal masing-masing konsultasi tidak dapat dipastikan.

| # | Tanggal | Anggota | Alat | Tujuan | Prompt utama (ringkas) | Bagian yang dihasilkan / diubah | Diverifikasi? |
|---|---------|---------|------|--------|------------------------|----------------------------------|---------------|
| 1 | 19/12/2026 (M1) | Elsa Amelia | ChatGPT | Pemilihan dataset dan perencanaan proyek | Bantu menilai kesesuaian dataset Kaggle serta menyusun pertanyaan analisis sesuai panduan. | Pertimbangan dataset diabetes (tidak digunakan), pemilihan dataset akhir, draf proposal, README, dan kamus data. | Sebagian — sumber dan struktur dataset diperiksa, lalu pertanyaan disesuaikan dengan kolom yang tersedia. |
| 2 | 19/12/2026 (M2) | Elsa Amelia | ChatGPT | Diagnosis kualitas data | Pandu penyesuaian path, kode pemeriksaan lima dimensi kualitas, dan penafsiran hasil. | `01_quality.ipynb` dan draf narasi untuk laporan kualitas data. | Ya untuk hasil pemeriksaan — kode dijalankan di Colab; ditemukan 375 sel kosong, 0 duplikasi, dan tidak ada pelanggaran rentang yang diperiksa. |
| 3 | 19–20/12/2026 (M2) | Elsa Amelia | ChatGPT | Cleaning dan validasi | Diskusikan dugaan MCAR, pilihan imputasi, serta cara membersihkan dan memvalidasi data. | `02_cleaning.ipynb`, `data_bersih.csv`, dan draf `cleaning_log.md`. Opsi menghapus baris kosong tidak dipilih. | Ya untuk hasil cleaning — 5.000 baris dan 8 kolom dipertahankan, 375 sel kosong menjadi 0; keputusan imputasi didasarkan pada median dan tujuan AI. MCAR tetap merupakan dugaan. |
| 4 | 19–20/12/2026 (M3) | Elsa Amelia | ChatGPT | Analisis univariat | Bantu memahami statistik deskriptif, histogram, box plot, distribusi, outlier, dan frekuensi kategori. | Kode, grafik, tabel keputusan outlier, dan draf interpretasi `03_univariate.ipynb`. | Ya — hasil kode dan grafik diperiksa, jumlah outlier dan distribusi kategori dibandingkan dengan output. Nilai ekstrem yang masih wajar dipertahankan. |
| 5 | 19–20/12/2026 (M3) | Elsa Amelia | ChatGPT | Analisis hubungan variabel numerik | Jelaskan Pearson dan Spearman serta bantu membuat heatmap dan scatter plot yang sesuai. | Kode, grafik, dan interpretasi korelasi `04_multivariate.ipynb`. | Ya — Pearson durasi belajar dan durasi AI terhadap nilai ujian masing-masing 0,808 dan 0,145; pola scatter plot ditinjau. Pemilihan metode turut didiskusikan. |
| 6 | 19–20/12/2026 (M3) | Elsa Amelia | ChatGPT | Analisis kategorikal dan multivariat | Jelaskan crosstab, Cramér's V, p-value, faceting, dan kandidat perancu; bantu memperbaiki galat indentasi. | Kode, grafik per kelompok, dan draf jawaban analisis `04_multivariate.ipynb`. | Ya untuk angka — crosstab, V 0,171, dan output faceting diperiksa; pengguna mengulang eksekusi setelah koreksi kode. Status perancu belum terbukti secara kausal. |
| 7 | 19–20/12/2026 (M4–M5) | Elsa Amelia | ChatGPT | Analisis regresi | Bantu memahami regresi linear, R², residual, Q–Q plot, serta pemilihan analisis lanjutan yang relevan. | Kode, grafik diagnostik, dan draf kesimpulan `05_advanced.ipynb`; clustering dan PCA tidak dipertahankan. | Ya untuk hasil eksekusi — slope 5,3993 dan R² 0,652 sesuai output; grafik diagnostik diperiksa secara visual. Hasil bukan bukti sebab-akibat. |
| 8 | 20/12/2026 (M4) | Elsa Amelia | ChatGPT | Instruksi untuk workflow KNIME | Pandu konfigurasi node cleaning, statistik, korelasi, visualisasi, serta penanganan error Statistics dan component. | Workflow KNIME, konfigurasi path, metanode/component, dan panduan ekspor serta penyimpanan ke GitHub. | Ya untuk eksekusi lokal — workflow dijalankan kembali; statistik dan korelasi utama sesuai dengan Colab. |
| 9 | 20/12/2026 (M4) | Elsa Amelia | ChatGPT | Perbandingan Python dan KNIME | Bantu menyusun narasi  catatan perbandingan berdasarkan keluaran kedua alat. | Catatan Perbandingan Python dan KNIME. | Ya untuk angka pembanding — keluaran kedua alat dicocokkan hingga tiga desimal; tidak semua metode Python direplikasi di KNIME. |
| 10 | 20/12/2026 (M5) | Elsa Amelia | ChatGPT | merapikan narasi kalimat laporan | Bantu menyusun laporan akhir, grafik, dan catatan penggunaan AI berdasarkan hasil yang telah dijalankan. | Draf narasi laporan akhir dan ringkasan AI Usage Log. | Sebagian — angka dicocokkan dengan hasil analisis yang tersedia; peninjauan akhir narasi oleh kami atau tim. |

## Pembagian peran dalam penyelesaian proyek


- **Elsa Amelia:** koordinasi pengerjaan, penyiapan dan analisis data di Colab, konfigurasi workflow KNIME, serta peninjauan hasil dan penyusunan laporan.
- **Risty:** pemeriksaan kesesuaian angka dan tabel perbandingan Python–KNIME terhadap hasil yang tersedia.
- **Zalfa Khairunnisa:** dokumentasi visualisasi dan pemeriksaan kelengkapan serta tata letak laporan dan lampiran.


## Verifikasi

Setiap angka, grafik, dan klaim harus dapat direproduksi dari kode atau workflow tim. Penggunaan AI diperbolehkan sesuai kebijakan mata kuliah dan tidak menggantikan tanggung jawab anggota untuk memeriksa dan memahami pekerjaan. Sesuai ketentuan dosen, AI tidak boleh digunakan saat kuis, tes UTS, atau oral defense.

