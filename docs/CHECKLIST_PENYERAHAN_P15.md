# Daftar Periksa Kelengkapan dan Penyerahan — P15-10

**Penelitian:** Analisis Perbandingan Waktu Resolusi DNS pada Resolver Google,
Cloudflare, dan DNS Bawaan Jaringan Berdasarkan Pendekatan Probabilitas dan
Statistika (Hacienda Del Part, INF12107, Pertemuan 15)
**Tanggal pemeriksaan:** 7 Desember 2026
**Batas akhir panduan:** presentasi akhir dan pengumpulan seluruh luaran,
7–11 Desember 2026
**Status keseluruhan: BELUM LENGKAP** — P15-07 (presentasi akhir) DITUNDA atas
permintaan user, sehingga paket penyerahan belum lengkap. Lihat bagian 4.

## 1. Kelengkapan luaran vs panduan (bab E dan J)

| Pertemuan | Luaran wajib panduan | Status | Bukti |
|---|---|---|---|
| P12 | Topik, rumusan masalah, tujuan, variabel | DONE | `docs/METODOLOGI.md`, `docs/Revisi_Rancangan_Penelitian_dan_Metodologi_Hacienda_Del_Part.docx` |
| P12 | Dataset asli + cleaned, statistik deskriptif, notebook tahap 1 | DONE | `data/raw/dns_data.csv` (600 baris), `data/processed/`, `notebooks/analisis_probstat.ipynb` (tereksekusi, 5 sel kode, 0 error) |
| P13 | ≥3 visualisasi, interpretasi tiap grafik, distribusi & outlier, notebook tahap 2, draf hasil | DONE | `notebooks/analisis_eda_p13.ipynb` (tereksekusi, 6 sel kode, 0 error), `docs/DRAFT_HASIL_P13.md` |
| P14 | Distribusi & simulasi, estimasi, uji hipotesis α=0,05, notebook tahap 3 | DONE | `notebooks/analisis_probabilitas_p14.ipynb` (tereksekusi, 4 sel kode, 0 error), `docs/DRAFT_HASIL_P14.md` |
| P14 | Presentasi kemajuan (30 Nov–4 Des 2026) | DONE | `docs/PRESENTASI_KEMAJUAN_P14.pptx` (8 slide) dan `docs/presentasi_kemajuan.pdf` (8 halaman) |
| P14-10 | Catatan evaluasi dan revisi dosen | BLOCKED | belum tersedia — tanggal pelaksanaan dan masukan dosen belum diterima |
| P15-01 | Korelasi Pearson (n=30) | DONE | `notebooks/analisis_korelasi_regresi_p15.ipynb` (tereksekusi, 7 sel kode, 0 error) |
| P15-02 | Regresi linear sederhana + diagnostik residu | DONE | notebook yang sama |
| P15-03 | Pembahasan terintegrasi | DONE | `docs/DRAFT_PEMBAHASAN_KESIMPULAN_P15.md` bagian 1 |
| P15-04 | Kesimpulan dan saran | DONE | `docs/DRAFT_PEMBAHASAN_KESIMPULAN_P15.md` bagian 2 |
| P15-05 | Draf artikel ilmiah (Bab H) | DONE | `docs/draft_artikel_ilmiah.docx` + `.pdf` (14 halaman, 6 tabel, 3 gambar) |
| P15-06 | Laporan akhir PDF | DONE | `docs/laporan_project.docx` + `docs/laporan_project.pdf` (22 halaman, Bab 1–6 + Daftar Pustaka + Lampiran A–B) |
| P15-07 | Presentasi akhir (10 menit + 5 menit tanya jawab) | DITUNDA | belum tersedia — dibatalkan untuk sekarang atas permintaan user 2026-12-07; JANGAN dianggap selesai |
| P15-08 | README petunjuk reproduksi | DONE | `README.txt` (root repository) dan pembaruan `README.md` |
| P15-09 | Struktur pengumpulan akhir (Bab I) | DONE SEBAGIAN | `PROJECT_PROBSTAT_HACIENDA_DEL_PART/` lengkap kecuali `05_PRESENTASI/presentasi_akhir.pdf` (lihat bagian 4) |
| P15-10 | Pemeriksaan kelengkapan ini | DONE | berkas ini |

## 2. Konsistensi angka antarfile (diperiksa 7 Desember 2026)

Angka kunci dibandingkan antara notebook P15-01/02, artikel P15-05, dan
laporan P15-06. Semua cocok; tidak ada angka yang bertentangan.

