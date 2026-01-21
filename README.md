# SIAKAD

Sistem Informasi Akademik (SIAKAD)

## Tech Stack
- Laravel 11
- PHP 8.2+
- MySQL
- Vite

## Deskripsi
Aplikasi Sistem Informasi Akademik untuk mengelola:
- Mahasiswa
- Dosen
- Mata Kuliah
- KRS & KHS
- Nilai

## Cara Menjalankan
```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
