# Struktur Project

## Download
- `ukk-paket4-perpustakaan-localhost-ready.zip` - source siap jalan (tanpa vendor/node_modules)

## SQL / Database
Pakai **satu ini saja**:
- `database/INSTALL_LENGKAP.sql` - schema + data awal (kategori, buku, pengaturan). **Import ini dulu.**

File SQL lain di `database/` = patch/migrasi lama/opsional, bukan untuk install fresh:
- `DB_LENGKAP_DENGAN_ADMIN.sql`, `perpustakaan_digital.sql` - dump alternatif lama
- `ADD_FOTO_PROFIL.sql`, `FIX_VAPID.sql`, `MIGRATE_KE_BAHASA_INDONESIA.sql`, `OPTIMASI_INDEX.sql`, `migrate_*.sql` - patch/update
- `HAPUS_AKUN_DEMO.sql` - util
- `ukk_sql_objects.sql` - opsional (SP/trigger UKK)

## Kode (Laravel)
- `routes/web.php` - semua route/URL
- `app/Http/Controllers/` - logic per fitur
- `app/Models/` - model/tabel (User->pengguna, Book->buku, Borrowing->transaksi, dll)
- `resources/views/` - tampilan blade (page)
- `database/migrations/` - definisi tabel versi migration
- `.env` - config app/DB

## Peta Halaman -> File
| Halaman/URL | Controller | View |
|---|---|---|
| `/`, `/katalog` | `BookController@index` | `resources/views/books/index.blade.php` |
| `/katalog/{book}` | `BookController@show` | `resources/views/books/show.blade.php` |
| `/katalog/{book}/edit`, `/books-create` | `BookController` | `resources/views/books/create.blade.php`, `edit.blade.php` |
| `/baca/{book}` | `BacaController@show` | `resources/views/books/baca.blade.php` |
| `/login`, `/login/admin|petugas|anggota` | `AuthController` | `resources/views/auth/login*.blade.php` |
| `/register` | `AuthController` | `resources/views/auth/register.blade.php` |
| `/dashboard` | `DashboardController@index` | `resources/views/dashboard/admin|petugas|anggota.blade.php` |
| `/borrowings*` | `BorrowingController` | `resources/views/borrowings/*.blade.php` |
| `/categories*` | `CategoryController` | `resources/views/categories/*.blade.php` |
| `/users*` | `UserController` | `resources/views/users/*.blade.php` |
| `/laporan*` | `ReportController` | `resources/views/reports/*.blade.php` |
| `/pengaturan` | `SettingController` | `resources/views/settings/index.blade.php` |
| `/pesan-kontak`, `/kontak` | `ContactController` | `resources/views/contacts/*.blade.php` |
| `/favorit` | `FavoriteController` | `resources/views/favorites/index.blade.php` |
| `/notifikasi` | `NotificationController` | `resources/views/notifications/index.blade.php` |
| `/notifikasi-staf` | `StaffNotificationController` | `resources/views/staff_notifications/index.blade.php` |
| `/profil` | `ProfileController` | `resources/views/profile/edit.blade.php` |
| `/kartu-saya`, `/anggota-kartu*` | `MemberController` | `resources/views/members/*.blade.php` |
| `/pembersihan` | `CleanupController` | `resources/views/admin/cleanup.blade.php` |
| `/bantuan` | closure | `resources/views/help.blade.php` |
| Layout/global | - | `resources/views/layouts/app.blade.php` |

## Jalankan Lokal (Docker, paling cepat)
```bash
unzip ukk-paket4-perpustakaan-localhost-ready.zip
cd ukk-paket4-perpustakaan
docker network create perpus-net
docker run -d --name perpus-db --network perpus-net -e MARIADB_ROOT_PASSWORD=root -e MARIADB_DATABASE=ukk_paket_4_perpus mariadb:10.11
# tunggu DB ready, lalu import:
docker exec -i perpus-db mariadb -uroot -proot ukk_paket_4_perpus < database/INSTALL_LENGKAP.sql
# set .env: DB_HOST=perpus-db DB_DATABASE=ukk_paket_4_perpus DB_USERNAME=root DB_PASSWORD=root
docker run -d --name perpus-app --network perpus-net -p 8000:8000 -v "$PWD":/app -w /app php:8.3-cli sh -lc "docker-php-ext-install pdo_mysql >/dev/null && php artisan serve --host=0.0.0.0 --port=8000"
```
Buka `http://localhost:8000`. Akun admin: `admin@perpus.test` / `password`.
