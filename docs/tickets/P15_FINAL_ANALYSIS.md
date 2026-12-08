# P15 — Korelasi, Regresi, dan Finalisasi

| Field | Nilai |
|---|---|
| **Ticket ID** | P15 |
| **Judul** | Korelasi, Regresi, dan Finalisasi |
| **Pertemuan** | 15 |
| **Tujuan** | Menyelesaikan analisis hubungan, pembahasan, dan seluruh luaran akhir yang dapat direproduksi. |
| **Deskripsi pekerjaan** | Korelasi Pearson, regresi linear sederhana, interpretasi koefisien dan R², pembahasan dan kesimpulan, artikel ilmiah, laporan PDF, presentasi akhir, README reproduksi, serta pemeriksaan kelengkapan luaran. |
| **Input** | Seluruh luaran P12–P14, masukan dosen dari P14-10, panduan dosen bab E/H/I/J. |
| **Output yang diharapkan** | Notebook lengkap, artikel draft, laporan PDF, presentasi akhir, README reproduksi, struktur pengumpulan akhir. |
| **Status** | **IN PROGRESS** (P15-01 s.d. P15-06 dan P15-08 s.d. P15-10 selesai 2026-12-07; P15-07 DITUNDA atas permintaan user — paket belum lengkap) |
| **Bukti** | belum tersedia |
| **Dependensi** | P14 |
| **Catatan kendala & keputusan** | Batas akhir sesuai panduan: **7–11 Desember 2026**. Korelasi/regresi RTT vs waktu respons wajib memakai unit agregat resolver×putaran (n=30), bukan 600 baris yang disalin RTT-nya. |

## P15-01 — Korelasi Pearson

- **Status:** DONE (2026-12-07)
- **Tujuan:** Mengukur arah dan kekuatan hubungan RTT dengan waktu respons DNS.
- **Deskripsi:** Agregasi RTT dan `waktu_ms` per resolver×putaran (n=30), hitung korelasi Pearson dan signifikansinya bila sesuai.
- **Input:** `data/processed/dataset_cleaned.csv`, `docs/METODOLOGI.md` bagian 7 butir 4.
- **Output/Bukti:** `notebooks/analisis_korelasi_regresi_p15.ipynb` (tereksekusi, 18 sel, 7 sel kode, execution count 1–7, tanpa error; sel korelasi memberi Pearson r = 0,0186, p = 0,9224; Spearman ρ = −0,0091, p = 0,9618, n=30).
- **Acceptance criteria:** Koefisien, arah, kekuatan, p-value (bila dihitung), n=30, dan interpretasi tercantum; tidak ada korelasi 600 baris sebagai temuan utama.
- **Dependensi:** P14-10 (masukan dosen belum diterima; P15-01 dikerjakan tanpa masukan tersebut dan dicatat sebagai keterbatasan, bukan sebagai pengganti).
- **Catatan:** Korelasi awal pada level baris ≈ 0,006 dan pada level agregat ≈ 0,036 hanya sebagai pemeriksaan awal, bukan hasil final yang dihitung ulang di sini. Hasil final yang dihitung ulang di notebook: level baris n=600 r = 0,0085 (p = 0,8355) dan agregat semua baris r = 0,0356 (p = 0,8520) — keduanya hanya audit, BUKAN temuan utama.

## P15-02 — Regresi linear sederhana

- **Status:** DONE (2026-12-07)
- **Tujuan:** Memodelkan waktu respons sebagai fungsi RTT pada unit pengamatan yang benar.
- **Deskripsi:** Bangun Y = a + bX dengan Y = rata-rata `waktu_ms` per resolver×putaran, X = `rtt_ms`; laporkan a, b, R², dan diagnostik residu.
- **Input:** P15-01.
- **Output/Bukti:** `notebooks/analisis_korelasi_regresi_p15.ipynb` (tereksekusi; sel regresi memberi Y = 15,1007 + 0,0225X, R² = 0,0003, SE_b = 0,2295, p_b = 0,9224, b 95% CI −0,4476 s.d. 0,4927, a 95% CI 10,4894 s.d. 19,7120; sel diagnostik memberi SD residu 5,9634 ms dan Shapiro–Wilk residu p = 0,000127; sensitivitas tanpa RTT 31,542 ms r = 0,2488 p = 0,1931, Y=median r = 0,2263 p = 0,2292).
- **Acceptance criteria:** X, Y, a, b, R² didefinisikan; interpretasi b dalam ms per ms RTT; keterbatasan n=30 dan satu sesi dinyatakan.
- **Dependensi:** P15-01
- **Catatan:** Jangan menyimpulkan kausalitas dari regresi pada data observasional ini.

