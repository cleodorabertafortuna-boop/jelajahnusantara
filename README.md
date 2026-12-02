# Jelajah Nusantara

Jelajah Nusantara adalah website katalog destinasi wisata Indonesia yang dilengkapi fitur pencarian, filter kategori, tampilan detail destinasi, dan formulir reservasi awal. Proyek ini dikembangkan menggunakan **HTML5 Semantik, CSS3, dan JavaScript murni** dengan desain responsif serta interaksi dinamis tanpa menggunakan framework berat.

## 1. Masalah yang Diselesaikan

Calon wisatawan sering kali harus membuka banyak halaman atau bagian terpisah hanya untuk melihat pilihan destinasi wisata, membaca informasi singkat, dan mengajukan permintaan reservasi awal.

Jelajah Nusantara hadir untuk menyederhanakan proses tersebut melalui satu antarmuka yang mengintegrasikan:

- Pencarian destinasi wisata berdasarkan kata kunci.
- Filter destinasi berdasarkan kategori.
- Informasi dan detail destinasi wisata.
- Formulir reservasi awal.
- Tampilan responsif untuk berbagai ukuran perangkat.

Dengan demikian, pengguna dapat menjelajahi berbagai pilihan destinasi dan mengajukan reservasi awal melalui satu website yang ringan dan mudah digunakan.

## 2. Tech Stack

Teknologi yang digunakan dalam pengembangan proyek:

- **HTML5:** Membangun struktur halaman menggunakan elemen HTML semantik.
- **CSS3:** Mengatur desain antarmuka, tata letak responsif, transisi, dan animasi.
- **JavaScript:** Mengelola interaksi pengguna, pencarian, filter kategori, modal detail, dan formulir reservasi.
- **Git & GitHub:** Mengelola versi kode dan dokumentasi proyek.

## 3. Struktur Proyek

```text
jelajahnusantara/
├── index.html
├── style.css
├── script.js
└── README.md
```

**Keterangan:**
- `index.html` — Struktur halaman menggunakan HTML5 semantik, daftar destinasi, modal detail, dan formulir reservasi.
- `style.css` — Mengatur variabel tema, tata letak Grid/Flexbox, animasi, dan tampilan responsif.
- `script.js` — Mengelola navigasi mobile, filter kategori, pencarian, modal detail, dan pengiriman formulir.
- `README.md` — Dokumentasi dan panduan penggunaan proyek.

## 4. Cara Menjalankan

Website Jelajah Nusantara dapat dijalankan secara lokal tanpa memerlukan instalasi framework atau database.

### Persyaratan

- Web browser seperti Google Chrome, Mozilla Firefox, atau Microsoft Edge.
- Code editor seperti Visual Studio Code.
- Git (opsional).

### Langkah Menjalankan

1. Clone repository GitHub:

   ```bash
   git clone https://github.com/cleodorabertafortuna-boop/jelajahnusantara.git
   ```

2. Masuk ke direktori proyek:

   ```bash
   cd jelajahnusantara
   ```

3. Buka folder proyek menggunakan Visual Studio Code atau code editor lainnya.

4. Jalankan file `index.html` menggunakan browser.

5. Alternatifnya, gunakan ekstensi Live Server pada Visual Studio Code untuk menjalankan website melalui server lokal.

Website Jelajah Nusantara siap digunakan.

## 5. Arsitektur dan Keputusan Desain

### Struktur dan Tanggung Jawab File

- **index.html:** Menggunakan elemen HTML5 semantik seperti `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, dan `<footer>` untuk membangun struktur halaman.
- **style.css:** Mengelola variabel warna, tata letak Grid dan Flexbox, animasi keyframe, serta media queries untuk mendukung tampilan responsif.
- **script.js:** Menangani interaksi sisi klien, termasuk navigasi mobile, filter kategori, pencarian kata kunci, modal detail, dan pengiriman formulir reservasi.

### Keputusan Desain: Validasi dan Konfirmasi Reservasi di Sisi Klien

Pada tahap pengembangan antarmuka, formulir reservasi menggunakan validasi bawaan HTML melalui atribut `required` dan fungsi `handleFormSubmit()` pada JavaScript.

Fungsi `event.preventDefault()` digunakan untuk mencegah halaman dimuat ulang ketika formulir dikirim. Setelah validasi berhasil, sistem menampilkan pesan konfirmasi kepada pengguna dan mengatur ulang formulir.

Pendekatan ini dipilih agar pengguna memperoleh umpan balik secara langsung tanpa kehilangan posisi halaman.

**Catatan:** Pada versi ini, formulir hanya menampilkan konfirmasi di sisi klien dan belum menyimpan atau mengirim data reservasi ke server.

## 6. Alur Data Antarmuka dan Reservasi

```text
Pengunjung membuka index.html
          |
          v
Memuat style.css dan script.js
          |
          v
Pengunjung berinteraksi dengan website
          |
          +---------------------------+
          |                           |
          v                           v
   Pencarian / Filter             Klik Detail
          |                           |
          v                           v
 Mencocokkan kata kunci       Mengisi informasi
 dan kategori destinasi      ke dalam modal
          |                           |
          v                           v
 Menampilkan atau            Menampilkan modal
 menyembunyikan kartu         detail destinasi
          |
          v
   Form Reservasi
          |
          v
   Validasi Input
          |
          v
   Mencegah Reload
          |
          v
   Menampilkan Pesan
       Konfirmasi
          |
          v
      Reset Form
```

## 7. Penggunaan AI

Dalam proses pengembangan Jelajah Nusantara, AI digunakan sebagai alat bantu untuk mendukung proses pembelajaran dan pengembangan proyek.

**Bantuan AI:**
- Memberikan referensi struktur markup HTML.
- Memberikan alternatif gaya CSS dan animasi.
- Membantu menyusun kerangka fungsi JavaScript.
- Membantu merapikan dokumentasi proyek.

**Pengerjaan dan Penyesuaian:**

Saya melakukan penyusunan dan penyesuaian struktur halaman `index.html`, memisahkan kode ke dalam file `style.css` dan `script.js`, mengatur tata letak responsif, menyesuaikan formulir reservasi, serta melakukan pengujian tampilan dan interaksi melalui browser.

Saya juga memeriksa kembali alur penggunaan fitur agar dapat memahami dan menjelaskan implementasi proyek secara mandiri.

## 8. Demo Live

Website Jelajah Nusantara dapat diakses melalui tautan berikut:

**[Coba Jelajah Nusantara](GANTI_DENGAN_URL_DEMO_JIKA_SUDAH_DEPLOY)**

## 9. Portofolio Lengkap

Dokumentasi dan informasi lebih lanjut mengenai proyek dapat dilihat melalui halaman portofolio berikut:

**[Lihat Selengkapnya – Bukti Karya](https://buktikarya.id/contributors/cleodora-berta-fortuna)**

---

**Nama Proyek:** Jelajah Nusantara

**Kategori:** Website Katalog Destinasi Wisata

**Teknologi:** HTML5, CSS3, JavaScript

**Repository GitHub:** https://github.com/cleodorabertafortuna-boop/jelajahnusantara

**Developer:** Cleodora Berta Fortuna
