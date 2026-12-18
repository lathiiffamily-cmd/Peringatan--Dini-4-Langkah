# Peringatan Dini 4 Langkah Kebakaran Gambut (NIM akhir 321)

- **Nama:** Lathif
- **NIM:** (H243600321Konsep: **Peringatan Dini 4 Langkah**, sasaran: Pengelola / BPBD)
- **Mata Kuliah:** Sistem Informasi Kehutanan (TRPL, Politeknik Pertanian Negeri Samarinda)

## Fitur Utama
- **Linimasa & Banner Peringatan 4 Langkah:** Menampilkan status risiko `h+1` sampai `h+4` beserta banner level tertinggi dan rekomendasi tindakan.
- **Data & Imputasi (W1–W2):** Memuat dataset harian Sabangau (`sabangau_sample_3.csv` / `sabangau_sample.csv`), menandai titik data hilang, serta membandingkan **Interpolasi Linier** dan **Moving Average (window 5)**.
- **Evaluasi Imputasi (W3):** Menyembunyikan acak ~10% nilai valid dan menghitung RMSE serta MAPE tiap variabel.
- **Proyeksi Sederhana (W4):** Regresi linier dari 14 titik terakhir muka air tanah (`WT`) untuk `h=4` langkah ke depan.
- **Klasifikasi Risiko (W5):** Empat kelas berbasis ambang kritis **PP No. 57 Tahun 2016** (`-0,4 m`): Rendah (`> -0,2 m`), Sedang (`-0,4 m` s.d. `-0,2 m`), Tinggi (`-0,6 m` s.d. `-0,4 m`), dan Ekstrem (`<= -0,6 m`).
- **Bonus:** Unggah CSV sendiri dan ekspor hasil proyeksi ke CSV.

## Cara Menjalankan
1. Simpan sejajar di root folder: `index.html`, `style.css`, `app.js`, `README.md`, dan file CSV (`sabangau_sample_3.csv` atau `sabangau_sample.csv`).
2. Jalankan server lokal (misalnya `python -m http.server 5500` atau Live Server), lalu buka `http://127.0.0.1:5500/index.html`.
3. Push ke repositori GitHub publik dan import ke Vercel Hobby.

## Tangkapan Layar
![Grafik Deret Waktu & Imputasi (W1 & W2)](screenshots/bagian1.png)
![valuasi Akurasi Imputasi ~10% Titik Tersembunyi (W3), Proyeksi Muka Air Tanah h=4 (W4) & Aturan Klasifikasi Risiko & Tindakan (W5)](screenshots/bagian2.png)
![Tabel Data Pengamatan (W1) & Metodologi dan Keterbatasan (W6)](screenshots/bagian3.png)

## Ringkasan Evaluasi, Aturan Risiko & Keterbatasan
- **Metode imputasi terbaik:** Ditentukan otomatis di tabel evaluasi aplikasi berdasarkan perbandingan RMSE/MAPE ~10% titik tersembunyi (isi dengan angka hasil uji terakhir di browser/tangkapan layar sebelum kumpul).
- **Aturan klasifikasi risiko & rekomendasi:** Mengacu pada ambang muka air tanah `-0,4 m` (PP No. 57/2016) dengan tindakan bertingkat dari pemantauan rutin hingga aktivasi posko BPBD dan pembasahan darurat.
- **Keterbatasan:** Aplikasi statis ini merupakan purwarupa akademik UAS dan **bukan alat peringatan dini resmi**.

## Sumber & Pustaka
- Mahdiyasa et al. (2025), *Ecological Informatics*, doi:10.1016/j.ecoinf.2025.103532.
- Taufik et al. (2022), *Agricultural and Forest Meteorology*; baseline `peatfr` (`github.com/mellygsIn/peatfr`).
- Syam'ani (2025), *Pemrosesan Citra Penginderaan Jauh Berbasis Python dan Google Earth Engine, Vol. 1: Fundamentals* (ULM Press).
- Chart.js & PapaParse (via CDN).
```[cite: 12, 13, 14, 15]

Sebelum dikumpulkan ke Edlink (batas **18 Desember 2026, 24.00 WITA**), tambahkan tangkapan layar aplikasi di bagian README bila diperlukan[cite: 12, 15].
