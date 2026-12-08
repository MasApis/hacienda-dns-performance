# Draf Pembahasan dan Kesimpulan — P15-03/04

**Penelitian:** Analisis Perbandingan Waktu Resolusi DNS pada Resolver Google,
Cloudflare, dan DNS Bawaan Jaringan Berdasarkan Pendekatan Probabilitas dan
Statistika (Hacienda Del Part, INF12107, Pertemuan 15)
**Status:** Draf untuk ditinjau tim, 7 Desember 2026.
**Sumber angka:** `data/processed/dataset_cleaned.csv` (600 baris),
`notebooks/analisis_probstat.ipynb` (P12),
`notebooks/analisis_eda_p13.ipynb` (P13),
`notebooks/analisis_probabilitas_p14.ipynb` (P14),
`notebooks/analisis_korelasi_regresi_p15.ipynb` (P15-01/02),
`docs/DRAFT_HASIL_P13.md`, `docs/DRAFT_HASIL_P14.md`, `docs/METODOLOGI.md`.
Draf artikel P15-05 memakai pembahasan dan kesimpulan yang sama.

**Catatan batas:** Masukan dosen dari presentasi kemajuan (P14-10) belum
diterima, sehingga pembahasan ini belum memuat revisi berdasarkan masukan
dosen. Jika masukan diterima, draf ini harus diperbarui sebelum penyerahan
akhir.

---

## 1. Pembahasan terintegrasi (P15-03)

### 1.1 Jawaban atas keenam rumusan masalah

**1. Bagaimana karakteristik waktu respons DNS pada Google, Cloudflare, dan
DNS bawaan jaringan?**
Waktu resolusi pada query `ulang` berstatus `ok` (n=300) berpusat pada
nilai rendah tetapi berekor panjang: mean 15,27–15,32 ms, median
10,57–10,69 ms, standar deviasi 15,02–18,75 ms, dan maksimum 93,21–127,43 ms
per resolver. Pada query `acak` (n=300, seluruhnya non-OK), mean
26,96–28,76 ms, median 14,11–14,55 ms, dan maksimum 203,86–289,94 ms.
Keenam kelompok resolver×kondisi menceng ke kanan (skewness 3,593–4,572;
excess kurtosis 12,430–21,013), dengan mean selalu di atas median.

**2. Bagaimana perbandingan rata-rata, median, dan penyebaran waktu respons
pada ketiga resolver?**
Pada query `ulang+ok`, rata-rata ketiga resolver berbeda kurang dari
0,06 ms (Google 15,266 ms; DNS bawaan jaringan 15,291 ms; Cloudflare
15,323 ms) dan median berbeda kurang dari 0,12 ms — jauh lebih kecil
daripada standar deviasi di dalam tiap kelompok (15,02–18,75 ms) dan
daripada rentang antarkuartil (sekitar 10–12 ms). Pada query `acak`,
rata-rata Cloudflare paling tinggi (28,764 ms), tetapi sebarannya juga
paling lebar (SD 44,379 ms). Tidak ada pola keunggulan yang konsisten
antarresolver pada kedua kondisi.

**3. Bagaimana perbedaan karakteristik respons antara query subdomain acak
dan query berulang?**
Perbedaannya besar pada angka, tetapi tidak dapat dibaca sebagai efek
cache. Seluruh 300 baris `acak` berstatus non-OK (270 NXDOMAIN, 30
NoAnswer), sedangkan seluruh 300 baris `ulang` berstatus `ok`. Seluruh 30
`noanswer` berasal dari subdomain acak `github.com` (respons NODATA yang
sah, 10 per resolver). Perbandingan `acak` vs `ulang` karena itu mencampur
efek prosedur dengan perbedaan jenis respons: query `acak` gagal karena
subdomain acak memang tidak ada, bukan karena resolver lambat. Label
`acak`/`ulang` menyatakan prosedur, bukan bukti terverifikasi cache
miss/cache hit.

**4. Bagaimana peluang waktu respons berada di bawah ambang tertentu?**
Terhadap ambang ilustratif 20 ms (ditetapkan sebelum fitting, membulatkan
kisaran batas atas IQR kondisi acak 20,3–22,3 ms; bukan SLA), proporsi
respons di bawah ambang pada query `ulang+ok` adalah Google 90/100 (90%),
Cloudflare 95/100 (95%), dan DNS bawaan jaringan 91/100 (91%). Pada query
`acak` proporsinya 82/100 (82%), 82/100 (82%), dan 79/100 (79%).
Proporsi NoAnswer per resolver (8/10, 9/10, 10/10) didasarkan pada n=10
dan sangat tidak stabil, sehingga tidak dibandingkan langsung dengan
proporsi berbasis n=90 atau n=100. Distribusi lognormal memiliki AIC
terendah pada kesembilan kelompok analisis, tetapi simulasi 100.000 nilai
per kelompok (seed 1404) masih menyimpang dari proporsi empiris: pada
Google `ulang+ok`, proporsi simulasi di bawah 20 ms hanya 82,5%
dibandingkan 90,0% empiris; pada NXDOMAIN, proporsi simulasi
51,68–56,95% dibandingkan 76,67–82,22% empiris. Kesimpulan memakai data
empiris; model lognormal dipakai sebagai pendekatan sebaran, bukan
pengganti data.

