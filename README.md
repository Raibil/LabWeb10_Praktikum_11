# Lab10Web - Praktikum 11: Autentikasi dan Manajemen Sesi PHP

Praktikum 11 melanjutkan base project Praktikum 10 (PHP OOP dan Framework Modular).
Fitur registrasi, login, logout, session, dan hak akses (role) ditambahkan ke
kerangka aplikasi yang sudah memiliki class library, front controller, routing
whitelist, module, dan template.

## Deskripsi Project

Aplikasi PHP berbasis OOP dengan struktur modular. Fitur Praktikum 10 (CRUD artikel,
class `Form`, class `Database`, template, dan routing) tetap dipertahankan. Fitur baru
pada Praktikum 11:

- **Registrasi** pengguna dengan validasi server-side dan password di-hash (`password_hash()`).
- **Login** dengan `password_verify()` dan `session_regenerate_id(true)`.
- **Logout** yang menghapus data session dan cookie session.
- **Dashboard** dan **Profil** yang hanya dapat dibuka setelah login.
- **Pembatasan akses route** lewat class `Auth` dan daftar `protectedRoutes` di `index.php`.
- **Hak akses role**: route `admin/kelola` hanya untuk role `admin` (selain itu mendapat 403).
- Role pada registrasi publik selalu `user`; role `admin` hanya diatur melalui phpMyAdmin.

## Kebutuhan Perangkat

- PHP 8.x
- Apache dengan `mod_rewrite` aktif dan `AllowOverride All` (XAMPP/Laragon)
- MySQL / MariaDB
- Browser dan Visual Studio Code
- Git

## Instalasi dan Langkah Menjalankan

1. Clone repository ke folder `htdocs` (XAMPP):

   ```bash
   git clone <url-repository> lab10_php_oop_11
   ```

   Hasil akhir: `htdocs/lab10_php_oop_11/aplikasi_modular/...`

2. Jalankan **Apache** dan **MySQL** dari XAMPP Control Panel.
3. Pastikan `mod_rewrite` aktif di `httpd.conf` (hapus `#` pada
   `LoadModule rewrite_module modules/mod_rewrite.so`) dan `AllowOverride All`
   pada `<Directory "C:/xampp/htdocs">`, lalu restart Apache.
4. Siapkan database sesuai bagian **Konfigurasi Database** di bawah.
5. Sesuaikan `RewriteBase` pada `aplikasi_modular/.htaccess`:

   ```apache
   RewriteBase /lab10_php_oop_11/aplikasi_modular/
   ```

6. Buka aplikasi di browser:

   ```
   http://localhost/lab10_php_oop_11/aplikasi_modular/
   ```

Jika folder project memiliki nama lain, sesuaikan `RewriteBase` dan semua URL
redirect/link (`/lab10_php_oop_11/aplikasi_modular/...`) pada `class/Auth.php`,
`module/auth/`, `module/dashboard/`, dan `template/sidebar.php`.

## Konfigurasi Database

Edit `aplikasi_modular/config.php` sesuai database lokal:

```php
<?php
$config = [
    "host"     => "localhost",
    "username" => "root",
    "password" => "",
    "db_name"  => "latihan_oop"
];
```

Jangan mengunggah kredensial database produksi ke repository publik.

### Perubahan Skema Tabel `users`

Tabel `users` dari Praktikum 10 (`id`, `nama`, `email`) ditambah kolom `password_hash`
dan `role`:

```sql
ALTER TABLE users
    ADD COLUMN password_hash VARCHAR(255) NOT NULL,
    ADD COLUMN role VARCHAR(20) NOT NULL DEFAULT 'user';
```

SQL di atas sesuai untuk tabel yang belum berisi data. Jika tabel sudah berisi data,
tambahkan `password_hash` sebagai nullable terlebih dahulu, isi hash untuk akun lama
(jangan password teks biasa), lalu ubah menjadi `NOT NULL`.

Struktur akhir minimum:

| Kolom           | Tipe         | Keterangan                          |
|-----------------|--------------|-------------------------------------|
| `id`            | INT, AI, PK  | Primary key                         |
| `nama`          | VARCHAR(100) | Nama pengguna                       |
| `email`         | VARCHAR(120) | Unik (UNIQUE)                       |
| `password_hash` | VARCHAR(255) | Hasil `password_hash()`             |
| `role`          | VARCHAR(20)  | `user` (default) atau `admin`       |

### Akun Uji

Password tidak dicantumkan di repository. Buat akun melalui halaman registrasi, lalu
untuk akun admin jalankan di phpMyAdmin (tab SQL):

```sql
UPDATE users SET role = 'admin' WHERE email = 'admin@example.com';
```

| Email               | Role   | Cara membuat                                 |
|---------------------|--------|----------------------------------------------|
| `admin@example.com` | admin  | Registrasi, lalu ubah role lewat SQL di atas |
| `user@example.com`  | user   | Registrasi biasa                             |

Setelah role diubah, logout lalu login kembali agar role pada session diperbarui.

## Struktur Folder

