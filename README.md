# Ruang KRS — PRD + UX Skill

Ruang KRS membantu mahasiswa UMM membandingkan jadwal, menghindari bentrok, dan menyusun rencana studi hingga 24 SKS melalui ponsel.

**[Buka website](https://andrakkkk.github.io/ruang-krs-prd-plus-skill/ruang-krs/)** · **[Bandingkan kedua versi](PERBANDINGAN.md)** · **[Laporan pengujian UX (PDF)](https://drive.google.com/file/d/1a4-Em8VRSjcdbxstBhQ6y27c3b2ZWd_f/view)**

## Penilaian Akhir Worksheet 13

| Poin | Dokumen dan tautan | Isi yang dapat diperiksa |
|:---:|---|---|
| **4.1** | [PRD dalam README.md](#product-requirements-document) | Kebutuhan pengguna, tujuan produk, aturan KRS, dan kriteria penerimaan dalam 12 bagian. |
| **4.2** | [CHANGELOG.md](CHANGELOG.md) | Riwayat pengembangan, perbaikan antarmuka, dan hasil pemeriksaan. |
| **4.3** | [ACCEPTANCE-CRITERIA.md](ACCEPTANCE-CRITERIA.md) | Skenario uji dan hasil yang diharapkan saat memilih, mengganti, atau menyimpan kelas. |
| **4.4** | [AGENTS.md](AGENTS.md) | Panduan agen AI untuk membaca spesifikasi, menerapkan perubahan, dan menguji hasilnya. |
| **4.5** | [DESIGN-SYSTEM.md](DESIGN-SYSTEM.md) | Warna, tipografi, komponen, dan tata letak responsif. |
| **4.6** | [INTERACTION-SPEC.md](INTERACTION-SPEC.md) | Perilaku tombol, peringatan bentrok, konfirmasi, dan pemulihan kesalahan. |
| **4.7** | [UX-SPEC.md](UX-SPEC.md) | Tujuan pengguna, struktur lima layar, dan alur penyusunan KRS. |
| **4.8** | [Kode sumber proyek](ruang-krs/) | Berkas HTML, CSS, JavaScript, dan katalog simulasi berisi 26 mata kuliah dengan 234 kelas. |
| **4.9** | [Website Ruang KRS](https://andrakkkk.github.io/ruang-krs-prd-plus-skill/ruang-krs/) | Demo interaktif dari pemilihan kelas hingga pemeriksaan hasil tersimpan. |
| **4.10** | [Perbandingan PRD Only dan PRD + UX Skill](PERBANDINGAN.md) | Enam tangkapan layar yang membandingkan peringatan bentrok, konfirmasi ganti kelas, dan ringkasan SKS. |

**UX Skill** · [Rancang KRS Mobile (SKILL.md)](.agents/skills/rancang-krs-mobile/SKILL.md) memandu penerapan spesifikasi saat merancang dan menguji antarmuka ponsel.

**Contoh perbedaan kedua versi** · Saat mahasiswa mengganti kelas, [PRD Only](https://github.com/Andrakkkk/ruang-krs-prd-only) menampilkan jadwal baru di dialog konfirmasi. PRD + UX Skill menampilkan jadwal **Semula** dan **Pengganti** sekaligus agar mahasiswa dapat memeriksa perubahan sebelum menyetujuinya.

[Hasil pengujian UX](pengujian-ux/) · [Petunjuk menjalankan proyek](#menjalankan-prototipe) · [Struktur aplikasi](#struktur-aplikasi) · [Salinan PRD.md](PRD.md)

---

## Product Requirements Document

**Versi 1.1** · Rekayasa Interaksi · Berdasarkan Worksheet 8 (UX Requirements).

## 1. Product Overview

### 1.1 Latar Belakang

Mahasiswa UMM yang memilih kelas melalui ponsel harus memahami waktu kuliah, membandingkan alternatif, dan memeriksa apakah jadwal beririsan. Worksheet 8 mencatat bahwa pengguna harus menafsirkan kode waktu, berpindah tab saat memeriksa jadwal, dan mencari informasi kelas pada tata letak yang kurang sesuai untuk ponsel.

### 1.2 Product Vision

Ruang KRS menyediakan satu alur untuk membaca penawaran, membandingkan kelas, memeriksa bentrok sebelum mengubah draf, dan meninjau hasil pemilihan. Antarmuka menampilkan identitas Ruang KRS dan menandai data serta hasil pengajuan sebagai simulasi.

### 1.3 Target Pengguna

Mahasiswa aktif UMM yang memprogram KRS secara mandiri melalui peramban ponsel. Ruang lingkup mencakup mahasiswa yang sudah terbiasa dan yang baru pertama kali memilih kelas.

## 2. User Problem

1. Kode waktu perlu ditafsirkan sebelum kelas dapat dibandingkan.
2. Pemeriksaan bentrok manual mengharuskan pengguna berpindah tab atau memeriksa catatan. Responden melaporkan hampir salah memilih kelas.
3. Penanda ambigu menyulitkan pengguna membedakan jadwal yang belum tersedia dari kuota yang penuh.
4. Tata letak lebar menyulitkan pengguna ponsel menemukan informasi dan tindakan yang dibutuhkan untuk memilih kelas.

### Problem Statement

Mahasiswa yang menyusun KRS melalui ponsel membutuhkan cara untuk membaca waktu, memahami status, dan memeriksa bentrok dalam alur yang sama agar dapat memilih jadwal yang sesuai dan mengetahui hasil penyimpanannya.

## 3. User Persona

**Persona rujukan** — V.A.L dari Worksheet 6 dan 7, mahasiswa yang mengisi KRS secara mandiri melalui ponsel.

### Karakteristik

- Membaca penawaran melalui peramban ponsel dan membandingkan kandidat terhadap pilihan yang sudah dibuat.
- Mahasiswa yang pertama kali mengisi KRS juga memerlukan petunjuk yang jelas mengenai keadaan saat ini dan langkah selanjutnya.

### Goals

- Memilih kelas dengan jadwal yang dapat diikuti.
- Mengetahui bentrok dan total SKS sebelum mengajukan pilihan.
- Memeriksa kelas yang tersimpan pada akhir proses.

### Pain Points

- Jam kuliah dikodekan dan harus diterjemahkan.
- Pemeriksaan manual menuntut pengguna mengingat informasi ketika berganti tab.
- Status jadwal, kuota, dan letak tombol tidak selalu langsung terlihat pada ponsel.

## 4. Product Goals

1. Menyajikan hari, jam, kuota, dan status agar pengguna bisa membandingkan alternatif.
2. Menjelaskan bentrok sebelum kelas masuk draf. Ini merupakan prioritas utama **UXR-03**.
3. Mendukung konfirmasi tambah atau ganti, penghapusan kelas, dan penyimpanan hasil dari ponsel.
4. Memberi kejelasan mengenai isi draf, total SKS, dan hasil yang terakhir tersimpan.

### Success Metrics

| Indikator | Target awal | Cara memeriksa |
|---|---|---|
| Kelima layar dapat digunakan pada 360 px dengan zoom normal | 5 dari 5 layar terbaca tanpa gulir horizontal | Uji antarmuka pada viewport ponsel |
| Pilihan bentrok, jam yang bersentuhan, dan jadwal belum tersedia dibedakan | Semua skenario contoh menampilkan keadaan yang sesuai | Jalankan skenario di bagian 12 |
| Pengguna memahami penyebab bentrok | Sedikitnya 4 dari 5 peserta uji menyebut kelas penyebab bentrok tanpa bantuan | Uji pengguna dengan skenario pemilihan kelas |
| Hasil tetap tersedia setelah muat ulang | Kelas, jadwal, dan total SKS sesuai dengan draf yang berhasil disimpan | Simpan hasil dan muat ulang pada alamat serta profil peramban yang sama |

Angka di atas merupakan sasaran awal. Target pemahaman pengguna perlu diuji langsung pada peserta.

## 5. Functional Requirements

### FR-01 — Penawaran Mata Kuliah

Tampilkan nama, kode, jumlah alternatif, dan SKS. Pengguna dapat mencari berdasarkan nama atau kode, melihat keadaan tanpa hasil, membuka pilihan kelas, dan menuju tinjauan draf.

### FR-02 — Perbandingan Pilihan Kelas

Tampilkan sedikitnya dua alternatif dari satu mata kuliah pada layar yang sama. Tampilkan hari, jam mulai dan selesai dalam format 24 jam WIB, kuota, dan dosen. Gunakan label eksplisit untuk waktu atau dosen yang belum tersedia. Beri akses ke detail setiap kelas.

### FR-03 — Pemeriksaan Bentrok dan Konfirmasi Kelas

Periksa kelas kandidat terhadap isi draf. Jelaskan kelas dan rentang waktu yang beririsan sebelum penambahan dan sediakan akses kembali ke alternatif. Penambahan hanya tersedia untuk kelas yang memiliki kuota, jadwalnya diketahui, bebas bentrok, dan tidak melampaui batas simulasi.

Tampilkan nama mata kuliah dan identitas kelas sebelum pengguna mengonfirmasi tambah atau ganti. Jika kelas lain dari mata kuliah yang sama sudah dipilih, tunjukkan pilihan yang akan diganti. Jika kandidat sudah ada, berikan akses ke draf. Pembatalan mempertahankan pilihan sebelumnya.

### FR-04 — Tinjau KRS

Tampilkan daftar pilihan dan total terhadap batas demo 24 SKS. Pengguna dapat menghapus kelas, kembali ke penawaran, atau menyimpan hasil simulasi. Pengajuan draf kosong dinonaktifkan. Saat penyimpanan berlangsung, tampilkan status proses dan cegah konfirmasi ganda.

### FR-05 — Hasil Simulasi

Tampilkan daftar kelas, hari, jam, dan total SKS yang berhasil disimpan. Beri petunjuk ketika hasil belum tersedia. Pengguna dapat kembali ke penawaran untuk memulai pengisian baru. Pertahankan hasil sebelumnya hingga penyimpanan hasil baru berhasil. Saat penyimpanan gagal, tampilkan pesan, pertahankan draf, dan sediakan kesempatan mencoba lagi.

## 6. Non-Functional Requirements

| ID | Aspek | Ketentuan |
|---|---|---|
| NFR-01 | Kompatibilitas | Gunakan HTML, CSS, JavaScript, data statis, dan jalur aset relatif. Prototipe dapat dijalankan dari server statis lokal tanpa instalasi dependensi atau kunci akses. Pembukaan dari berkas lokal mengikuti dukungan peramban. |
| NFR-02 | Usability | Gunakan label tindakan berbahasa Indonesia, status tertulis, label masukan, dan fokus papan ketik yang terlihat. Tombol utama memiliki target sentuh minimal 44 × 44 piksel CSS. |
| NFR-03 | Responsive Layout | Informasi, status, dan tindakan utama dapat dijangkau pada lebar 360 px dengan zoom normal dan tanpa gulir horizontal. |
| NFR-04 | Reliability | Draf dan hasil terakhir disimpan terpisah. Pemuatan ulang memulihkan hasil tersimpan. Pembukaan tautan langsung dan navigasi kembali menampilkan layar yang sesuai atau memberi jalur pemulihan. |
| NFR-05 | Privasi | Simpan identitas kelas contoh di peramban. Prototipe tidak meminta NIM, kata sandi, atau akun mahasiswa. |

## 7. Business Rules

1. Setiap mata kuliah menyumbang paling banyak satu kelas ke draf. Saat mengganti kelas, abaikan pilihan lama mata kuliah yang sama dalam pemeriksaan bentrok dan perhitungan SKS.
2. Kelas dengan kuota nol atau waktu belum tersedia tidak dapat ditambahkan. Kuota contoh tetap sama sepanjang simulasi.
3. Bentrok hanya terjadi pada hari yang sama ketika waktu mulai setiap kelas lebih awal daripada waktu selesai kelas pasangannya. Interval irisan dimulai dari waktu mulai yang lebih akhir dan berakhir pada waktu selesai yang lebih awal. Kelas yang waktunya hanya bersentuhan dapat dipilih apabila memenuhi aturan lain.
4. Jika penambahan melampaui batas simulasi 24 SKS, tampilkan total yang diproyeksikan dan pertahankan draf.
5. Perubahan yang berhasil disimpan menghasilkan umpan balik. Pengajuan hanya selesai setelah peramban berhasil menyimpan hasil.

## 8. User Stories

| ID | User story | Kebutuhan |
|---|---|---|
| US-01 | Sebagai mahasiswa, saya ingin mencari mata kuliah dari ponsel agar dapat membuka alternatif kelas dengan mudah. | UXR-01 |
| US-02 | Sebagai mahasiswa, saya ingin membandingkan jam, kuota, dan status kelas agar dapat memilih alternatif yang sesuai. | UXR-01, UXR-02, UXR-04 |
| US-03 | Sebagai mahasiswa, saya ingin mengetahui kelas yang bentrok dan rentang waktunya agar dapat mengubah pilihan sebelum memasukkannya ke draf. | UXR-03 |
| US-04 | Sebagai mahasiswa, saya ingin memeriksa identitas kelas dan total SKS agar dapat menghindari salah pilih atau melampaui batas demo. | UXR-05, UXR-07 |
| US-05 | Sebagai mahasiswa, saya ingin mengetahui hasil penyimpanan agar dapat meninjau kembali mata kuliah yang berhasil diajukan. | UXR-06 |

## 9. Scope

### In Scope

- Penawaran mata kuliah, pilihan kelas, detail kelas, Tinjau KRS, dan hasil simulasi.
- Pencarian lokal, perbandingan kelas, validasi jadwal dan SKS, perubahan sebelum pengajuan, serta penyimpanan peramban.
- Prioritas **Must Have** Worksheet 8 mencakup UXR-01, UXR-02, UXR-03, dan UXR-05. UXR-04, UXR-06, dan UXR-07 melengkapi kebutuhan demo.

### Out of Scope

- Integrasi InfoKHS UMM, autentikasi, data kuota aktual, aturan akademik resmi, dan sinkronisasi antarperangkat.
- Matriks jadwal mingguan penuh, yang berstatus **Could Have** pada UXR-08. Prototipe menampilkan daftar hasil beserta hari dan jam.

## 10. Assumptions & Dependencies

### Assumptions

Alamat dan profil peramban yang sama digunakan saat membuka kembali hasil. Jadwal, nama dosen, kuota, dan batas 24 SKS memakai data sintetis untuk demonstrasi.

### Dependencies

Peramban mendukung JavaScript dan penyimpanan lokal. Varian PRD + Skill mengembangkan data awal untuk skenario mahasiswa semester 7.

### Katalog dan riwayat akademik simulasi

Katalog berisi 26 mata kuliah semester 1, 3, 5, dan 7. Setiap mata kuliah memiliki sembilan kelas A–I. Mahasiswa dapat menyaring penawaran berdasarkan semester, riwayat nilai, hari, atau kuota. Nilai akhir A mengunci seluruh kelas mata kuliah tersebut, termasuk pada tautan langsung. Nilai B dan C memungkinkan pengulangan selama jadwal, kuota, dan batas SKS terpenuhi. Pada tiap semester terdahulu, empat dari enam mata kuliah bernilai A.

### Contoh jadwal untuk skenario demo awal

| Kode | Mata kuliah | SKS | Kelas | Waktu (WIB) | Kuota | Dosen |
|---|---|---:|---|---|---:|---|
| UX301 | Rekayasa Interaksi | 3 | A | Senin 08.00–09.40 | 12 | Nadia Pratama |
| UX301 | Rekayasa Interaksi | 3 | B | Selasa 10.00–11.40 | 6 | Reza Mahendra |
| UX302 | Analisis Data | 3 | A | Senin 09.00–10.40 | 8 | Mira Anindya |
| UX302 | Analisis Data | 3 | B | Rabu 13.00–14.40 | 10 | Dimas Saputra |
| UX303 | Etika Profesi | 2 | A | Kamis 08.00–09.40 | 0 | Luna Ramadhani |
| UX303 | Etika Profesi | 2 | B | Waktu belum tersedia | 14 | Belum ditetapkan |
| UX304 | Desain Produk Digital | 3 | A | Senin 09.40–11.20 | 9 | Salma Wiratama |
| UX304 | Desain Produk Digital | 3 | B | Jumat 08.00–09.40 | 5 | Fajar Adinata |

## 11. Expected Deliverables

1. Prototipe interaktif dengan lima layar terhubung dan data kelas simulasi.
2. Mekanisme pemilihan kelas, pemeriksaan bentrok, validasi SKS, dan daftar hasil akhir.
3. README dengan cara menjalankan prototipe dan langkah demo.
4. Changelog yang mencatat perubahan yang telah dikerjakan.

## 12. Product Acceptance Criteria

| ID | Kebutuhan | Perilaku yang bisa didemokan |
|---|---|---|
| UXR-01 | Informasi dan tindakan terbaca di HP | Pada lebar 360 px dan zoom normal, pengguna bisa membaca kartu kelas dan memilih tanpa menggeser halaman ke samping. |
| UXR-02 | Memahami waktu | Tampilkan hari, jam mulai, dan jam selesai dalam format 24 jam WIB untuk kelas dengan waktu lengkap. |
| UXR-03 | Mengetahui bentrok | Untuk kelas yang bertumpang tindih pada hari yang sama, sebutkan kelas dalam draf dan rentang irisan sebelum aksi penambahan. Beri jalur kembali untuk memilih alternatif. Pasangan kelas yang jamnya hanya bersentuhan dapat dipilih. |
| UXR-04 | Memahami status dan kuota | Tampilkan kuota dan ketersediaan jadwal secara terpisah. Jelaskan jika dosen belum ditetapkan. Aturan simulasi memblokir penambahan kelas penuh dan kelas yang belum memiliki jadwal. |
| UXR-05 | Memastikan kelas yang akan ditambahkan | Gunakan target sentuh tombol utama minimal 44 × 44 piksel CSS. Saat pengguna akan tambah atau ganti kelas, tampilkan nama mata kuliah dan kelas untuk dikonfirmasi atau dibatalkan sebelum mengubah draf. |
| UXR-06 | Mengetahui hasil tindakan | Berikan pesan berhasil atau gagal setelah perubahan. Saat menyimpan hasil, tampilkan keadaan diproses dan cegah konfirmasi ganda. Kegagalan mempertahankan draf dan memberi kesempatan mencoba lagi. |
| UXR-07 | Memantau total SKS | Perbarui total/batas SKS setelah perubahan draf dan tampilkan di navigasi serta tinjauan. Batas demo 24 SKS memungkinkan pengujian peringatan. Pilihan yang melampaui batas tidak mengubah draf. |
| UXR-08 | Memeriksa jadwal mingguan | Berstatus Could Have di Worksheet 8. Demo ini memakai daftar hasil berisi hari dan waktu. Matriks jadwal mingguan direncanakan untuk tahap berikutnya. |

Untuk demonstrasi utama, pilih Rekayasa Interaksi A. Analisis Data A bertumpang tindih pada Senin 09.00–09.40 WIB. Gunakan Analisis Data B sebagai alternatif, lalu simpan dua pilihan dan periksa total 6 SKS. Uji Desain Produk Digital A saat hanya Rekayasa Interaksi A berada di draf untuk memeriksa batas jam 09.40 WIB. Draf 24 SKS dapat disimpan. Penambahan 3 SKS pada draf tersebut menampilkan proyeksi 27 SKS dan diblokir.

---

## Menjalankan prototipe

Buka [ruang-krs/index.html](ruang-krs/index.html) di peramban dengan JavaScript aktif. Aplikasi dapat dijalankan secara luring tanpa memasang dependensi. Pertahankan struktur folder sehingga browser dapat memuat aset dan skripnya.

`index.html` di root mengarahkan ke folder aplikasi dengan mempertahankan query dan rute hash pada tautan lama.

Jika peramban membatasi penyimpanan dari berkas lokal, jalankan perintah berikut dari folder repositori menggunakan Python.

```powershell
python -m http.server 8000
```

Buka [Ruang KRS di server lokal](http://localhost:8000/ruang-krs/). Contoh tautan langsung ke detail kelas: [Rekayasa Interaksi A](http://localhost:8000/ruang-krs/#/kelas/UX301-A). Untuk memuat kembali draf dan hasil, gunakan alamat dan profil peramban yang sama.

## Struktur aplikasi

```text
ruang-krs/
├── index.html                 Struktur halaman dan urutan pemuatan aset
├── assets/css/
│   ├── site.css               Titik masuk CSS
│   ├── base.css               Token warna, gaya dasar, dan fokus
│   ├── layout.css             Tata letak dan navigasi
│   ├── components.css         Kartu, tombol, formulir, dan status
│   ├── portal.css             Tampilan portal semester ganjil
│   └── responsive.css         Penyesuaian untuk layar sempit
└── src/
    ├── app.js                 Keadaan aplikasi dan pengendali tindakan
    ├── router.js              Pemetaan alamat ke layar
    ├── data/courses.js         Data kelas simulasi
    ├── domain/schedule.js      Aturan bentrok dan total SKS
    ├── infrastructure/
    │   └── storage.js         Penyimpanan draf dan hasil di browser
    └── ui/
        ├── shared.js          Komponen yang dipakai bersama
        ├── offerings.js       Layar penawaran dan pencarian
        ├── options.js         Layar pilihan kelas
        ├── detail.js          Layar detail dan konfirmasi kelas
        ├── review.js          Layar tinjau KRS
        ├── syllabus.js        Dialog silabus dan dosen
        └── results.js         Layar hasil simulasi
```

HTML memuat skrip lokal sesuai urutan dependensinya agar aplikasi dapat dijalankan langsung dari berkas maupun melalui server statis. Dokumen eksperimen tersedia di tingkat utama repositori.

## Skenario demonstrasi

1. Di **Penawaran**, cari `UX301` dan bandingkan kelas A–I Rekayasa Interaksi. Buka Kelas A, pilih **Tambahkan ke draf**, lalu periksa nama kelas sebelum mengonfirmasi. Total draf menjadi **3 dari 24 SKS**.
2. Buka **Analisis Data Kelas A**. Prototipe menampilkan bentrok dengan Rekayasa Interaksi Kelas A pada Senin **09.00–09.40 WIB**. Gunakan **Lihat alternatif kelas** untuk memilih Analisis Data Kelas B pada Rabu. Total draf menjadi **6 dari 24 SKS**.
3. Buka **Tinjau KRS**, periksa pilihan dan total SKS, lalu pilih **Simpan hasil simulasi**. Periksa daftar kelas pada layar **Hasil** dan muat ulang halaman untuk memastikan hasil tetap tersedia.
4. Pilih **Mulai pengisian baru** untuk membuka draf kosong. Hasil sebelumnya tetap tersedia hingga pengajuan baru berhasil disimpan.

Untuk memeriksa kondisi tambahan, buka Etika Profesi Kelas A yang penuh dan Kelas B yang belum memiliki jadwal. Desain Produk Digital Kelas A dapat ditambahkan ketika draf hanya berisi Rekayasa Interaksi Kelas A karena jadwalnya berurutan pada pukul 09.40 WIB. Untuk mencapai 24 SKS, pilih delapan mata kuliah semester 7: UX301-A, UX302-B, UX304-A, dan IF701-A hingga IF705-A. Membuka Kalkulus A sesudahnya menunjukkan proyeksi 27 SKS.

## Penyimpanan dan lingkup

Prototipe menyimpan kode kelas demo secara lokal dengan draf terpisah dari hasil terakhir. Jika penyimpanan gagal, layar menampilkan pemberitahuan dan draf tetap tersedia selama halaman terbuka. Prototipe menggunakan data simulasi tanpa integrasi ke InfoKHS UMM. Daftar hasil menampilkan hari dan jam setiap kelas. Matriks jadwal mingguan dicatat sebagai pengembangan lanjutan di PRD.
