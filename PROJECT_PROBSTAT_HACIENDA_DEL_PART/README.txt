HACIENDA DEL PART — ANALISIS WAKTU RESOLUSI DNS
================================================
Judul: Analisis Perbandingan Waktu Resolusi DNS pada Resolver Google,
Cloudflare, dan DNS Bawaan Jaringan Berdasarkan Pendekatan Probabilitas
dan Statistika
Mata kuliah: Probabilitas dan Statistika (INF12107), Pertemuan 12-15
Subtema: Network Performance Analysis
Status berkas ini: 7 Desember 2026 (P15-01 s.d. P15-06 dan P15-08 selesai;
P15-07 presentasi akhir DITUNDA atas permintaan user; masukan dosen
P14-10 belum diterima)

1. SUMBER DATA
-------------
Dataset utama berasal dari pengukuran langsung (bukan dataset unduhan):
- Satu sesi, 24 November 2026, 04.49.38-04.55.20 WIB,
  run_id bfcc6beb3ee9, satu laptop Linux Mint, satu koneksi Wi-Fi.
- 10 putaran x 10 domain x 3 resolver x 2 kondisi = 600 observasi.
- Resolver: Google Public DNS (8.8.8.8), Cloudflare DNS (1.1.1.1),
  DNS bawaan jaringan (103.29.106.17; operator belum terverifikasi).
- File mentah: data/raw/dns_data.csv (600 baris + header, 12 kolom).
  SHA-256: edbc787742ae87f893f30dcff989ea79976c56e56181d23e6b6eb8b7731fbe09
- File cleaned: data/processed/dataset_cleaned.csv (600 baris, 0 dihapus).
- Subset analisis utama: data/processed/dataset_analisis_utama.csv
  (300 baris ulang+ok).
- Data pilot (2 x 60 observasi) ada di data/pilot/ dan TIDAK dipakai
  untuk kesimpulan.
- Status: 300 ok, 270 nxdomain, 30 noanswer. Seluruh 30 noanswer dari
  subdomain acak github.com (respons NODATA yang sah).

2. LIBRARY DAN VERSI
--------------------
Lingkungan proyek: Linux Mint, Python 3.12.3, virtual environment .venv.
Dependency utama (lihat requirements.txt untuk daftar lengkap):
- dnspython 2.9.2, pandas 3.1.1, numpy 2.5.5, matplotlib 3.11.2,
  scipy 1.18.1, jupyter 1.1.1
Instalasi:
  python3 -m venv .venv
  source .venv/bin/activate
  python -m pip install -r requirements.txt

3. CARA MENJALANKAN NOTEBOOK (URUT P12 -> P15)
----------------------------------------------
Dari akar repository, dengan .venv aktif:
  jupyter notebook notebooks/analisis_probstat.ipynb
  jupyter notebook notebooks/analisis_eda_p13.ipynb
  jupyter notebook notebooks/analisis_probabilitas_p14.ipynb
  jupyter notebook notebooks/analisis_korelasi_regresi_p15.ipynb
Notebook dapat dijalankan dari root repository maupun dari folder
notebooks/ (penentuan ROOT toleran terhadap direktori eksekusi).
Jalankan sel berurutan dari atas ke bawah.
- Notebook P12 menulis data/processed/statistik_query_{ulang,acak}.csv;
  periksa dengan `git diff -- data/processed/` setelahnya.
- Notebook P13, P14, dan P15 hanya membaca dataset dan menampilkan
  output; tidak menulis atau mengubah dataset.
- Verifikasi cepat (harus 601 baris termasuk header):
  wc -l data/raw/dns_data.csv
  python src/clean_dns.py
  git diff -- data/processed/
- Hasil utama P15 (notebook analisis_korelasi_regresi_p15.ipynb,
  agregat resolver x putaran, n=30, ulang+ok):
  Pearson r = 0,019 (p = 0,922); regresi Y = 15,10 + 0,02X;
  R-kuadrat = 0,0003.

4. LARANGAN — BACA SEBELUM MENJALANKAN APA PUN
-----------------------------------------------
- JANGAN menjalankan `python src/dns_collector.py` untuk pengukuran.
  Skrip itu membuka data/raw/dns_data.csv dalam mode append;
  eksekusi ulang akan menambah baris dan merusak dataset 600 observasi.
  Hanya `python src/dns_collector.py --help` yang aman.
- JANGAN mengubah, menimpa, atau menghapus data/raw/dns_data.csv
  dan data/pilot/*.csv. Cleaning selalu menghasilkan file baru di
  data/processed/; file mentah tidak pernah ditulis ulang.
- `acak` dan `ulang` hanya label prosedur, bukan bukti cache miss/hit.
- 600 baris bukan 600 sampel independen; korelasi/regresi wajib memakai
  agregat resolver x putaran (n=30), bukan 600 baris.

5. STRUKTUR PENGUMPULAN (PAKET PENYERAHAN)
-------------------------------------------
Folder PROJECT_PROBSTAT_HACIENDA_DEL_PART/ berisi:
  01_DATASET/      dataset_original.csv, dataset_cleaned.csv
  02_NOTEBOOK/    keempat notebook (P12, P13, P14, P15)
  03_ARTIKEL/     draft_artikel_ilmiah.docx
  04_LAPORAN/     laporan_project.pdf
  05_PRESENTASI/  presentasi_kemajuan.pdf
  README.txt      berkas ini
CATATAN: presentasi_akhir.pdf BELUM TERSEDIA karena P15-07 (presentasi
akhir) DITUNDA atas permintaan user pada 7 Desember 2026. Folder
05_PRESENTASI/ untuk sementara hanya berisi presentasi_kemajuan.pdf.
Masukan dosen dari presentasi kemajuan (P14-10) juga belum diterima;
revisi berdasarkan masukan tersebut harus diintegrasikan begitu
masukan diterima. Nama dan NIM anggota kelompok diisi sebelum
penyerahan (tidak ada di repository; jangan dikarang).

6. CARA VERIFIKASI
------------------
- Jumlah baris: 600, 1 run_id, 10 putaran x 60, crosstab
  resolver x kondisi = 100, status 300/270/30, 0 missing,
  0 duplikasi kunci, 0 nilai waktu_ms/rtt_ms non-positif.
- Notebook: execution count berurutan, output tidak kosong, tanpa error.
- Angka di laporan (04_LAPORAN/laporan_project.pdf), artikel
  (03_ARTIKEL/draft_artikel_ilmiah.docx), dan notebook P15 harus sama;
  daftar periksa ada di docs/CHECKLIST_PENYERAHAN_P15.md.
- Dokumen metodologi kanonik: docs/METODOLOGI.md.
- Indeks ticket: docs/tickets/README.md.
