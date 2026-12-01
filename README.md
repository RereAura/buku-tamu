<<<<<<< HEAD
# Buku Tamu Kampus

## Identitas
Nama dan NIM: isi nama dan NIM Anda  
Tema: Buku Tamu

## Tujuan dan batas
Aplikasi menerima tiga input, yaitu nama, email, dan pesan, lalu menampilkan respons.
Aplikasi ini belum menyimpan data secara permanen dan belum mengirim email.

## Cara menjalankan
- Kebutuhan: XAMPP, Apache, PHP 8.x, dan ekstensi mbstring.
- Letakkan folder `buku-tamu` di dalam folder `htdocs`.
- Jalankan Apache melalui XAMPP.
- Buka `http://localhost/buku-tamu/index.php`.

## Berkas
- `index.php`: form input nama, email, dan pesan.
- `proses.php`: menerima data POST, memvalidasi, dan menampilkan respons.
- `style.css`: mengatur tampilan halaman.

## Aturan input
- Nama: wajib diisi, maksimal 80 karakter setelah trim.
- Email: format harus valid, maksimal 120 karakter.
- Pesan: wajib diisi, maksimal 500 karakter setelah trim.

## Hasil uji aktual
Isi tabel ini setelah menjalankan pengujian sendiri.

| ID uji | Masukan | Hasil aktual | Status |
|---|---|---|---|
| W12-01 | Rani; rani@example.com; Halo kampus | Isi setelah diuji | Belum diuji |
| W12-02 | Nama hanya spasi; data lain valid | Isi setelah diuji | Belum diuji |
| W12-03 | Email rani@; data lain valid | Isi setelah diuji | Belum diuji |
| W12-04 | Pesan kosong/spasi; data lain valid | Isi setelah diuji | Belum diuji |
| W12-08 | Pesan `<b>Halo</b>` | Isi setelah diuji | Belum diuji |
| W12-09 | Buka proses.php langsung (GET) | Isi setelah diuji | Belum diuji |

## Perbaikan
Catat gejala, penyebab, perubahan kode, dan hasil uji ulang setelah menemukan masalah.

## Luaran akhir
Tautan repository: isi tautan GitHub setelah diunggah.  
Tautan video: isi tautan video demonstrasi jika diminta.
=======
# buku-tamu
>>>>>>> cffa62b756a9e34844c000b4a7ed0b41cbd0a9a2