## P15-03 — Penyelesaian pembahasan

- **Status:** DONE (2026-12-07)
- **Tujuan:** Mengintegrasikan deskriptif, EDA, inferensi, dan hubungan antarvariabel.
- **Deskripsi:** Tulis pembahasan yang menjawab rumusan masalah dan menjelaskan perbedaan status respons serta dependensi data.
- **Input:** P12–P15-02.
- **Output/Bukti:** `docs/DRAFT_PEMBAHASAN_KESIMPULAN_P15.md` bagian 1 (pembahasan terintegrasi: jawaban 6 rumusan masalah, penjelasan `acak`/`ulang` tidak setara status, dependensi data, alasan RTT tidak menjelaskan waktu resolusi).
- **Acceptance criteria:** Setiap klaim didukung angka dari notebook; tidak ada generalisasi lintas jaringan/waktu.
- **Dependensi:** P15-02
- **Catatan:** Sertakan penjelasan mengapa `acak` dan `ulang` tidak setara secara status. Masukan dosen P14-10 belum diterima, sehingga pembahasan belum memuat revisi berdasarkan masukan dosen — dicatat di kepala draf.

## P15-04 — Kesimpulan dan saran

- **Status:** DONE (2026-12-07)
- **Tujuan:** Menutup penelitian dengan jawaban tujuan dan saran yang realistis.
- **Deskripsi:** Rumuskan kesimpulan berbasis bukti, keterbatasan, dan saran pengembangan.
- **Input:** P15-03.
- **Output/Bukti:** `docs/DRAFT_PEMBAHASAN_KESIMPULAN_P15.md` bagian 2 (6 kesimpulan, keterbatasan, 5 saran; publikasi dinyatakan sebagai target pengembangan, bukan jaminan).
- **Acceptance criteria:** Kesimpulan sesuai hasil uji (bila ada); saran tidak menjanjikan publikasi.
- **Dependensi:** P15-03
- **Catatan:** Panduan menyatakan publikasi adalah target pengembangan, bukan jaminan.

## P15-05 — Draft artikel ilmiah

- **Status:** DONE (draf, 2026-12-07)
- **Tujuan:** Menyusun draft artikel sesuai format panduan bab H.
- **Deskripsi:** Susun judul, abstrak, pendahuluan, metode, hasil dan pembahasan, kesimpulan, daftar pustaka.
- **Input:** P15-04, seluruh notebook.
- **Output/Bukti:** `~/workspace/your_files/draft-artikel-hacienda-p15-05/draft_artikel_ilmiah.docx` + `.pdf` (14 halaman, 6 tabel, 3 gambar); generator `~/workspace/documents/artikel-hacienda-p15-05/.src/build_full.py`.
- **Acceptance criteria:** File draft tersedia (format disepakati, mis. `.docx`); referensi dapat diverifikasi; angka konsisten dengan laporan.
- **Dependensi:** P15-04
- **Catatan:** Format akhir pengumpulan: `03_ARTIKEL/draft_artikel_ilmiah.docx`. Nama dan NIM anggota BELUM diisi (tidak ada di repository; jangan dikarang — minta ke user). Angka korelasi/regresi di artikel TERVERIFIKASI konsisten dengan notebook P15-01/02 (2026-12-07): 30 angka kunci diperiksa dari teks DOCX artikel terhadap output notebook — semuanya cocok (r = 0,019, p = 0,922; Spearman ρ = −0,009, p = 0,962; Y = 15,10 + 0,02X; R² = 0,0003; b 95% CI −0,448 s.d. 0,493; a 95% CI 10,489 s.d. 19,712; SD residu 5,963; Shapiro residu p = 0,00013; mean/median/SD ulang+ok dan acak; Friedman p Holm = 1,000; peluang <20 ms; lognormal; simulasi). TIDAK ada perbaikan yang diperlukan pada artikel. Satu-satunya kemunculan angka audit r = 0,036 di artikel berada pada kalimat yang diberi label eksplisit 'catatan audit' dan 'bukan temuan utama', sehingga sudah benar.

