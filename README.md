# Absensi Online Pake QR Code

Ini adalah aplikasi untuk mencatat kehadiran (absensi) secara online menggunakan QR code. Aplikasi ini dibuat dengan [Codeigniter 4](https://codeigniter.com/).

## Apa Saja yang Bisa Dilakukan Aplikasi Ini?

*   Absen dengan memindai (scan) QR Code.
*   Mencatat absensi untuk Guru dan Siswa.
*   Melihat laporan absensi.
*   Mengirim notifikasi ke WhatsApp.
*   Bisa digunakan oleh Admin, Petugas, Guru, dan Siswa.

## Tampilan Aplikasi

| Tampilan Awal | Halaman Login |
| --- | --- |
| <img src="screenshots/hero.png" alt="hero" style="zoom:67%;" /> | <img src="screenshots/login.jpeg" alt="login" style="zoom:50%;" /> |
| **Dashboard** | **Pemindai QR** |
| <img src="screenshots/dashboard.png" alt="dashboard" style="zoom:67%;" /> | <img src="screenshots/qr-scanner.jpeg" alt="qr-scanner" style="zoom:50%;" /> |
| **Halaman Absen** | **Absen Guru** |
| <img src="screenshots/absen.jpg" alt="absen" style="zoom:50%;" /> | <img src="screenshots/absen-guru.png" alt="absen-guru" style="zoom:67%;" /> |
| **Absen Siswa** | **Ubah Kehadiran** |
| <img src="screenshots/absen-siswa.png" alt="absen-siswa" style="zoom:67%;" /> | <img src="screenshots/ubah-kehadiran.jpeg" alt="ubah-kehadiran" style="zoom:50%;" /> |
| **Data Guru** | **Data Siswa** |
| <img src="screenshots/data-guru.png" alt="data-guru" style="zoom:67%;" /> | <img src="screenshots/data-siswa.png" alt="data-siswa" style="zoom:67%;" /> |
| **Kelas dan Jurusan** | **Laporan** |
| <img src="screenshots/kelas-jurusan.png" alt="kelas-jurusan" style="zoom:67%;" /> | <img src="screenshots/laporan.png" alt="laporan" style="zoom:67%;" /> |
| **Buat QR Code** | **Notifikasi WhatsApp** |
| <img src="screenshots/generate-qr.png" alt="generate-qr" style="zoom:67%;" /> | <img src="screenshots/notif-wa.png" alt="notif-wa" style="zoom:67%;" /> |

## Cara Menjalankan Aplikasi Ini di Komputermu

Ikuti langkah-langkah ini agar aplikasi bisa berjalan di komputermu.

### 1. Download Kode Programnya

Pertama, kamu harus punya kode program aplikasi ini di komputermu.

```bash
git clone https://github.com/your-username/your-repository.git
cd your-repository
```

### 2. Install Bahan-Bahan yang Diperlukan

Aplikasi ini butuh beberapa "bahan" tambahan agar bisa berjalan. Kita akan menginstalnya menggunakan [Composer](https://getcomposer.org/).

Pastikan kamu sudah punya Composer di komputermu ya. Kalau sudah, jalankan perintah ini:

```bash
composer install
```

### 3. Atur Pengaturan Aplikasi

Selanjutnya, kita perlu mengatur beberapa hal, terutama untuk menyambungkan aplikasi dengan database.

*   Salin file `.env.example` dan beri nama `.env`.

    ```bash
    copy .env.example .env
    ```

*   Buka file `.env` yang baru saja kamu buat. Cari bagian ini dan isilah sesuai dengan pengaturan database di komputermu.

    ```
    database.default.hostname = localhost
    database.default.database = nama_database_kamu
    database.default.username = nama_pengguna_database_kamu
    database.default.password = kata_sandi_database_kamu
    database.default.DBDriver = MySQLi
    ```

### 4. Siapkan Database

Sekarang, kita akan membuat tabel-tabel yang dibutuhkan oleh aplikasi di dalam database. Jalankan perintah ini:

```bash
php spark migrate
```

### 5. Jalankan Aplikasinya!

Hore! Semuanya sudah siap. Sekarang, jalankan perintah ini untuk menyalakan aplikasi:

```bash
php spark serve
```

Setelah itu, buka browser (seperti Chrome atau Firefox) dan pergi ke alamat `http://localhost:8080`. Kamu akan melihat aplikasinya berjalan!

## Kalau Mau Ikut Membantu

Kalau kamu mau ikut mengembangkan aplikasi ini, coba lihat file [CONTRIBUTING.md](CONTRIBUTING.md) ya.

## Lisensi

Aplikasi ini menggunakan lisensi [MIT License](LICENSE).