**5. Apakah ada perbedaan waktu respons yang signifikan di antara resolver?**
Tidak ada bukti perbedaan. Ketiga uji Friedman berbasis 10 blok putaran
(199.999 permutasi label dalam blok, seed 1405; koreksi Holm; α = 0,05)
gagal menolak H0: `ulang+ok` Q = 0,0, W = 0,00, p = 1,000, p Holm = 1,000;
`acak`/NXDOMAIN Q = 2,4, W = 0,12, p = 0,367130, p Holm = 1,000;
`acak`/NoAnswer Q = 1,8, W = 0,09, p = 0,436485, p Holm = 1,000.
"Gagal menolak H0" bukan "membuktikan tidak ada perbedaan": dengan
sepuluh blok dan simpangan baku 15–19 ms, perbedaan kecil yang nyata —
jika ada — tidak akan terdeteksi. Mean terendah Google pada `ulang+ok`
(15,266 ms) berlaku pada sesi ini saja dan bukan bukti keunggulan umum.

**6. Bagaimana hubungan RTT dan waktu respons DNS pada unit analisis yang
tepat?**
Pada agregat resolver×putaran (n=30), korelasi Pearson antara RTT ICMP
dan rata-rata waktu resolusi `ulang+ok` adalah r = 0,019 (p = 0,922), dan
korelasi Spearman ρ = −0,009 (p = 0,962). Model regresi linear sederhana
Y = 15,10 + 0,02X menghasilkan R² = 0,0003: RTT menjelaskan 0,03%
variasi rata-rata waktu resolusi antaragregat. Koefisien b = 0,023 ms per
ms RTT (galat baku 0,230; 95% CI −0,448 s.d. 0,493) mencakup nol.
Hubungan ini praktis tidak ada pada unit analisis yang benar.

### 1.2 Mengapa `acak` dan `ulang` tidak setara secara status

Status respons adalah bagian dari fenomena yang diukur, bukan gangguan
yang dapat diabaikan. Query `acak` menanyakan subdomain 16 karakter yang
tidak ada, sehingga jawaban yang benar adalah NXDOMAIN (atau NODATA pada
`github.com`); query `ulang` menanyakan domain yang ada, sehingga jawaban
yang benar adalah `ok`. Waktu yang dicatat untuk jawaban "tidak ada"
mencakup jalur resolusi yang berbeda dari jawaban "ada". Setiap analisis
yang menggabungkan kedua kondisi tanpa memisahkan status — misalnya
rata-rata keseluruhan 600 baris atau korelasi pada semua baris — mencampur
dua fenomena dan menghasilkan angka yang tidak memiliki tafsiran tunggal.
Karena itu seluruh analisis P12–P15 memisahkan kondisi dan status, dan
subset analisis utama hanya berisi `ulang+ok`.

### 1.3 Dependensi data: 600 baris bukan 600 sampel independen

Pengukuran berulang menimbulkan tiga lapis dependensi. Pertama, sepuluh
domain yang sama diukur berulang pada sepuluh putaran. Kedua, RTT hanya
diukur sekali per resolver per putaran (30 nilai unik) lalu dipakai pada
20 baris, sehingga korelasi pada level baris (n=600; r = 0,009; p = 0,836)
adalah pseudo-replikasi dan hanya dicatat sebagai audit. Ketiga,
`waktu_ms` mencakup overhead Python/dnspython dan retry, bukan RTT
jaringan murni, sehingga RTT ICMP dan waktu resolusi mengukur hal yang
berbeda. Agregasi ke n=30 adalah cara paling sederhana yang menghormati
struktur ini; metode yang memperhitungkan dependensi secara eksplisit
(misalnya model campuran) memerlukan ukuran sampel agregat yang lebih
besar dan berada di luar cakupan tugas ini.

### 1.4 Mengapa RTT hampir tidak menjelaskan waktu resolusi

Empat alasan saling memperkuat. Pertama, RTT hanya bervariasi
antarputaran (rentang agregat 5,84–31,54 ms, tetapi 27 dari 30 nilai
berada pada 5,84–8,05 ms), sedangkan waktu resolusi bervariasi antardomain
di dalam putaran yang sama. Kedua, `waktu_ms` mencakup pemrosesan query
DNS, kemungkinan cache, dan overhead program, yang tidak tercermin pada
ping ICMP. Ketiga, rata-rata per agregat masih dipengaruhi satu-dua query
panjang di dalam 10 query penyusunnya (maksimum rata-rata agregat
31,19 ms), sehingga Y sendiri berisik. Keempat, satu nilai RTT ekstrem
(31,54 ms) memberi leverage besar pada n=30; tanpa titik tersebut
korelasi naik menjadi r = 0,249 tetapi tetap lemah dan tidak signifikan
(p = 0,193), dan dengan Y = median korelasi r = 0,226 (p = 0,229).
Tidak ada dasar untuk menyatakan hubungan yang tersembunyi oleh satu
pencilan. Residu regresi juga tidak normal (Shapiro–Wilk p = 0,00013;
SD residu 5,96 ms hampir sama dengan SD Y 5,96 ms), sehingga inferensi
regresi dibaca sebagai pendekatan.

