# Indeks Ticket Project — Hacienda Del Part

Sistem pelacakan P12–P15. Setiap ticket memuat sub-ticket bernomor agar seluruh pekerjaan dapat dilacak dari awal sampai final. **Status ditentukan dari bukti, bukan dari keberadaan file.**

## Status ticket

| ID | Judul | Pertemuan | Status | Bukti utama | Dependensi |
|---|---|---|---|---|---|
| [P12](P12_DATA_COLLECTION.md) | Pengumpulan Data, Cleaning, dan Statistik Deskriptif | 12 | **DONE** | `data/raw/dns_data.csv`, `docs/audit_cleaning.txt`, `notebooks/analisis_probstat.ipynb` | — |
| [P13](P13_EDA_VISUALIZATION.md) | Exploratory Data Analysis dan Visualisasi | 13 | **DONE** | `notebooks/analisis_eda_p13.ipynb`, `docs/DRAFT_HASIL_P13.md` | P12 |
| [P14](P14_PROBABILITY_INFERENCE.md) | Simulasi Probabilitas dan Inferensi Statistik | 14 | **IN PROGRESS** | `notebooks/analisis_probabilitas_p14.ipynb`, `docs/DRAFT_HASIL_P14.md`, `docs/PRESENTASI_KEMAJUAN_P14.pptx` | P13 |
| [P15](P15_FINAL_ANALYSIS.md) | Korelasi, Regresi, dan Finalisasi | 15 | **IN PROGRESS** | `notebooks/analisis_korelasi_regresi_p15.ipynb`, `docs/DRAFT_PEMBAHASAN_KESIMPULAN_P15.md`, draft artikel P15-05, `docs/laporan_project.pdf`, `README.txt`, `docs/CHECKLIST_PENYERAHAN_P15.md` | P14 |

**Arti status:**
- `TODO` — belum dikerjakan.
- `IN PROGRESS` — sedang dikerjakan, bukti sebagian.
- `DONE` — bukti diperiksa dan acceptance criteria terpenuhi.
- `BLOCKED` — ada ketergantungan/keputusan yang belum terselesaikan.

P12 dinyatakan **DONE**: 10 dari 10 sub-ticket selesai, termasuk logbook dan uji keterulangan notebook. P13 juga **DONE**: 10 dari 10 sub-ticket selesai; notebook tahap kedua memuat tiga visualisasi dan interpretasinya, serta draft hasil tersedia. Lihat detail di ticket masing-masing.

P14-01 sampai P14-09 selesai. P14-10 menunggu tanggal presentasi dan masukan dosen.

P15-01 sampai P15-06 dan P15-08 sampai P15-10 selesai 2026-12-07 (notebook korelasi–regresi tereksekusi, draf pembahasan/kesimpulan, artikel P15-05, laporan akhir 22 halaman, README reproduksi, paket penyerahan, daftar periksa kelengkapan). P15-07 presentasi akhir DITUNDA atas permintaan user 2026-12-07 dan tidak dibuat; paket penyerahan belum lengkap. P14-10 tetap BLOCKED (masukan dosen belum diterima).

## Aturan pembaruan

1. Update status hanya setelah memeriksa isi bukti: jumlah baris, angka, execution count, atau output aktual.
2. Cantumkan path file relatif terhadap root repository pada kolom bukti.
3. Jika terjadi penyimpangan metode atau kendala, tulis di catatan sub-ticket pada hari itu juga; jangan menyesuaikan angka.
4. Tidak ada commit/push otomatis. Rekomendasi pesan commit dicantumkan di bagian akhir ticket P15.
5. Validasi terhadap panduan sumber: `docs/references/INF12107 - Panduan Project Probabilitas dan Statistika.pdf` (tersedia lokal, diabaikan Git). Untuk file yang belum dibuat, tulis **belum tersedia**.

## Pemetaan luaran panduan dosen

| Pertemuan | Luaran wajib panduan | Bukti di repository |
|---|---|---|
| P12 | Topik, rumusan masalah, tujuan, variabel, dataset asli + cleaned, statistik deskriptif, notebook tahap 1 | `docs/METODOLOGI.md`, `docs/Revisi_Rancangan_Penelitian_dan_Metodologi_Hacienda_Del_Part.docx`, `data/raw/dns_data.csv`, `data/processed/`, `notebooks/analisis_probstat.ipynb` |
| P13 | ≥3 visualisasi, interpretasi tiap grafik, identifikasi distribusi & outlier, notebook tahap 2, draft hasil | `notebooks/analisis_eda_p13.ipynb`, `docs/DRAFT_HASIL_P13.md` |
| P14 | Distribusi & simulasi, estimasi, uji hipotesis α=0,05, notebook tahap 3, presentasi kemajuan (30 Nov–4 Des 2026) | `notebooks/analisis_probabilitas_p14.ipynb`, `docs/DRAFT_HASIL_P14.md`, `docs/PRESENTASI_KEMAJUAN_P14.pptx` |
| P15 | Korelasi Pearson, regresi, artikel, laporan PDF (P15-01 s.d. 06, P15-08 s.d. 10 selesai 2026-12-07); presentasi akhir DITUNDA (P15-07) | `notebooks/analisis_korelasi_regresi_p15.ipynb`, `docs/DRAFT_PEMBAHASAN_KESIMPULAN_P15.md`, draft artikel P15-05, `docs/laporan_project.pdf`, `README.txt`, `docs/CHECKLIST_PENYERAHAN_P15.md` |

Struktur pengumpulan akhir menurut panduan (bab I): `PROJECT_PROBSTAT_HACIENDA_DEL_PART/` berisi `01_DATASET/`, `02_NOTEBOOK/`, `03_ARTIKEL/`, `04_LAPORAN/`, `05_PRESENTASI/`, dan `README.txt` — dibuat di P15-09, tetapi `05_PRESENTASI/` hanya berisi `presentasi_kemajuan.pdf` karena P15-07 ditunda.
