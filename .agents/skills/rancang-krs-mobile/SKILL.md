---
name: rancang-krs-mobile
description: Rancang dan verifikasi alur KRS mahasiswa semester 7 di Ruang KRS, dari filter katalog dan riwayat nilai sampai konfirmasi, aksesibilitas ponsel, serta pemulihan draf dan hasil.
---

# Rancang KRS Mobile

## Acuan proyek

- Baca [PRD di README](../../../README.md#product-requirements-document) untuk lingkup, data demo, aturan bentrok, dan batas simulasi 24 SKS. Gunakan riwayat nilai simulasi dan blokir pengambilan ulang seluruh kelas mata kuliah yang bernilai A.
- Gunakan [UX Specification](../../../UX-SPEC.md) untuk layar dan alur, [Design System](../../../DESIGN-SYSTEM.md) untuk token serta komponen, dan [Interaction Specification](../../../INTERACTION-SPEC.md) untuk konfirmasi, fokus, dan pemulihan.
- Pilih kasus terdampak dari [Acceptance Criteria](../../../ACCEPTANCE-CRITERIA.md). Dokumen proyek menyimpan rincian; jangan menyalinnya menjadi aturan baru di skill.

Buka [struktur aplikasi](../../../README.md#struktur-aplikasi) untuk menemukan tampilan, aturan jadwal, penyimpanan, dan CSS di folder `ruang-krs/`. Gunakan penanda simulasi pada pengajuan dan hasil. Matriks jadwal mingguan, integrasi InfoKHS, dan aturan akademik resmi berada di luar lingkup demo.

## Menerapkan skill pada perubahan

1. Pilih satu tugas mahasiswa dan titik keputusannya. Untuk permintaan tentang pengulangan mata kuliah, misalnya, tugasnya adalah menemukan kelas yang boleh diulang dan memahami alasan kelas lain terkunci. Hubungkan dengan kebutuhan di PRD dan perilaku layar dalam spesifikasi UX.
2. Jalankan skenario awal dari katalog, lalu buka kandidat yang sama melalui tautan detail. Tentukan informasi yang harus terlihat sebelum mahasiswa bertindak serta fokus yang harus diterima ketika ia kembali atau membatalkan.
3. Gunakan data kelas di `src/data/courses.js` dan hasil pemeriksaan di `src/domain/schedule.js` untuk menentukan label dan tindakan. Ubah komponen layar di `src/ui/` dan pengendali interaksi di `src/app.js` sesuai kebutuhan. Satu keputusan akademik harus memberi hasil yang konsisten di katalog, detail, konfirmasi, dan draf yang dipulihkan.
4. Jalankan skenario yang terdampak dari awal sampai selesai. Catat layar, ukuran viewport, pilihan yang digunakan, hasil yang terlihat, dan kasus yang masih belum diuji di changelog atau laporan pengujian.

## Katalog dan kelayakan pengambilan

- Bedakan huruf **kelas A–I** dari **nilai akhir A**. Tampilkan semester mata kuliah dan riwayat nilainya sebelum pengguna membuka pilihan kelas. Saat mata kuliah sudah bernilai A, pengguna tetap bisa membaca jadwal dan silabus. Jelaskan mengapa semua kelasnya terkunci, termasuk jika detail dibuka langsung.
- Nilai B atau C memberi kesempatan mengulang. Periksa kuota, waktu kelas, bentrok, dan batas 24 SKS sebelum mengaktifkan penambahan. Tepat 24 SKS boleh disimpan. Saat mengganti kelas, hitung proyeksi setelah mengeluarkan kelas lama dari mata kuliah tersebut.
- Filter semester dan riwayat berlaku pada mata kuliah. Terapkan filter hari dan kuota pada kelas yang sama. Perbarui jumlah mata kuliah yang cocok. Jika kosong, pertahankan pilihan filter dan sediakan tindakan untuk menghapusnya.
- Saat membuka silabus, tampilkan topik dan dosen untuk mata kuliah yang dipilih. Beri dialog nama yang dapat dibaca pembaca layar, sediakan tombol tutup dan dukung Escape. Kembalikan fokus ke tombol silabus yang membuka dialog.

## Informasi dan keputusan kelas

- Pertahankan karakter ruang kerja akademik serta token sistem desain: latar hangat, teks gelap, banner kuning, tombol biru, dan angka waktu berlebar konsisten. Gunakan panel draf desktop dan akses total SKS pada navigasi ponsel tanpa menutup isi.
- Susun identitas kelas, hari dan jam WIB, kuota, dosen, lalu tindakan secara konsisten. Bedakan kuota penuh, waktu belum diketahui, dan bentrok dengan draf. Jika waktu belum tersedia, jelaskan bahwa jadwal belum dapat diperiksa.
- Tampilkan nama kelas penyebab serta rentang irisan dekat alternatif yang bentrok. Sediakan jalan kembali ke alternatif. Jam yang hanya bersentuhan tidak bentrok; penggantian kelas mengabaikan pilihan lama dari mata kuliah yang sama saat memeriksa jadwal dan SKS.
- Terapkan tambah atau ganti setelah konfirmasi identitas kelas. Pertahankan hasil terakhir saat draf berubah. Tindakan dari tab dengan draf usang harus ditahan dan meminta pengguna meninjau data terbaru; jangan mengklaim perlindungan serentak penuh bila Web Locks tidak tersedia.

## Konteks dan fokus keyboard

- Saat detail kembali ke pilihan mata kuliah yang sama, pulihkan fokus ke tautan **Lihat detail kelas** pembukanya. Saat pilihan kembali ke penawaran, pulihkan fokus ke kartu mata kuliah jika masih tampil. Pertahankan kueri selama navigasi dalam halaman; jangan menjanjikan kueri bertahan setelah muat ulang.
- Membuka konfirmasi memfokuskan tombol setuju; **Batal** memulihkan fokus ke tambah/ganti. Setelah hapus, fokus menuju tombol hapus berikutnya atau tautan penawaran bila draf kosong.
- Saat menyimpan hasil, fokus menuju pesan proses. Jika gagal dan Tinjau KRS masih terbuka, kembalikan fokus ke simpan. Perpindahan lain memfokuskan judul layar; pembukaan pertama mempertahankan posisi awal peramban.
- Penyelesaian simpan draf tidak boleh menarik pengguna dari layar yang sudah dipilihnya. Ikuti aturan keadaan terbaru pada spesifikasi interaksi.

## Verifikasi sesuai perubahan

- Konfirmasi dan fokus: **AC05-01**, **AC05-02**, **AC05-03**, **AC05-04**, serta **AC01-03**.
- Penyimpanan dan pemulihan: utamakan **AC06-01** dan **AC06-02**; tambahkan **AC06-03** sampai **AC06-05** jika jalur kegagalan, muat ulang, atau pemisahan draf/hasil berubah.
- Dua tab dan penyelesaian asinkron: **AC06-06** untuk hasil terbaru, **AC06-07** untuk tambah/ganti/hapus/simpan dari draf lama, dan **AC06-08** untuk perpindahan layar selama simpan.
- Untuk perubahan visual atau aturan pemilihan, periksa **AC01-01** pada lebar 360 px dan desktop, serta kasus bentrok, jam bersentuhan, status, atau SKS yang terdampak. Catat hasil aktual dan batas pemeriksaan; kriteria penerimaan bukan bukti keberhasilan uji pengguna.


### Skenario untuk demo atau regresi

| Tugas yang diuji | Hasil yang perlu diamati |
|---|---|
| Filter Semester 1 lalu pilih **Sudah A**. Buka Dasar Pemrograman kelas I, termasuk melalui tautan langsung. | Empat mata kuliah terkunci muncul pada filter. Detail tetap menjelaskan nilai A dan penambahan tidak tersedia. |
| Ubah filter ke **Belum mendapat A**. Buka silabus Kalkulus, tekan Escape, lalu pilih kelas I dengan draf kosong. | Dua mata kuliah cocok. Fokus kembali ke pemicu silabus. Kalkulus bernilai B dan bisa ditambahkan setelah konfirmasi. |
| Tambahkan Rekayasa Interaksi A lalu buka Analisis Data A. Bandingkan dengan Desain Produk Digital A. | Analisis Data beririsan pada Senin 09.00–09.40 WIB. Desain Produk Digital mulai tepat pukul 09.40 WIB dan dapat dipilih jika syarat lain terpenuhi. |
| Isi delapan kelas semester 7 sesuai skenario di README. Buka Kalkulus A, lalu simpan draf dari Tinjau KRS. | Kelas tambahan menampilkan proyeksi 27 SKS dan terblokir. Draf 24 SKS dapat disimpan dan dibaca lagi setelah muat ulang. |