### 1.5 Makna temuan "negatif"

Tidak adanya perbedaan antarresolver dan tidak adanya hubungan RTT–waktu
resolusi adalah temuan yang membatasi klaim, bukan kegagalan penelitian.
Ia menunjukkan bahwa, pada jaringan dan domain yang diuji dalam satu sesi
ini, ketiga resolver memberikan respons yang sebanding, dan RTT ICMP
bukan prediktor waktu resolusi DNS yang berguna pada kondisi seperti ini.
Dua penjelasan bersaing tidak dapat dibedakan oleh data ini: ketiga
resolver memang sebanding, atau perbedaan kecil yang nyata tidak
terdeteksi karena daya sepuluh blok putaran terbatas. Yang dapat
dinyatakan hanyalah tidak ada bukti perbedaan, bukan bukti kesetaraan.

---

## 2. Kesimpulan dan saran (P15-04)

### 2.1 Kesimpulan

Berdasarkan satu sesi pengukuran 600 observasi pada satu laptop dan satu
jaringan Wi-Fi (24 November 2026, 04.49.38–04.55.20 WIB,
run_id `bfcc6beb3ee9`), disimpulkan bahwa:

1. Waktu resolusi query `ulang+ok` pada ketiga resolver hampir sama
   (mean 15,27–15,32 ms; median 10,57–10,69 ms) dengan sebaran berekor
   kanan panjang (skewness 3,593–4,572; 92 kandidat outlier menurut
   aturan 1,5×IQR dipertahankan).
2. Query `acak` (seluruhnya non-OK) memiliki waktu lebih lama dan lebih
   bervariasi (mean 26,96–28,76 ms) daripada query `ulang` (seluruhnya
   OK); perbedaan ini mencampur prosedur dan jenis respons sehingga
   bukan bukti efek cache.
3. Proporsi respons di bawah ambang ilustratif 20 ms adalah 90–95% pada
   query `ulang+ok` dan 79–82% pada query `acak`.
4. Distribusi lognormal paling cocok menurut AIC pada kesembilan
   kelompok, tetapi simulasinya masih menyimpang dari proporsi empiris,
   sehingga kesimpulan memakai data empiris.
5. Ketiga uji Friedman gagal menolak H0 setelah koreksi Holm (semua
   p terkoreksi = 1,000; α = 0,05), sehingga belum ada bukti perbedaan
   peringkat durasi antarresolver.
6. Pada agregat resolver×putaran (n=30), korelasi Pearson RTT–waktu
   resolusi adalah r = 0,019 (p = 0,922) dan regresi Y = 15,10 + 0,02X
   menghasilkan R² = 0,0003 — RTT hampir tidak menjelaskan variasi
   waktu resolusi pada sesi ini.

### 2.2 Keterbatasan

- Satu perangkat, satu jaringan, satu sesi (sekitar 6 menit): tidak ada
  generalisasi lintas waktu atau jaringan.
- Sepuluh blok putaran memberi daya terbatas untuk perbedaan kecil.
- Operator DNS bawaan jaringan (103.29.106.17) belum terverifikasi.
- Label `acak`/`ulang` bukan bukti cache miss/hit; status cache tidak
  dicatat secara langsung.
- Ambang 20 ms bersifat ilustratif, bukan SLA.
- Kelompok NoAnswer hanya n=10 per resolver.
- Residu regresi tidak normal, sehingga inferensi regresi bersifat
  pendekatan; analisis per resolver (n=10) tidak dilaporkan sebagai
  temuan karena daya sangat rendah.
- Masukan dosen dari presentasi kemajuan (P14-10) belum diterima saat
  draf ini ditulis.

### 2.3 Saran

1. Ulangi pengukuran pada beberapa sesi, waktu, dan jaringan yang berbeda,
   dengan preregistrasi ambang dan uji sebelum pengumpulan data.
2. Verifikasi operator resolver ketiga dan catat status cache secara
   langsung bila memungkinkan.
3. Bila hubungan RTT–waktu resolusi tetap diteliti, gunakan desain dengan
   variasi RTT yang lebih besar atau model yang memperhitungkan
   dependensi pengukuran berulang (misalnya model campuran) beserta
   ukuran sampel agregat yang lebih besar.
4. Integrasikan masukan dosen dari presentasi kemajuan (P14-10) ke dalam
   laporan dan artikel akhir begitu masukan tersebut diterima.
5. Publikasi merupakan target pengembangan luaran, bukan jaminan
   penerimaan jurnal; kelayakan artikel ditentukan melalui evaluasi
   ilmiah lebih lanjut.
