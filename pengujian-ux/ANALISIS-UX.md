# Analisis UX Ruang KRS

[Indeks pengujian](README.md) · [Perbandingan tampilan](../PERBANDINGAN.md)

## Tujuan dan metode

Wawancara awal pada Worksheet 5 mengidentifikasi kebiasaan membandingkan dua jadwal dengan berpindah tab. Worksheet 7 menempatkan pemeriksaan bentrok sebagai titik kritis. Evaluasi ini menelusuri langkah T1–T3 untuk memeriksa apakah informasi yang diperlukan tersedia pada saat keputusan diambil.

Pemeriksaan awal pada 13 Desember 2026 dan pemeriksaan ulang pada 18 Desember menggunakan alur yang sama. Pemeriksaan ulang membandingkan kedua versi pada lebar 360 piksel. Temuan berikut berasal dari perilaku antarmuka. Belum ada observasi peserta untuk mengukur seberapa sering masalah terjadi.

## Masalah dan rekomendasi

| Prioritas | Bukti dan dampak potensial | Perubahan dan ukuran uji ulang |
|---|---|---|
| Tinggi · T3 · UXR-07 | [Navigasi awal](bukti-antarmuka/prd-hasil.jpg) menyebut 0/24 SKS walaupun ringkasan berisi 6 SKS. Pengguna berisiko mengulang pengisian. | [Versi UX Skill](bukti-antarmuka/skill-hasil.jpg) menampilkan **Hasil tersimpan 6 SKS**. Minta peserta menyebut jumlah SKS dan memastikan kedua kelas tanpa bantuan sesudah memuat ulang. |
| Tinggi · T2 · UXR-03 | Pada [detail awal](bukti-antarmuka/prd-bentrok.jpg), satu rentang jam menunjukkan irisan tanpa menjelaskan jadwal penuh kelas sebelumnya. | [Detail revisi](bukti-antarmuka/skill-bentrok.jpg) membedakan jadwal kelas dan waktu bentrok. Periksa apakah mahasiswa bisa menjelaskan irisan 40 menit dan menemukan kelas Rabu tanpa bantuan. |
| Sedang · T2 · UXR-05 | [Konfirmasi awal](bukti-antarmuka/prd-ganti.jpg) meminta pengguna mengingat jam sebelumnya. | [Konfirmasi revisi](bukti-antarmuka/skill-ganti.jpg) menampilkan kedua jam. Amati apakah peserta dapat menjelaskan perubahan dari pagi ke siang tanpa kembali ke daftar. |
| Rendah · T3 · UXR-02 | Karakter tambahan muncul pada catatan di bawah layar hasil. | Karakter dibersihkan pada versi UX Skill. Pemeriksaan ulang memastikan pemisah terbaca pada ponsel. |

Prioritas tinggi dipakai untuk risiko salah memilih kelas atau meragukan hasil tersimpan. Prioritas sedang mencakup langkah tambahan yang masih dapat dipulihkan. Prioritas rendah mencakup gangguan tampilan.

## Kesimpulan pemeriksaan

Kedua versi memblokir penambahan kelas yang bentrok. Setelah mengganti Analisis Data F dengan B, keduanya mempertahankan Rekayasa Interaksi A, dua kelas keseluruhan, dan 6 SKS setelah muat ulang. Revisi membedakan angka draf dari angka hasil. Dampak pada mahasiswa perlu diuji melalui sesi individual.

Kriteria T2 juga diperbaiki. Hanya meminta hari Rabu memungkinkan dua jawaban benar, yaitu B pukul 13.00–14.40 dan F pukul 08.00–09.40 WIB. Moderator perlu menilai waktu yang dipilih dan alasan peserta, lalu mencocokkan hasil T3 dengan pilihan tersebut.
