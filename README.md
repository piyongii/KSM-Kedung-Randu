# Sistem Pengelolaan Barang

Aplikasi Laravel untuk mengelola jenis barang, mencatat penimbangan keluar, dan mencatat barang masuk secara opsional. Akses aplikasi dilindungi login admin dan tersedia manajemen pengguna. Cakupan yang aktif mencakup fitur pencatatan, laporan, dan pengelolaan akun.

## Kebutuhan

- XAMPP dengan PHP 8.2 atau lebih baru
- Ekstensi PHP `pdo_mysql`
- Composer
- MySQL atau MariaDB

Aktifkan ekstensi `pdo_mysql` pada `C:\xampp\php\php.ini` jika belum aktif. Setelah itu, buka terminal baru.

## Menjalankan aplikasi di XAMPP

1. Jalankan MySQL dari XAMPP.
2. Buat basis data `ksm_kedung_randu` melalui phpMyAdmin.
3. Buka PowerShell pada folder project, lalu jalankan:

   ```powershell
   composer install
   Copy-Item .env.example .env
   php artisan key:generate
   ```

4. Atur nama basis data dan akun MySQL pada berkas `.env`.
5. Siapkan tabel dan data jenis barang awal, lalu jalankan aplikasi:

   ```powershell
   php artisan migrate --seed
   php artisan serve
   ```

6. Buka `http://127.0.0.1:8000`.

Untuk memakai Apache, arahkan konfigurasi situs ke folder `public`, bukan ke akar project. Setelah menambahkan kolom atau tabel pada pembaruan berikutnya, jalankan `php artisan migrate`.

## Cakupan aktif: Sprint 01 (PBI-01–PBI-13)

- Aplikasi memerlukan login admin; akun admin dapat mengelola akun pengguna lain.
- Daftar master jenis barang menampilkan nama, harga acuan per kg, dan potongan default. Jenis baru harus memiliki nama unik; jenis dapat diubah atau diarsipkan dengan konfirmasi tanpa mengubah riwayat transaksi.
- Harga acuan dan potongan dikelola bersama jenis barang. Nilai transaksi yang sudah tersimpan tetap menjadi snapshot dan tidak berubah saat master diperbarui.
- Satu transaksi barang keluar mencatat tanggal, nama pembeli/pengepul, satu jenis barang, berat, harga satuan, potongan, dan keterangan. Berat wajib lebih dari 0 kg.
- Harga dan potongan otomatis mengikuti master data saat jenis dipilih, tetapi tetap dapat diedit pada transaksi.
- Subtotal bersih dihitung real-time di form dan dihitung ulang di server saat disimpan: `(berat × harga) - (berat × harga × potongan / 100)`.
- Riwayat barang keluar menampilkan setiap transaksi dengan kolom tanggal, pembeli, jenis barang, berat, harga satuan, potongan, total bersih, dan keterangan; urutan terbaru lebih dahulu. Transaksi dapat diedit atau dihapus setelah konfirmasi.
- Pencatatan barang masuk tersedia secara opsional. Barang keluar tetap dapat disimpan saat stok masuk 0 kg atau lebih kecil daripada berat keluar.
- Tidak ada transaksi contoh yang ditambahkan. Formulir baru dimulai dengan nilai 0.
- Pengaturan umum dan pusat bantuan tetap tersedia.

Fitur Sprint 02 (PBI-14–PBI-20), termasuk nota multi-item, dashboard rekapitulasi, laporan, dan ekspor, belum diaktifkan. Data transaksi berkelompok yang mungkin sudah tersimpan tidak dihapus; riwayat keluar ditampilkan sebagai baris transaksi individual.

## Pengujian

```powershell
php artisan test
```

Pengujian menggunakan SQLite sementara dan tidak mengubah basis data MySQL XAMPP.
