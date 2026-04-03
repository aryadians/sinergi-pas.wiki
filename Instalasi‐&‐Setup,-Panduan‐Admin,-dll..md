# 📂 Arsitektur & Database

Halaman ini ditujukan untuk pengembang yang ingin memodifikasi atau memperluas fitur Sinergi PAS.

## Skema Database Utama
- **`users`**: Tabel autentikasi utama (role: `superadmin`, `pegawai`).
- **`employees`**: Berisi detail profil (NIP, Pangkat, Unit Kerja). Terhubung 1:1 dengan `users`.
- **`documents`**: Menyimpan path file, status verifikasi (`pending`, `verified`, `rejected`), dan metadata tahun/bulan.
- **`document_categories`**: Master kategori (Slip Gaji, SKP, Ijazah). Memiliki flag `is_mandatory`.
- **`audit_logs`**: Log aktivitas sistem menggunakan event listener Laravel.

## Alur Bisnis (Logic Flow)
### Alur Verifikasi Dokumen
1. Pegawai mengunggah file (disimpan di `storage/app/private`).
2. Event `DocumentUploaded` dipicu -> Kirim notifikasi ke Admin.
3. Admin melakukan review.
4. Jika `Verify` -> Status berubah, dokumen dikunci (opsional).
5. Jika `Reject` -> Status berubah, alasan penolakan disimpan, notifikasi dikirim ke Pegawai.

## Teknologi Utama
- **Laravel 12 (Service Layer)**: Digunakan untuk validasi ketat dan manajemen file private.
- **Tailwind CSS 4 (UI)**: Styling modern dengan performa tinggi.
- **Vite 7 (Bundler)**: Asset bundling yang sangat cepat.
- **DomPDF**: Untuk pembuatan laporan dinamis.
- **Intervention Image**: Untuk kompresi foto profil agar hemat storage.

## Keamanan File
Semua dokumen disimpan di disk `private` yang tidak dapat diakses langsung melalui URL publik. Akses ke file dilindungi oleh middleware `auth` dan controller khusus yang memeriksa hak kepemilikan file.

# ⚙️ Panduan Instalasi & Setup

Halaman ini menjelaskan cara menyiapkan lingkungan pengembangan dan menjalankan aplikasi Sinergi PAS.

## Persyaratan Sistem
- **PHP**: 8.2 atau lebih tinggi
- **Composer**: v2.x
- **Node.js & NPM**: Versi terbaru (rekomendasi v20+)
- **Database**: MySQL 8.0 atau MariaDB 10.4+
- **Web Server**: Apache / Nginx (atau `php artisan serve` untuk dev)

## Langkah Instalasi

### 1. Persiapan Repositori
Clone project dan masuk ke direktori utama:
```bash
git clone https://github.com/Arya-Dian/sinergi-pas.git
cd sinergi-pas
```

### 2. Instalasi Otomatis (Recommended)
Kami telah menyediakan script untuk mempercepat proses setup:
```bash
composer setup
```

### 3. Konfigurasi Manual (Jika Diperlukan)
Jika script otomatis gagal, jalankan perintah berikut secara berurutan:
```bash
composer install
cp .env.example .env
php artisan key:generate
npm install
npm run build
```

### 4. Konfigurasi Database
Buka file `.env` dan sesuaikan pengaturan database:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=sinergi_pas
DB_USERNAME=root
DB_PASSWORD=your_password
```

### 5. Migrasi & Seeding
Isi database dengan struktur tabel dan data awal:
```bash
php artisan migrate --seed
```

### 6. Menjalankan Server
Gunakan perintah pintas untuk menjalankan backend, frontend, dan queue secara bersamaan:
```bash
composer dev
```
Aplikasi akan tersedia di `http://localhost:8000`.


# 🛠️ Panduan Administrator

Sebagai Superadmin, Anda memiliki kontrol penuh atas integritas data sistem.

## Manajemen Pegawai
1.  **Tambah Pegawai**: Masuk ke menu **Pegawai > Tambah**. Isi NIP, Nama, Jabatan, dan Unit Kerja.
2.  **Bulk Import**: Gunakan fitur **Impor Excel** untuk memasukkan ratusan data pegawai sekaligus menggunakan template yang disediakan.
3.  **Ekspor Data**: Anda bisa mengunduh rekap data pegawai dalam format **PDF** atau **Excel** untuk pelaporan fisik.

## Verifikasi Dokumen
Ini adalah inti dari kontrol kualitas data:
1.  **Antrian Verifikasi**: Cek widget **Antrian Verifikasi** di Dashboard.
2.  **Review Dokumen**: Buka dokumen, periksa keaslian file.
3.  **Tindakan**:
    - **Verify**: Tandai dokumen sebagai valid.
    - **Reject**: Tolak dokumen dengan memberikan alasan yang jelas (misal: "File buram" atau "Tanda tangan salah").
    - **Lock**: Gunakan fitur **Kunci Dokumen** untuk mencegah pegawai mengubah file yang sudah diverifikasi secara permanen.

## Keamanan & Audit
- **Audit Logs**: Pantau siapa melakukan apa di sistem melalui menu **Audit Trail**. Setiap aktivitas (Login, Hapus Data, Ganti Foto) terekam secara permanen.
- **Pengaturan Sistem**: Kelola daftar **Unit Kerja** dan **Jabatan** agar tetap relevan dengan struktur organisasi terbaru.