| Angka kunci | Notebook P15 | Artikel P15-05 | Laporan P15-06 |
|---|---:|---:|---:|
| Observasi / run_id | 600 / bfcc6beb3ee9 | sama | sama |
| Status ok / nxdomain / noanswer | 300 / 270 / 30 | sama | sama |
| Mean ulang+ok Google / DNS bawaan / Cloudflare (ms) | 15,266 / 15,291 / 15,323 | sama | sama |
| Median ulang+ok (ms) | 10,566 / 10,648 / 10,685 | sama | sama |
| Mean acak Google / DNS bawaan / Cloudflare (ms) | 26,959 / 27,374 / 28,764 | sama | sama |
| Skewness | 3,593–4,572 | sama | sama |
| Kandidat outlier 1,5×IQR | 92 (56 acak, 36 ulang) | sama | sama |
| Peluang <20 ms ulang+ok | 90% / 95% / 91% | sama | sama |
| Peluang <20 ms acak | 82% / 82% / 79% | sama | sama |
| Lognormal AIC terendah | 9 kelompok | sama | sama |
| Friedman p Holm (3 uji) | 1,000 / 1,000 / 1,000 | sama | sama |
| Pearson r (n=30) | 0,019 (p = 0,922) | sama | sama |
| Spearman ρ (n=30) | −0,009 (p = 0,962) | sama | sama |
| Regresi Y = a + bX | 15,10 + 0,02X | sama | sama |
| R² | 0,0003 | sama | sama |
| b 95% CI (ms per ms) | −0,448 s.d. 0,493 | sama | sama |
| a 95% CI (ms) | 10,489 s.d. 19,712 | sama | sama |
| SD residu / Shapiro residu p | 5,963 ms / 0,00013 | sama | sama |
| RTT agregat maks. (ms) | 31,542 | sama | sama |
| SHA-256 data/raw/dns_data.csv | edbc7877…fbe09 | sama | sama |

Catatan audit (bukan temuan utama) juga konsisten: korelasi level baris
n=600 r = 0,009 (p = 0,836); agregat semua baris r = 0,036 (p = 0,852).
Angka audit r = 0,036 muncul di artikel dan laporan hanya pada kalimat
yang diberi label eksplisit "catatan audit" dan "bukan temuan utama".

## 3. Verifikasi teknis

- Dataset mentah tidak berubah: SHA-256 `data/raw/dns_data.csv` =
  `edbc787742ae87f893f30dcff989ea79976c56e56181d23e6b6eb8b7731fbe09`
  (601 baris termasuk header); salinan di paket penyerahan identik
  (SHA-256 sama untuk `dataset_original.csv` dan `dataset_cleaned.csv`).
- Keempat notebook tereksekusi tanpa error, execution count berurutan.
- `src/dns_collector.py` tidak dijalankan selama pengerjaan P15.
- Tidak ada commit/push yang dilakukan; penyerahan GitHub dilakukan
  user sendiri dari laptopnya.
- Pesan commit akhir yang direkomendasikan:
  `docs: complete P15 research deliverables and reproducibility guide`

## 4. Yang BELUM lengkap — wajib diselesaikan sebelum penyerahan akhir

1. **P15-07 presentasi akhir BELUM ADA.** Dibatalkan untuk sekarang atas
   permintaan user (7 Desember 2026). Paket penyerahan
   `PROJECT_PROBSTAT_HACIENDA_DEL_PART/05_PRESENTASI/` untuk sementara
   hanya berisi `presentasi_kemajuan.pdf`. Jangan menyerahkan paket ini
   sebagai paket lengkap sebelum presentasi akhir dibuat, kecuali dosen
   menyatakan lain.
2. **P14-10 masukan dosen BELUM DITERIMA (BLOCKED).** Panduan mewajibkan
   revisi hasil presentasi kemajuan diintegrasikan ke luaran akhir.
   Begitu masukan diterima, perbarui pembahasan (P15-03), kesimpulan
   (P15-04), artikel (P15-05), dan laporan (P15-06).
3. **Nama dan NIM anggota kelompok BELUM DIISI** di artikel dan laporan
   (placeholder "Nama dan NIM anggota diisi sebelum penyerahan").
   Jangan dikarang; isi dari daftar resmi kelompok sebelum penyerahan.
4. **Paket penyerahan memakai nama folder `PROJECT_PROBSTAT_HACIENDA_DEL_PART`.**
   Panduan menulis `PROJECT_PROBSTAT_NAMA_KELOMPOK/`; ganti nama folder
   sesuai ketentuan pengumpulan bila dosen meminta nama lain.