## P15-06 — Laporan akhir PDF

- **Status:** DONE (2026-12-07)
- **Tujuan:** Menghasilkan laporan lengkap sesuai panduan.
- **Deskripsi:** Susun laporan dengan bagian yang sama dengan artikel, ditambah detail teknis dan bukti.
- **Input:** P15-05.
- **Output/Bukti:** `~/workspace/your_files/laporan-akhir-hacienda-p15-06/laporan_project.docx` + `laporan_project.pdf` (22 halaman, Bab 1-6 + Daftar Pustaka + Lampiran A-B, 10 tabel, 3 gambar); salinan di `docs/laporan_project.docx` dan `docs/laporan_project.pdf`. Generator `~/workspace/documents/laporan-hacienda-p15-06/.src/build_full.py`. Angka diaudit terhadap notebook/artikel: seluruh angka kunci cocok (r = 0,019, p = 0,922; Y = 15,10 + 0,02X; R2 = 0,0003; Friedman p Holm = 1,000; SHA-256 raw edbc7877...fbe09).
- **Acceptance criteria:** File PDF tersedia; seluruh luaran P12–P15 terlaporkan; grafik dan tabel mengikuti notebook.
- **Dependensi:** P15-05
- **Catatan:** Format akhir pengumpulan: `04_LAPORAN/laporan_project.pdf`. Nama dan NIM anggota BELUM diisi (placeholder, jangan dikarang). Satu perbaikan selama pembangunan: baris presentasi_akhir.pdf di Tabel 10 draf awal DIHAPUS karena P15-07 ditunda; diganti catatan eksplisit bahwa presentasi akhir belum tersedia.

## P15-07 — Presentasi akhir

- **Status:** TODO
- **Tujuan:** Memenuhi batas presentasi akhir 7–11 Desember 2026.
- **Deskripsi:** Siapkan file presentasi 10 menit + 5 menit tanya jawab, demonstrasikan notebook.
- **Input:** P15-04, P15-06, revisi P14-10.
- **Output/Bukti:** `~/workspace/your_files/paket-p15-06-sampai-10/PROJECT_PROBSTAT_HACIENDA_DEL_PART/` berisi `01_DATASET/` (dataset_original.csv, dataset_cleaned.csv — SHA-256 identik dengan aslinya: edbc7877...fbe09 dan 67cfbeb8...6e6b), `02_NOTEBOOK/` (keempat notebook), `03_ARTIKEL/` (draft_artikel_ilmiah.docx), `04_LAPORAN/` (laporan_project.pdf), `05_PRESENTASI/` (hanya presentasi_kemajuan.pdf), `README.txt`.
- **Acceptance criteria:** File presentasi tersedia; setiap anggota dapat menjelaskan bagiannya; notebook berjalan saat demonstrasi.
- **Dependensi:** P15-06
- **Catatan:** Format akhir pengumpulan: `05_PRESENTASI/presentasi_akhir.pdf`. DITUNDA atas permintaan user 2026-12-07 (dibatalkan untuk sekarang) — JANGAN dianggap selesai; tidak ada file .pptx maupun PDF presentasi akhir yang dibuat.

## P15-08 — README petunjuk reproduksi

