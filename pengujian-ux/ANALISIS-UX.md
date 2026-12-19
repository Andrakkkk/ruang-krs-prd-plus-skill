# Analisis UX Ruang KRS

[Indeks pengujian](README.md) · [Perbandingan tampilan](../PERBANDINGAN.md)

## Tujuan dan metode

Wawancara awal pada Worksheet 5 mengidentifikasi kebiasaan membandingkan dua jadwal dengan berpindah tab. Worksheet 7 menempatkan pemeriksaan bentrok sebagai titik kritis. Evaluasi ini menelusuri langkah T1–T3 untuk memeriksa apakah informasi yang diperlukan tersedia pada saat keputusan diambil.

[Tiga jawaban kuesioner](ANALISIS-KUESIONER.md) memberi gambaran pengalaman peserta saat mencoba versi PRD + UX Skill. Pemeriksaan teknis membandingkan kedua versi secara terpisah. Prioritas mempertimbangkan dampak kesalahan terhadap pilihan kelas dan kepastian penyimpanan.

## Temuan dari jawaban peserta

| Prioritas | Temuan | Rekomendasi dan ukuran uji ulang |
|---|---|---|
| Tinggi · T2 | Skor kemudahan terendah (4,00). P01 membutuhkan bantuan. P03 mempertimbangkan kursi dan menyebut kelas Senin yang bentrok. | Tampilkan pilihan bebas bentrok tepat setelah peringatan. Periksa apakah peserta dapat menjelaskan irisan 40 menit dan memilih B atau F pada Rabu tanpa menghapus kelas pertama. |
| Tinggi · T3 | Dua peserta melaporkan selesai mandiri. Hanya P01 menyebut kedua mata kuliah dan total 6 SKS. P03 meragukan perubahan SKS dan belum mencoba tugas ini. | Perjelas perbedaan draf, batas 24 SKS, dan hasil tersimpan. Minta peserta memuat ulang lalu menunjukkan kedua kelas dan 6 SKS tanpa bantuan. |
| Sedang · T1 | P03 meminta bantuan kakak tingkat. P01 menyarankan panduan awal yang lebih jelas. | Uji petunjuk singkat. Periksa apakah pengguna baru dapat menemukan hari dan jam Rekayasa Interaksi A, lalu menambahkannya ke draf 3 SKS. |
| Sedang · Lintas tugas | P03 mengusulkan jadwal mingguan yang terisi otomatis. P01 dan P02 biasa membandingkan jadwal satu per satu. | Bandingkan ringkasan mingguan dengan tampilan sekarang. Catat jumlah perpindahan halaman dan ketepatan mendeteksi bentrok. |

Tiga respons belum cukup untuk menggeneralisasi hasil. Pada uji ulang, pisahkan pertanyaan hari, jam, kelas, dan total SKS. Lewati pertanyaan hasil bila tugas belum dicoba. Catat bantuan dan periksa hasil di layar dengan persetujuan peserta.

## Pemeriksaan teknis kedua versi

Pemeriksaan pada 13 dan 18 Desember 2026 menggunakan alur yang sama. Pengujian ulang pada 18 Desember membandingkan kedua versi pada lebar 360 piksel.

| Prioritas | Bukti dan dampak potensial | Perubahan dan ukuran uji ulang |
|---|---|---|
| Tinggi · T3 · UXR-07 | [Navigasi awal](bukti-antarmuka/prd-hasil.jpg) menyebut 0/24 SKS walaupun ringkasan berisi 6 SKS. Pengguna berisiko mengulang pengisian. | [Versi UX Skill](bukti-antarmuka/skill-hasil.jpg) menampilkan **Hasil tersimpan 6 SKS**. Minta peserta menyebut jumlah SKS dan memastikan kedua kelas tanpa bantuan sesudah memuat ulang. |
| Tinggi · T2 · UXR-03 | Pada [detail awal](bukti-antarmuka/prd-bentrok.jpg), satu rentang jam menunjukkan irisan tanpa menjelaskan jadwal penuh kelas sebelumnya. | [Detail revisi](bukti-antarmuka/skill-bentrok.jpg) membedakan jadwal kelas dan waktu bentrok. Periksa apakah mahasiswa bisa menjelaskan irisan 40 menit dan menemukan kelas Rabu tanpa bantuan. |
| Sedang · T2 · UXR-05 | [Konfirmasi awal](bukti-antarmuka/prd-ganti.jpg) meminta pengguna mengingat jam sebelumnya. | [Konfirmasi revisi](bukti-antarmuka/skill-ganti.jpg) menampilkan kedua jam. Amati apakah peserta dapat menjelaskan perubahan dari pagi ke siang tanpa kembali ke daftar. |
| Rendah · T3 · UXR-02 | Karakter tambahan muncul pada catatan di bawah layar hasil. | Karakter telah diperbaiki di kedua versi. Tangkapan layar perbandingan menunjukkan keadaan pada 18 Desember. |

Prioritas tinggi dipakai untuk risiko salah memilih kelas atau meragukan hasil tersimpan. Prioritas sedang mencakup langkah tambahan yang masih dapat dipulihkan. Prioritas rendah mencakup gangguan tampilan.

## Kesimpulan pemeriksaan

Kedua versi memblokir penambahan kelas yang bentrok. Setelah mengganti Analisis Data F dengan B, keduanya mempertahankan Rekayasa Interaksi A, dua kelas keseluruhan, dan 6 SKS setelah muat ulang. Revisi membedakan angka draf dari angka hasil. Untuk mengukur perbedaan pengalaman pengguna, kedua versi perlu diuji dengan tugas yang setara.

Kriteria T2 juga diperbaiki. Hanya meminta hari Rabu memungkinkan dua jawaban benar, yaitu B pukul 13.00–14.40 dan F pukul 08.00–09.40 WIB. Moderator perlu menilai waktu yang dipilih dan alasan peserta, lalu mencocokkan hasil T3 dengan pilihan tersebut.
