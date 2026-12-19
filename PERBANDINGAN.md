# Perbandingan PRD Only dan PRD + UX Skill

[Demo PRD Only](https://andrakkkk.github.io/ruang-krs-prd-only/ruang-krs/) · [Demo PRD + UX Skill](https://andrakkkk.github.io/ruang-krs-prd-plus-skill/ruang-krs/) · [Pengujian UX](pengujian-ux/)

## Dasar perbandingan

Kedua repositori memuat PRD dan changelog. Versi PRD Only [mengadopsi antarmuka](https://github.com/Andrakkkk/ruang-krs-prd-only/commit/df4379e) dari [versi portal yang sama](https://github.com/Andrakkkk/ruang-krs-prd-plus-skill/commit/abc3cfe). Pada awal pemeriksaan, kode aplikasi di [PRD Only](https://github.com/Andrakkkk/ruang-krs-prd-only/tree/59fee23/ruang-krs) dan [PRD + UX Skill](https://github.com/Andrakkkk/ruang-krs-prd-plus-skill/tree/76f547f/ruang-krs) hanya berbeda di modul penyimpanan. Tabel ini membandingkan revisi setelah evaluasi antarmuka. Riwayat bersama tersebut membatasi kesimpulan tentang pengaruh penggunaan skill.

| Aspek | PRD Only | PRD + UX Skill |
|---|---|---|
| Acuan kerja | [PRD dan aturan produk](https://github.com/Andrakkkk/ruang-krs-prd-only#product-requirements-document) | [PRD](README.md), [panduan agen](AGENTS.md), [skill](.agents/skills/rancang-krs-mobile/SKILL.md), [UX](UX-SPEC.md), [desain](DESIGN-SYSTEM.md), [interaksi](INTERACTION-SPEC.md), [kriteria penerimaan](ACCEPTANCE-CRITERIA.md) |
| Katalog dan aturan | 26 mata kuliah, 234 kelas, maksimal 24 SKS, nilai A terkunci | Katalog dan aturan yang sama |
| Sumber data | Demo statis dan opsi PHP dengan [SQLite](https://github.com/Andrakkkk/ruang-krs-prd-only/tree/main/database) | Katalog JavaScript lokal untuk demo statis |
| Penyimpanan | Kunci tersendiri dengan pembacaan draf versi lama | Kunci terpisah untuk versi UX Skill |
| Bentrok | Nama kelas yang bentrok dan waktu irisannya | Jam penuh kelas yang sudah dipilih serta label **Waktu bentrok** diikuti jam irisan |
| Penggantian | Konfirmasi berisi jadwal baru. Kelas lama disebut dalam pesan sebelumnya. | Konfirmasi menampilkan **Semula** dan **Pengganti** beserta jam masing-masing |
| Setelah menyimpan | Navigasi menunjukkan draf 0/24 SKS, ringkasan menunjukkan hasil 6 SKS | Navigasi pada halaman Hasil dan ringkasannya sama-sama menunjukkan 6 SKS. Halaman lain tetap menampilkan draf. |

## Pemeriksaan berpasangan pada 18 Desember 2026

Pemeriksaan dilakukan pada salinan lokal, lebar 360 piksel, dengan penyimpanan terpisah. Versi PRD Only menggunakan katalog PHP dan SQLite. Versi PRD + UX Skill menggunakan katalog statis. Urutan tindakan sama pada kedua versi.

1. Tambahkan Rekayasa Interaksi A, Senin pukul 08.00–09.40 WIB. Buka Analisis Data A yang dimulai pukul 09.00. Keduanya menolak penambahan karena irisan 40 menit.
2. Pilih Analisis Data F pada Rabu pagi. Ganti ke B pada Rabu siang. Draf tetap 6 SKS. Pergantian ini khusus untuk memeriksa konfirmasi. Pada tugas pengguna, B maupun F memenuhi syarat.
3. Simpan dan muat ulang halaman. Kedua versi mempertahankan dua kelas dan 6 SKS. Tangkapan layar berikut merekam hasil pemeriksaan teknis.

| Tahap | PRD Only | PRD + UX Skill |
|---|---|---|
| Bentrok | ![PRD Only saat bentrok](pengujian-ux/bukti-antarmuka/prd-bentrok.jpg) | ![UX Skill saat bentrok](pengujian-ux/bukti-antarmuka/skill-bentrok.jpg) |
| Konfirmasi ganti | ![PRD Only saat mengganti kelas](pengujian-ux/bukti-antarmuka/prd-ganti.jpg) | ![UX Skill saat mengganti kelas](pengujian-ux/bukti-antarmuka/skill-ganti.jpg) |
| Hasil | ![PRD Only sesudah muat ulang](pengujian-ux/bukti-antarmuka/prd-hasil.jpg) | ![UX Skill sesudah muat ulang](pengujian-ux/bukti-antarmuka/skill-hasil.jpg) |

## Hubungan dengan hasil pengujian pengguna

Tiga mahasiswa mengisi [kuesioner untuk versi PRD + UX Skill](pengujian-ux/ANALISIS-KUESIONER.md). Mereka melaporkan enam penyelesaian mandiri dari delapan percobaan. Pada tugas bentrok, satu peserta tetap menyebut kelas Senin yang beririsan. Temuan ini mendukung pengujian lanjutan atas kejelasan alternatif hari Rabu. Karena peserta hanya mencoba satu versi, angka tersebut tidak mengukur selisih kinerja kedua versi.

## Kesimpulan

Kedua aplikasi memberi hasil akademik yang sama pada alur ini. Revisi UX Skill memperlihatkan konteks keputusan dan memperjelas angka yang merujuk pada hasil tersimpan. Pengaruh perubahan terhadap waktu, kesalahan, atau kemudahan perlu diukur bersama mahasiswa. Durasi pengembangan dan jumlah iterasi desain tidak diukur secara konsisten.
