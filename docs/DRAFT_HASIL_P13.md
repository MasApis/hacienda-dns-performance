# Draft Awal Hasil Eksplorasi Data — P13

## Dataset dan pendekatan

Eksplorasi menggunakan `data/processed/dataset_cleaned.csv`, yang berisi 600 observasi dari 10 putaran, tiga resolver, dan dua kondisi query. Terdapat 300 baris `acak` (270 `nxdomain`, 30 `noanswer`, tidak ada `ok`) dan 300 baris `ulang` (semuanya `ok`). Karena status respons kedua kondisi berbeda, perbandingan `acak` dan `ulang` tidak dapat ditafsirkan sebagai efek cache saja.

Distribusi `waktu_ms` dan outlier dihitung terpisah untuk setiap resolver×kondisi. Kandidat outlier ditandai menggunakan batas Q1 − 1,5×IQR dan Q3 + 1,5×IQR; observasi tidak dihapus. Scatter RTT menggunakan rata-rata 10 query `ulang` berstatus `ok` pada setiap resolver×putaran. Karena RTT diukur sekali pada unit tersebut, scatter berisi 30 agregat, bukan 600 baris.

## Bentuk distribusi waktu resolusi

| Kondisi | Resolver | Mean (ms) | Median (ms) | Skewness | Excess kurtosis | Maksimum (ms) |
|---|---|---:|---:|---:|---:|---:|
| `acak` | Google | 26,959 | 14,550 | 4,183 | 19,141 | 286,424 |
| `acak` | DNS bawaan jaringan | 27,374 | 14,154 | 3,593 | 12,430 | 203,860 |
| `acak` | Cloudflare | 28,764 | 14,112 | 3,938 | 16,793 | 289,936 |
| `ulang` | Google | 15,266 | 10,566 | 3,777 | 14,513 | 93,205 |
| `ulang` | DNS bawaan jaringan | 15,291 | 10,648 | 4,375 | 19,625 | 116,147 |
| `ulang` | Cloudflare | 15,323 | 10,685 | 4,572 | 21,013 | 127,429 |

Semua kelompok menceng ke kanan: skewness positif berkisar 3,593–4,572 dan mean lebih tinggi daripada median. Rentang interkuartil berada sekitar 13–17 ms untuk `acak` dan 10–12 ms untuk `ulang`, sementara nilai maksimum jauh lebih besar. Ini menunjukkan ekor kanan panjang dan mendukung pemeriksaan kandidat distribusi berekor positif pada P14; angka tersebut sendiri tidak membuktikan distribusi tertentu.

## Identifikasi outlier

| Kondisi | Resolver | Batas atas IQR (ms) | Kandidat outlier | Persentase |
|---|---|---:|---:|---:|
| `acak` | Google | 20,328 | 18 | 18% |
| `acak` | DNS bawaan jaringan | 22,306 | 20 | 20% |
| `acak` | Cloudflare | 21,778 | 18 | 18% |
| `ulang` | Google | 15,391 | 13 | 13% |
| `ulang` | DNS bawaan jaringan | 14,797 | 13 | 13% |
| `ulang` | Cloudflare | 15,040 | 10 | 10% |

Dengan aturan 1,5×IQR per kelompok, teridentifikasi 92 kandidat outlier: 56 pada `acak` dan 36 pada `ulang`. Semua berada di atas batas atas kelompoknya; tidak ada outlier di bawah batas bawah. Kandidat tersebut tetap dipertahankan karena nilai ekstrem tidak otomatis merupakan kesalahan pengukuran.

## Interpretasi visualisasi

1. **Histogram.** Keenam panel memperlihatkan konsentrasi observasi pada nilai relatif rendah dengan ekor kanan yang panjang, selaras dengan skewness positif dan maksimum yang jauh dari kuartil ketiga. Status respons berbeda antar kondisi: `acak` seluruhnya non-OK, sedangkan `ulang` seluruhnya OK.
2. **Boxplot.** Median `acak` berada pada 14,112–14,550 ms, sementara median `ulang` berada pada 10,566–10,685 ms. Sebaran tengah antarkelompok relatif lebih rapat daripada rentang yang dibentuk oleh titik-titik ekstrem. Boxplot menampilkan kandidat outlier tanpa menghapusnya. Perbedaan kondisi tidak boleh disebut efek cache karena status responsnya tidak setara.
3. **Scatter RTT dan waktu query ulang.** Grafik menampilkan 30 titik resolver×putaran, dengan rata-rata waktu `ulang`+`ok` pada sumbu Y. Tidak tampak pola naik atau turun yang konsisten lintas resolver. Sebagai contoh, RTT maksimum DNS bawaan jaringan (31,542 ms) berpasangan dengan rata-rata waktu query ulang 11,842 ms, bukan dengan waktu DNS maksimum. Ini adalah pengamatan visual, bukan uji signifikansi atau bukti kausal.

## Batas interpretasi

Hasil ini bersifat deskriptif untuk satu perangkat, satu jaringan, dan satu sesi. `waktu_ms` mengukur durasi resolusi melalui dnspython, termasuk overhead Python dan retry, bukan RTT jaringan murni. Scatter memakai agregasi untuk menghindari pengulangan RTT pada baris-baris yang sama. Analisis inferensial dan pemilihan distribusi belum dilakukan pada tahap P13.

Notebook yang menghasilkan tabel dan visualisasi: [`notebooks/analisis_eda_p13.ipynb`](../notebooks/analisis_eda_p13.ipynb).
