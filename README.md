<<<<<<< HEAD
# Buku Tamu Kampus

## Identitas
Nama dan NIM: Aura Mariyana Inayah Putri H - A12.2025.07384  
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
- `README.md`: dokumentasi proyek dan panduan penggunaan aplikasi.

## Aturan input
- Nama: wajib diisi, maksimal 80 karakter setelah trim.
- Email: format harus valid, maksimal 120 karakter.
- Pesan: wajib diisi, maksimal 500 karakter setelah trim.

## Hasil uji aktual

Pengujian dilakukan untuk memastikan aplikasi dapat menerima input yang benar dan menolak input yang tidak sesuai dengan aturan validasi.

| ID uji | Masukan | Hasil aktual | Status |
|---|---|---|---|
| W12-01 | Rani; rani@example.com; Halo kampus | Data berhasil diterima dan ditampilkan dengan benar | Berhasil |
| W12-02 | Nama hanya spasi; data lain valid | Sistem menampilkan pesan kesalahan bahwa nama wajib diisi | Berhasil |
| W12-03 | Email rani@; data lain valid | Sistem menampilkan pesan "Email belum valid atau terlalu panjang." | Berhasil |
| W12-04 | Pesan kosong atau hanya spasi; data lain valid | Sistem menampilkan pesan kesalahan bahwa pesan wajib diisi | Berhasil |
| W12-05 | Nama 80 dan 81 karakter | Nama 80 karakter berhasil diterima, sedangkan 81 karakter ditolak | Berhasil |
| W12-06 | Pesan 500 dan 501 karakter | Pesan 500 karakter berhasil diterima, sedangkan 501 karakter ditolak | Berhasil |
| W12-07 | Email valid 120 dan 121 karakter | Email 120 karakter berhasil diterima, sedangkan 121 karakter ditolak | Berhasil |
| W12-08 | Pesan `<b>Halo</b>` | Input HTML ditampilkan sebagai teks biasa dan tidak dijalankan oleh browser | Berhasil |
| W12-09 | Membuka `proses.php` secara langsung menggunakan GET | Sistem menampilkan pesan "Gunakan form untuk mengirim data." dengan status HTTP 405 | Berhasil |

## Perbaikan

1. **Kendala validasi email:** Saat melakukan pengujian email tidak valid (rani@), browser awalnya menampilkan pesan bawaan "Please fill out this field" sehingga validasi dari PHP belum dapat terlihat.

   **Solusi:** Menambahkan atribut `novalidate` sementara pada tag form agar pengujian dapat diteruskan ke `proses.php`. Setelah itu, sistem berhasil menampilkan pesan "Email belum valid atau terlalu panjang." Setelah pengujian selesai, atribut `novalidate` dihapus kembali.

2. **Pengujian akses langsung `proses.php`:** Dilakukan pemeriksaan menggunakan metode GET untuk memastikan halaman tidak dapat diakses langsung tanpa mengirim form.

   **Hasil:** Sistem berhasil menampilkan pesan "Gunakan form untuk mengirim data." dengan status HTTP 405.

## Luaran akhir
Tautan repository: https://github.com/RereAura/buku-tamu  
Tautan video: Belum tersedia.