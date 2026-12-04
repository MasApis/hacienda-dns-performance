# Draf hasil simulasi probabilitas dan inferensi — P14

## Data dan peluang empiris

Analisis menggunakan 600 observasi dari satu sesi pengukuran pada satu laptop dan satu koneksi Wi-Fi. Waktu resolusi dicatat oleh dnspython dalam milidetik dan mencakup overhead Python serta retry. Kondisi `ulang` terdiri dari 300 respons OK. Kondisi `acak` terdiri dari 270 NXDOMAIN dan 30 NoAnswer. Karena jenis respons berbeda antara kedua prosedur, peluang lintas kondisi juga mencerminkan perbedaan jenis respons dan tidak mengisolasi pengaruh cache.

Ambang ilustratif **< 20 ms** ditetapkan sebelum perhitungan peluang, fitting, dan uji P14. Nilai ini membulatkan kisaran batas atas IQR kondisi acak pada EDA P13 (20,3–22,3 ms). Proporsi adalah jumlah durasi di bawah ambang dibagi jumlah observasi pada kelompok tersebut.

| Kondisi dan status | Google | Cloudflare | DNS bawaan jaringan |
|---|---:|---:|---:|
| Ulang, OK | 90/100 (90%) | 95/100 (95%) | 91/100 (91%) |
| Acak, seluruh status | 82/100 (82%) | 82/100 (82%) | 79/100 (79%) |
| Acak, NXDOMAIN | 74/90 (82,22%) | 73/90 (81,11%) | 69/90 (76,67%) |
| Acak, NoAnswer | 8/10 (80%) | 9/10 (90%) | 10/10 (100%) |

NoAnswer hanya mencakup subdomain acak GitHub. Proporsi di atas mendeskripsikan observasi sesi ini.

## Estimasi distribusi dan simulasi

EDA P13 menunjukkan waktu positif dengan ekor kanan panjang. P14 menggunakan maximum likelihood SciPy untuk membandingkan lognormal, gamma, eksponensial, dan normal secara terpisah per resolver, kondisi, dan status. Distribusi positif memakai parameter lokasi tetap pada 0 ms. Lognormal memiliki AIC terendah pada semua sembilan kelompok. Pada DNS bawaan jaringan untuk NoAnswer, selisih AIC terhadap gamma hanya 0,026. Dengan sepuluh observasi pada kelompok tersebut, pilihan distribusi masih tidak pasti. AIC membandingkan kecocokan marginal dan jarak KS dilaporkan sebagai ukuran deskriptif. Interval parameter belum diestimasi.

| Kondisi dan status | Resolver | n | Shape | Scale (ms) | AIC | Jarak KS |
|---|---|---:|---:|---:|---:|---:|
| Ulang, OK | Google | 100 | 0,4924 | 12,6103 | 652,9787 | 0,2952 |
| Ulang, OK | Cloudflare | 100 | 0,4919 | 12,2653 | 647,2626 | 0,2913 |
| Ulang, OK | DNS bawaan jaringan | 100 | 0,5010 | 12,3425 | 652,1684 | 0,3153 |
| Acak, NXDOMAIN | Google | 90 | 0,6250 | 18,0192 | 695,2659 | 0,3276 |
| Acak, NXDOMAIN | Cloudflare | 90 | 0,7429 | 19,4152 | 739,8125 | 0,3536 |
| Acak, NXDOMAIN | DNS bawaan jaringan | 90 | 0,7094 | 19,2959 | 730,3793 | 0,3348 |
| Acak, NoAnswer | Google | 10 | 0,8964 | 21,6462 | 91,6882 | 0,4300 |
| Acak, NoAnswer | Cloudflare | 10 | 0,2102 | 14,5726 | 54,7677 | 0,3640 |
| Acak, NoAnswer | DNS bawaan jaringan | 10 | 0,0993 | 14,9300 | 40,2626 | 0,1922 |

Simulasi NumPy menghasilkan 100.000 nilai per kelompok dengan seed 1404. Pada Google untuk ulang/OK, mean empiris dan simulasi masing-masing 15,266 dan 14,261 ms, median 10,566 dan 12,646 ms, serta P90 18,895 dan 23,678 ms. Proporsi di bawah 20 ms adalah 90,0% pada data dan 82,5% pada simulasi. Pada NXDOMAIN, proporsi simulasi berada di 51,68–56,95%, sementara data empiris berada di 76,67–82,22%. Selisih tersebut menunjukkan bahwa lognormal dengan AIC terendah masih melewatkan bagian penting dari sebaran yang teramati. Kesimpulan penelitian menggunakan observasi empiris.

## Uji perbedaan antarresolver

Pada tiap kondisi-status, median waktu dihitung dari domain yang sama untuk ketiga resolver dalam satu putaran. Ada 10, 9, dan 1 domain per putaran pada strata ulang/OK, acak/NXDOMAIN, dan acak/NoAnswer. Setiap uji memakai 10 blok putaran berpasangan. H0 menyatakan bahwa label resolver dapat dipertukarkan di dalam blok. H1 menyatakan setidaknya satu resolver cenderung memiliki peringkat berbeda. Uji omnibus bersifat nondireksional.

Diagnostik Shapiro–Wilk atas selisih berpasangan memberi p < 0,05 pada delapan dari sembilan pasangan. SD selisih juga bervariasi, misalnya 4,47–51,80 ms untuk NoAnswer. Desain berpasangan tidak memenuhi asumsi independensi antarresolver, dan diagnostik selisih kurang mendukung ANOVA pengukuran berulang. Statistik Friedman dikalibrasi memakai 199.999 permutasi label dalam blok (seed 1405). Pendekatan ini menghindari aproksimasi chi-kuadrat untuk tiga resolver dan sepuluh blok. P-value disesuaikan dengan Holm untuk tiga uji pada α = 0,05. [Dokumentasi statistik Friedman SciPy](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.friedmanchisquare.html)

| Kondisi dan status | Friedman Q | Kendall W | p permutasi | p Holm | Keputusan |
|---|---:|---:|---:|---:|---|
| Ulang, OK | 0,0 | 0,00 | 1,000000 | 1,000000 | Gagal menolak H0 |
| Acak, NXDOMAIN | 2,4 | 0,12 | 0,367130 | 1,000000 | Gagal menolak H0 |
| Acak, NoAnswer | 1,8 | 0,09 | 0,436485 | 1,000000 | Gagal menolak H0 |

Ketiga uji gagal menolak H0 pada sesi yang diamati. Hasil tersebut tidak membuktikan ketiga resolver setara. Interpretasi bergantung pada keterpertukaran label di bawah H0 dan permutasi independen antarputaran. Kemungkinan ketergantungan temporal, sepuluh blok, dan cakupan satu sesi membatasi inferensi ke jaringan atau waktu lain.

[Tabel lengkap, kurva CDF, dan kode reproduksi](../notebooks/analisis_probabilitas_p14.ipynb).

