# Changelog Ruang KRS

## 19 Desember 2026 · Indeks penilaian akhir

- Menambahkan [indeks poin 4.1–4.10](README.md#penilaian-akhir-worksheet-13) di awal README agar pembaca dapat langsung membuka PRD, spesifikasi UX, kode sumber, demo, dan perbandingan kedua versi.

## 19 Desember 2026 · Hasil pengujian Worksheet 13

- Menautkan [laporan akhir](https://drive.google.com/file/d/1a4-Em8VRSjcdbxstBhQ6y27c3b2ZWd_f/view) dan [bukti penyebaran](https://drive.google.com/file/d/1muQc_L1yTmdK-dJQ3GavgGfRErexQg8z/view) dari indeks pengujian.
- Memperbarui analisis berdasarkan tiga tanggapan Google Forms. Peserta melaporkan enam dari delapan percobaan selesai mandiri, dengan rata-rata kemudahan 4,43 dari 5 untuk tujuh skor.
- Memisahkan jawaban peserta dari pemeriksaan teknis kedua versi serta merumuskan prioritas dan ukuran keberhasilan uji ulang.

## 18 Desember 2026 · Evaluasi antarmuka dan perbandingan

- Menambahkan konteks waktu pada pesan bentrok dan dua jadwal pada konfirmasi penggantian kelas.
- Menyamakan total di navigasi halaman Hasil dengan ringkasan tersimpan. Memperbaiki karakter pemisah di judul dan catatan halaman.
- Memeriksa bentrok UX301-A dengan UX302-A, penggantian UX302-F ke UX302-B, dan hasil 6 SKS setelah muat ulang pada tampilan 360 piksel. Memeriksa total pada desktop 1280 piksel. Cakupan meliputi bagian utama AC03-01, AC03-03 dan AC06-01. Skenario lain tidak diuji ulang secara menyeluruh.
- Menambahkan [perbandingan kedua versi](PERBANDINGAN.md) dan [instrumen serta evaluasi UX](pengujian-ux/). Pemeriksaan teknis ini mendokumentasikan perilaku aplikasi.

## 30 November 2026 · Presentasi progres Worksheet 12

- Menampilkan seluruh PRD versi 1.1 di README beserta tautan demo, source code, dan changelog.
- Mengaktifkan deployment GitHub Pages dari cabang `main` untuk aplikasi di folder `ruang-krs/`.
- Memeriksa demo publik di Chrome pada lebar 360 px. Filter semester dan nilai, penguncian kelas bernilai A, pengembalian fokus dari silabus, dan penyimpanan hasil hingga muat ulang lulus.
- Melengkapi UX Skill dengan prosedur desain, aturan filter dan riwayat nilai, serta skenario verifikasi katalog dan dialog silabus.


## 24 November 2026 · Penawaran semester ganjil dan riwayat nilai

- Memperluas katalog menjadi 26 mata kuliah dengan 234 kelas A–I untuk mahasiswa semester 7. Kelas lama tetap dapat diakses melalui tautan dan draf tersimpan.
- Menaikkan batas menjadi 24 SKS dan menambahkan filter semester serta riwayat nilai. Nilai A memblokir pengambilan ulang semua kelas mata kuliah tersebut.
- Menguji katalog di Chrome pada lebar 360 dan 1440 px, termasuk pengulangan Kalkulus kelas I, pemblokiran Dasar Pemrograman kelas I, penyimpanan tepat 24 SKS serta penolakan proyeksi 27 SKS.


## 24 November 2026 · UI portal mahasiswa

- Menerapkan navigasi adaptif, banner pengisian, ringkasan beban studi, katalog kelas, dan jadwal mingguan berdasarkan isi draf.
- Menambahkan filter hari dan kuota, status bentrok di katalog, serta dialog contoh silabus dan dosen untuk tiap mata kuliah.
- Mempertahankan empat mata kuliah simulasi, batas 8 SKS, dan konfirmasi sebelum kelas masuk ke draf.
- Memeriksa katalog, kombinasi filter, dialog, dan pengembalian fokus di Chrome pada lebar 360, 768, dan 1440 px.


## Unreleased

### Dokumentasi

- Memperjelas README proyek, panduan menjalankan prototipe, dan urutan demonstrasi untuk peninjauan Worksheet 12.
- Melengkapi dokumentasi eksperimen PRD + Skill dengan spesifikasi UX, sistem desain, spesifikasi interaksi, kriteria penerimaan, dan panduan agen AI.
- Menata keenam dokumen spesifikasi mengikuti struktur template dosen. PRD tetap identik antarversi, dan ID kriteria serta catatan pengujian sebelumnya dipertahankan.
- Menempatkan sumber aplikasi dalam folder `ruang-krs/` dan memperbarui tautan, petunjuk menjalankan proyek, serta rujukan verifikasi pada Skill Rancang KRS Mobile.

### Struktur kode

- Memisahkan data penawaran, validasi jadwal, penyimpanan, navigasi, dan logika tindakan ke modul tersendiri.
- Menempatkan template lima layar dan komponen bersama dalam `src/ui/`. Memisahkan gaya dasar, tata letak, komponen, dan gaya responsif dalam `assets/css/`.

### Perbaikan

- Mempertahankan hasil KRS terakhir ketika draf diubah dari tab lain.
- Menahan tindakan yang memakai draf lama ketika tab lain sudah menyimpan pilihan baru. Pengguna melihat draf terbaru beserta pesan untuk meninjau ulang sebelum melanjutkan.
- Mempertahankan layar yang dipilih pengguna jika penyimpanan draf selesai setelah pengguna berpindah layar.
- Meneruskan tautan demo lama dari root repo ke folder aplikasi, termasuk parameter URL dan fragmen rutenya.
- Mempertahankan layar pilihan pengguna jika penyimpanan hasil akhir selesai setelah pengguna berpindah layar.

### Verifikasi

- Mengulang alur demo di Chrome pada lebar 360 dan 1440 px. Skenario dua tab dan perpindahan layar tercatat pada [kriteria penerimaan](ACCEPTANCE-CRITERIA.md#hasil-verifikasi-pembaruan).
- Memeriksa pembukaan folder `ruang-krs/` dari berkas lokal dan server statis, termasuk pemulihan rute detail kelas dari tautan root.
- Menguji ulang versi modular pada lebar 360 dan 1440 px. Tampilan penawaran dan peringatan bentrok pada kedua ukuran sama dengan hasil sebelum pemisahan berkas.

## 1.0.0

### Alur pemilihan kelas

- Menyediakan lima layar terhubung untuk penawaran, pilihan kelas, detail kelas, tinjau KRS, dan hasil simulasi.
- Menampilkan waktu 24 jam WIB, kuota, dosen, status penuh, dan waktu yang belum tersedia.
- Mencantumkan bentrok, kelas dalam draf yang terdampak, dan interval irisan pada daftar alternatif. Kelas yang waktunya hanya bersentuhan ditandai bebas bentrok.
- Menerapkan konfirmasi yang menyebut nama kelas, penggantian kelas untuk mata kuliah yang sama, penghapusan, dan batas simulasi 8 SKS.

### Penyimpanan dan antarmuka

- Menyimpan draf dan hasil secara terpisah dengan status pemrosesan, umpan balik berhasil dan gagal, serta pemulihan hasil setelah pemuatan ulang.
- Menggunakan palet hangat, teks biru tua, aksen merah bata, angka tabular untuk jam, dan panel draf pada desktop. Pada ponsel, total SKS draf ditampilkan di navigasi utama.
- Mempertahankan pencarian dan memulihkan fokus saat pengguna menelusuri pilihan kelas.

### Verifikasi

- Memeriksa lima layar di Chrome pada lebar 360 dan 1440 px.
- Memeriksa pencarian kosong, pemulihan fokus, bentrok parsial, jam bersebelahan, kelas penuh, waktu belum tersedia, pembatalan konfirmasi, penggantian, penghapusan, batas SKS, kegagalan penyimpanan, dan pemuatan ulang hasil.