- **Status:** DONE (2026-12-07)
- **Tujuan:** Memastikan orang lain dapat menjalankan ulang seluruh analisis.
- **Deskripsi:** Lengkapi README root dan siapkan `README.txt` sesuai panduan bab I: sumber data, library, cara menjalankan notebook, urutan langkah.
- **Input:** Seluruh luaran P12–P15.
- **Output/Bukti:** `README.txt` (root repository; sumber data, library/versi, cara menjalankan notebook P12-P15, larangan collector, cara verifikasi) dan `README.md` diperbarui (status 7 Des 2026, struktur repository, kesimpulan P15).
- **Acceptance criteria:** Perintah dapat dijalankan; tidak ada jalur yang mengharuskan menjalankan collector; tidak ada perubahan pada data mentah.
- **Dependensi:** P15-06
- **Catatan:** Perbaikan portabilitas `ROOT` notebook (P12-10) sudah selesai, sehingga butir ini dapat langsung memakai notebook.

## P15-09 — Struktur pengumpulan akhir

- **Status:** DONE SEBAGIAN (2026-12-07) — struktur lengkap KECUALI presentasi akhir (lihat catatan)
- **Tujuan:** Menyesuaikan direktori penyerahan dengan bab I panduan dosen.
- **Deskripsi:** Siapkan `PROJECT_PROBSTAT_NAMA_KELOMPOK/` berisi `01_DATASET/`, `02_NOTEBOOK/`, `03_ARTIKEL/`, `04_LAPORAN/`, `05_PRESENTASI/`, `README.txt`.
- **Input:** P15-01–P15-08.
- **Output/Bukti:** `~/workspace/your_files/paket-p15-06-sampai-10/PROJECT_PROBSTAT_HACIENDA_DEL_PART/` berisi `01_DATASET/` (dataset_original.csv, dataset_cleaned.csv — SHA-256 identik dengan aslinya: edbc7877...fbe09 dan 67cfbeb8...6e6b), `02_NOTEBOOK/` (keempat notebook), `03_ARTIKEL/` (draft_artikel_ilmiah.docx), `04_LAPORAN/` (laporan_project.pdf), `05_PRESENTASI/` (hanya presentasi_kemajuan.pdf), `README.txt`.
- **Acceptance criteria:** Struktur lengkap; `dataset_original.csv` dan `dataset_cleaned.csv` hadir; tidak ada data yang diubah.
- **Dependensi:** P15-05, P15-06, P15-07, P15-08
- **Catatan:** Gunakan salinan file, jangan memindahkan dataset asli keluar dari `data/raw/`. Folder `05_PRESENTASI/` HANYA berisi presentasi_kemajuan.pdf karena P15-07 ditunda; presentasi_akhir.pdf BELUM TERSEDIA dan tidak boleh dikarang atau diganti file kosong.

## P15-10 — Pemeriksaan kelengkapan dan penyerahan

- **Status:** DONE (2026-12-07)
- **Tujuan:** Memastikan tidak ada luaran yang terlewat sebelum batas 7–11 Desember 2026.
- **Deskripsi:** Cocokkan seluruh luaran dengan bab E dan J panduan, periksa konsistensi angka di notebook/laporan/artikel/presentasi.
- **Input:** P15-01–P15-09.
- **Output/Bukti:** `~/workspace/your_files/paket-p15-06-sampai-10/PROJECT_PROBSTAT_HACIENDA_DEL_PART/` berisi `01_DATASET/` (dataset_original.csv, dataset_cleaned.csv — SHA-256 identik dengan aslinya: edbc7877...fbe09 dan 67cfbeb8...6e6b), `02_NOTEBOOK/` (keempat notebook), `03_ARTIKEL/` (draft_artikel_ilmiah.docx), `04_LAPORAN/` (laporan_project.pdf), `05_PRESENTASI/` (hanya presentasi_kemajuan.pdf), `README.txt`.
- **Acceptance criteria:** Semua ticket P12–P15 berstatus DONE atau BLOCKED dengan alasan; tidak ada angka yang bertentangan antarfile.
- **Dependensi:** P15-09
- **Catatan:** Rekomendasi pesan commit akhir: `docs: complete P15 research deliverables and reproducibility guide`. Commit/push tetap menunggu persetujuan. Ticket P14-10 tetap BLOCKED dan P15-07 tetap TODO (ditunda).