```
lab10_php_oop_11/
└── aplikasi_modular/
    ├── .htaccess             # URL rewrite Apache
    ├── config.php            # Konfigurasi database
    ├── index.php             # Front controller, routing whitelist, protectedRoutes
    ├── class/
    │   ├── Database.php      # Koneksi dan operasi database (+ findUserByEmail, registerUser)
    │   ├── Form.php          # Pembuat form dinamis
    │   └── Auth.php          # [BARU] check, user, requireLogin, requireRole
    ├── module/
    │   ├── artikel/          # CRUD artikel (Praktikum 10)
    │   │   ├── index.php
    │   │   ├── tambah.php
    │   │   └── ubah.php
    │   ├── auth/             # [BARU]
    │   │   ├── register.php
    │   │   ├── login.php
    │   │   └── logout.php
    │   ├── dashboard/        # [BARU]
    │   │   ├── index.php
    │   │   └── profil.php
    │   └── admin/            # [BARU]
    │       └── kelola.php
    └── template/
        ├── header.php
        ├── sidebar.php       # Menu menyesuaikan status login
        └── footer.php
```

## Daftar Route

Base URL: `http://localhost/lab10_php_oop_11/aplikasi_modular`

| Route              | File                          | Akses                         |
|--------------------|-------------------------------|-------------------------------|
| `/artikel/index`   | `module/artikel/index.php`    | Publik                        |
| `/artikel/tambah`  | `module/artikel/tambah.php`   | **Login**                     |
| `/artikel/ubah`    | `module/artikel/ubah.php`     | **Login**                     |
| `/auth/register`   | `module/auth/register.php`    | Publik                        |
| `/auth/login`      | `module/auth/login.php`       | Publik                        |
| `/auth/logout`     | `module/auth/logout.php`      | Publik (menghapus session)    |
| `/dashboard/index` | `module/dashboard/index.php`  | **Login**                     |
| `/dashboard/profil`| `module/dashboard/profil.php` | **Login**                     |
| `/admin/kelola`    | `module/admin/kelola.php`     | **Login + role admin** (403 jika bukan admin) |
| Route lain         | -                             | Halaman 404                   |

Route yang belum login diarahkan ke `/auth/login`. Proses hapus artikel pada daftar
artikel juga memeriksa login (`Auth::requireLogin()`) sebelum data dihapus.

## Langkah Pengujian

| No | Skenario                                  | Hasil yang diharapkan                          |
|----|-------------------------------------------|------------------------------------------------|
| 1  | Akses `/auth/register`                    | Form registrasi tampil                         |
| 2  | Registrasi data kosong/email tidak valid  | Validasi server menolak data                   |
| 3  | Password kurang dari 8 karakter           | Registrasi ditolak                             |
| 4  | Email sudah digunakan                     | Pesan "Email sudah terdaftar."                 |
| 5  | Registrasi valid                          | Data tersimpan; `password_hash` berisi hash    |
| 6  | Login dengan password salah               | Ditolak dengan pesan umum                      |
| 7  | Login benar                               | Session dibuat dan dashboard terbuka           |
| 8  | Akses dashboard tanpa login               | Dialihkan ke halaman login                     |
| 9  | Refresh dashboard                         | Status login tetap aktif                       |
| 10 | Logout lalu akses dashboard               | Session berakhir; akses ditolak                |
| 11 | Akses route tak terdaftar                 | Halaman 404                                    |
| 12 | Role `user` membuka `/admin/kelola`       | Ditolak dengan 403                             |

Cek hash password: buka tabel `users` di phpMyAdmin; kolom `password_hash` harus berisi
hash (umumnya diawali `$2y$`), bukan password asli.

### Screenshot Hasil Pengujian

![Struktur direktori](screenshots/struktur-folder.png)

> **[HASIL SCREENSHOT]** Struktur direktori - `screenshots/struktur-folder.png`

![Registrasi](screenshots/registrasi.png)

> **[HASIL SCREENSHOT]** Registrasi berhasil - `screenshots/registrasi.png`

![Hash password](screenshots/hash-password.png)

> **[HASIL SCREENSHOT]** Kolom password_hash di database - `screenshots/hash-password.png`

![Login](screenshots/login.png)

> **[HASIL SCREENSHOT]** Login - `screenshots/login.png`

![Dashboard](screenshots/dashboard.png)

> **[HASIL SCREENSHOT]** Dashboard setelah login - `screenshots/dashboard.png`

![Logout](screenshots/logout.png)

> **[HASIL SCREENSHOT]** Logout - `screenshots/logout.png`

![Akses tanpa login](screenshots/tanpa-login.png)

> **[HASIL SCREENSHOT]** Akses dashboard tanpa login dialihkan ke login - `screenshots/tanpa-login.png`

![Role user 403](screenshots/role-403.png)

> **[HASIL SCREENSHOT]** Role user mengakses admin/kelola (403) - `screenshots/role-403.png`

![Role admin](screenshots/role-admin.png)

> **[HASIL SCREENSHOT]** Role admin mengakses admin/kelola - `screenshots/role-admin.png`

## Troubleshooting Singkat

| Gejala                          | Pemeriksaan                                                         |
|---------------------------------|---------------------------------------------------------------------|
| `Class "Database" not found`    | Periksa `require_once` di `index.php` dan isi `class/Database.php`  |
| `Headers already sent`          | `session_start()` harus paling awal di `index.php`; cek spasi/BOM   |
| Login selalu gagal              | Periksa kolom `password_hash` dan penggunaan `password_verify()`    |
| 404 / Not Found dari Apache     | Periksa `mod_rewrite`, `AllowOverride All`, dan `RewriteBase`       |
| 404 pada route baru             | Pastikan route terdaftar di `$routes` dan nama file benar           |
| 403 untuk semua akun            | Periksa nilai `role` pada tabel `users`; login ulang setelah diubah |