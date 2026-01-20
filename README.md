# 🛒 TokoKeren - Laravel E-Commerce Platform

![Laravel](https://img.shields.io/badge/Laravel-10.x-red?logo=laravel)
![PHP](https://img.shields.io/badge/PHP-8.1+-purple?logo=php)
![MySQL](https://img.shields.io/badge/MySQL-8.0-blue?logo=mysql)

## 📋 Deskripsi Proyek

**TokoKeren** adalah aplikasi **toko online (e-commerce)** berbasis web yang dibangun menggunakan framework **Laravel 10**. Aplikasi ini menyediakan platform lengkap untuk penjualan produk secara online dengan fitur-fitur seperti manajemen produk, keranjang belanja, checkout, dan panel admin.

### 🎯 Tujuan & Kegunaan

Proyek ini dirancang untuk:

1. **Penjual/Toko Online**: Menjual produk secara online dengan manajemen produk yang mudah
2. **Pembeli**: Berbelanja produk dengan pengalaman pengguna yang baik
3. **Administrator**: Mengelola pengguna, produk, dan pesanan melalui panel admin

---

## 📖 Penjelasan Detail Project

### Apa itu TokoKeren?

**TokoKeren** adalah sebuah **aplikasi toko online (e-commerce) lengkap** yang dibangun menggunakan framework **Laravel 10**. Aplikasi ini merupakan platform jual-beli online yang memungkinkan penjual untuk memasarkan produk dan pembeli untuk berbelanja secara digital melalui internet.

Aplikasi ini mencakup semua fitur dasar yang diperlukan untuk menjalankan toko online, mulai dari manajemen katalog produk, sistem keranjang belanja, proses checkout, hingga panel administrasi untuk mengelola seluruh operasional toko.

### 🎯 Kegunaan Project untuk Berbagai Pengguna

#### 1. **Untuk Pemilik Toko/Penjual**
| Kegunaan | Penjelasan |
|----------|------------|
| Menjual Produk Online | Menawarkan produk tanpa perlu memiliki toko fisik |
| Manajemen Katalog | Menambah, mengedit, dan menghapus produk dengan mudah |
| Organisasi Kategori | Mengelompokkan produk berdasarkan kategori untuk memudahkan navigasi |
| Pantau Pesanan | Melihat dan memproses pesanan dari pelanggan secara real-time |
| Kontrol Stok Otomatis | Stok produk berkurang otomatis setiap kali ada pembelian |
| Produk Unggulan | Menampilkan produk terbaik di halaman utama |

#### 2. **Untuk Pembeli/Pelanggan**
| Kegunaan | Penjelasan |
|----------|------------|
| Browsing Produk | Melihat dan mencari produk yang diinginkan |
| Keranjang Belanja | Menyimpan produk sebelum melakukan pembelian |
| Checkout Mudah | Proses pemesanan yang sederhana dan cepat |
| Riwayat Pesanan | Melihat semua pesanan yang pernah dilakukan |
| Review Produk | Memberikan ulasan dan rating untuk produk yang dibeli |

#### 3. **Untuk Administrator**
| Kegunaan | Penjelasan |
|----------|------------|
| Manajemen Pengguna | Mengelola semua akun pengguna sistem |
| Kontrol Akses | Mengubah role/peran pengguna (admin, manajer, member) |
| Monitor Pesanan | Memantau semua transaksi dan pesanan |
| Kelola Produk | Full control atas semua produk di platform |

### 💡 Contoh Penggunaan di Dunia Nyata

1. **UMKM/Bisnis Kecil** 
   - Pemilik usaha kecil dapat menggunakan platform ini untuk menjual produk mereka secara online
   - Contoh: Toko pakaian, toko elektronik, toko makanan

2. **Toko Retail**
   - Toko fisik dapat memperluas jangkauan dengan memiliki presence online
   - Menjangkau pelanggan yang tidak bisa datang ke toko fisik

3. **Dropshipper**
   - Dapat digunakan sebagai platform untuk bisnis dropshipping
   - Mengelola produk dari berbagai supplier

4. **Pembelajaran & Portofolio**
   - Project ini sangat cocok untuk mempelajari konsep:
     - ✅ CRUD (Create, Read, Update, Delete)
     - ✅ Autentikasi dan otorisasi pengguna
     - ✅ Relasi database (one-to-many, many-to-many)
     - ✅ Manajemen keranjang belanja
     - ✅ Proses checkout e-commerce
     - ✅ Role-based access control

### 🔑 Ringkasan Fitur Inti

| Fitur | Penjelasan |
|-------|------------|
| **Registrasi & Login** | Pengguna dapat mendaftar dan masuk dengan email & password |
| **Katalog Produk** | Menampilkan daftar produk dengan fitur pencarian |
| **Keranjang Belanja** | Menyimpan produk yang ingin dibeli sebelum checkout |
| **Checkout** | Proses pemesanan dengan input data pengiriman lengkap |
| **Manajemen Stok** | Stok otomatis berkurang saat pembelian berhasil |
| **Panel Admin** | Dashboard khusus untuk mengelola seluruh toko |
| **Multi-Role** | Sistem peran: Admin, Manajer, Member dengan hak akses berbeda |

---

## ✨ Fitur Utama

### 👤 Modul Autentikasi
- ✅ Registrasi pengguna baru dengan validasi
- ✅ Login dengan email dan password
- ✅ Fitur "Remember Me" untuk sesi login
- ✅ Logout dengan invalidasi session
- ✅ Sistem role-based (admin, manajer, member)

### 🏠 Modul Publik
- ✅ Halaman beranda dengan produk unggulan
- ✅ Daftar produk dengan pencarian
- ✅ Kategori produk

### 🛍️ Modul Belanja
- ✅ Detail produk dengan informasi lengkap
- ✅ Keranjang belanja (Cart)
- ✅ Tambah/Update/Hapus item di keranjang
- ✅ Checkout dengan form pengiriman
- ✅ Riwayat pesanan

### 👨‍💼 Modul Admin
- ✅ Dashboard admin
- ✅ Manajemen pengguna (ubah role)
- ✅ Manajemen produk (CRUD)
- ✅ Manajemen pesanan

---

## 🏗️ Arsitektur Sistem

### Struktur Direktori Utama

```
laravel-toko-online/
├── app/
│   ├── Http/
│   │   └── Controllers/          # Controller aplikasi
│   │       ├── AuthController.php
│   │       ├── HomeController.php
│   │       ├── ProductController.php
│   │       ├── CartController.php
│   │       ├── CheckoutController.php
│   │       ├── OrderController.php
│   │       ├── DashboardController.php
│   │       ├── AdminController.php
│   │       └── AdminProductController.php
│   └── Models/                   # Model Eloquent
│       ├── User.php
│       ├── Product.php
│       ├── Category.php
│       ├── Cart.php
│       ├── Order.php
│       ├── OrderItem.php
│       ├── ProductReview.php
│       └── Wishlist.php
├── database/
│   ├── migrations/               # File migrasi database
│   └── seeders/                  # Seeder untuk data awal
├── resources/
│   └── views/                    # Template Blade
├── routes/
│   └── web.php                   # Definisi rute
└── public/                       # Asset publik
```

---

## 🔄 Alur Sistem

### 1. Alur Registrasi & Login

```mermaid
flowchart LR
    A[Pengunjung] --> B{Sudah Login?}
    B -->|Tidak| C[Halaman Login/Register]
    C --> D[Input Data]
    D --> E[Validasi]
    E -->|Valid| F[Simpan ke Database]
    F --> G[Login Otomatis]
    G --> H[Dashboard]
    B -->|Ya| H
```

### 2. Alur Belanja

```mermaid
flowchart TD
    A[Lihat Produk] --> B[Detail Produk]
    B --> C[Tambah ke Keranjang]
    C --> D[Cek Stok]
    D -->|Tersedia| E[Update Keranjang]
    D -->|Habis| F[Error: Stok Tidak Cukup]
    E --> G[Lihat Keranjang]
    G --> H[Checkout]
    H --> I[Input Data Pengiriman]
    I --> J[Proses Pesanan]
    J --> K[Kurangi Stok Produk]
    K --> L[Buat Order & Order Items]
    L --> M[Kosongkan Keranjang]
    M --> N[Halaman Sukses]
```

### 3. Alur Admin Manajemen Produk

```mermaid
flowchart TD
    A[Login Admin] --> B[Panel Admin]
    B --> C{Pilih Menu}
    C --> D[Kelola Produk]
    C --> E[Kelola Pesanan]
    C --> F[Kelola Pengguna]
    D --> G[Tambah/Edit/Hapus Produk]
    E --> H[Lihat Daftar Pesanan]
    F --> I[Ubah Role Pengguna]
```

---

## 🗄️ Struktur Database

### Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    USERS ||--o{ ORDERS : places
    USERS ||--o{ CARTS : has
    USERS ||--o{ WISHLISTS : has
    USERS ||--o{ PRODUCT_REVIEWS : writes
    
    CATEGORIES ||--o{ PRODUCTS : contains
    
    PRODUCTS ||--o{ CARTS : in
    PRODUCTS ||--o{ ORDER_ITEMS : in
    PRODUCTS ||--o{ WISHLISTS : in
    PRODUCTS ||--o{ PRODUCT_REVIEWS : has
    
    ORDERS ||--o{ ORDER_ITEMS : contains
```

### Tabel Database

#### 1. `users` - Data Pengguna

| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `id` | BIGINT | Primary Key, Auto Increment |
| `name` | VARCHAR(255) | Nama lengkap pengguna |
| `email` | VARCHAR(255) | Email (unique) |
| `phone` | VARCHAR(20) | Nomor telepon |
| `role` | ENUM | Role: `admin`, `manajer`, `member` |
| `password` | VARCHAR(255) | Password (hashed) |
| `remember_token` | VARCHAR(100) | Token untuk "Remember Me" |
| `created_at` | TIMESTAMP | Waktu dibuat |
| `updated_at` | TIMESTAMP | Waktu diupdate |

#### 2. `categories` - Kategori Produk

| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `id` | BIGINT | Primary Key |
| `name` | VARCHAR(255) | Nama kategori |
| `slug` | VARCHAR(255) | URL-friendly name (unique) |
| `description` | TEXT | Deskripsi kategori |
| `image` | VARCHAR(255) | Path gambar kategori |
| `created_at` | TIMESTAMP | Waktu dibuat |
| `updated_at` | TIMESTAMP | Waktu diupdate |

#### 3. `products` - Data Produk

| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `id` | BIGINT | Primary Key |
| `category_id` | BIGINT | Foreign Key ke categories |
| `name` | VARCHAR(255) | Nama produk |
| `slug` | VARCHAR(255) | URL-friendly name (unique) |
| `description` | TEXT | Deskripsi produk |
| `price` | DECIMAL(10,2) | Harga produk dalam Rupiah |
| `stock` | INT | Jumlah stok |
| `image` | VARCHAR(255) | Gambar utama produk |
| `images` | JSON | Array gambar tambahan |
| `is_featured` | BOOLEAN | Produk unggulan |
| `created_at` | TIMESTAMP | Waktu dibuat |
| `updated_at` | TIMESTAMP | Waktu diupdate |

#### 4. `carts` - Keranjang Belanja

| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `id` | BIGINT | Primary Key |
| `user_id` | BIGINT | Foreign Key ke users (nullable) |
| `session_id` | VARCHAR(255) | Session ID untuk guest |
| `product_id` | BIGINT | Foreign Key ke products |
| `quantity` | INT | Jumlah produk |
| `created_at` | TIMESTAMP | Waktu dibuat |
| `updated_at` | TIMESTAMP | Waktu diupdate |

#### 5. `orders` - Data Pesanan

| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `id` | BIGINT | Primary Key |
| `user_id` | BIGINT | Foreign Key ke users |
| `order_number` | VARCHAR(255) | Nomor pesanan unik (ORD-XXXXX) |
| `total_amount` | DECIMAL(10,2) | Total pembayaran |
| `status` | ENUM | Status: `pending`, `processing`, `shipped`, `completed`, `cancelled` |
| `customer_name` | VARCHAR(255) | Nama penerima |
| `customer_email` | VARCHAR(255) | Email penerima |
| `customer_phone` | VARCHAR(20) | Telepon penerima |
| `shipping_address` | TEXT | Alamat pengiriman |
| `created_at` | TIMESTAMP | Waktu dibuat |
| `updated_at` | TIMESTAMP | Waktu diupdate |

#### 6. `order_items` - Item Pesanan

| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `id` | BIGINT | Primary Key |
| `order_id` | BIGINT | Foreign Key ke orders |
| `product_id` | BIGINT | Foreign Key ke products |
| `quantity` | INT | Jumlah produk |
| `price` | DECIMAL(10,2) | Harga saat pembelian |
| `created_at` | TIMESTAMP | Waktu dibuat |
| `updated_at` | TIMESTAMP | Waktu diupdate |

#### 7. `product_reviews` - Ulasan Produk

| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `id` | BIGINT | Primary Key |
| `user_id` | BIGINT | Foreign Key ke users |
| `product_id` | BIGINT | Foreign Key ke products |
| `rating` | INT | Rating 1-5 |
| `title` | VARCHAR(255) | Judul ulasan |
| `review` | TEXT | Isi ulasan |
| `verified_purchase` | BOOLEAN | Pembelian terverifikasi |
| `helpful_count` | INT | Jumlah vote "helpful" |
| `created_at` | TIMESTAMP | Waktu dibuat |
| `updated_at` | TIMESTAMP | Waktu diupdate |

#### 8. `wishlists` - Daftar Keinginan

| Kolom | Tipe | Keterangan |
|-------|------|------------|
| `id` | BIGINT | Primary Key |
| `user_id` | BIGINT | Foreign Key ke users |
| `product_id` | BIGINT | Foreign Key ke products |
| `session_id` | VARCHAR(255) | Session ID untuk guest |
| `created_at` | TIMESTAMP | Waktu dibuat |
| `updated_at` | TIMESTAMP | Waktu diupdate |

---

## 🛣️ Daftar Routes

### Public Routes (Tanpa Login)

| Method | URL | Controller | Fungsi |
|--------|-----|------------|--------|
| GET | `/` | HomeController@index | Halaman beranda |
| GET | `/products` | ProductController@index | Daftar produk |
| GET | `/products/search` | ProductController@search | Pencarian produk |

### Authentication Routes

| Method | URL | Controller | Fungsi |
|--------|-----|------------|--------|
| GET | `/login` | AuthController@showLogin | Form login |
| POST | `/login` | AuthController@login | Proses login |
| GET | `/register` | AuthController@showRegister | Form registrasi |
| POST | `/register` | AuthController@register | Proses registrasi |
| POST | `/logout` | AuthController@logout | Logout |

### Protected Routes (Memerlukan Login)

| Method | URL | Controller | Fungsi |
|--------|-----|------------|--------|
| GET | `/dashboard` | DashboardController@index | Dashboard user |
| GET | `/orders` | OrderController@index | Riwayat pesanan |
| GET | `/products/{slug}` | ProductController@show | Detail produk |
| GET | `/cart` | CartController@index | Keranjang belanja |
| POST | `/cart/add` | CartController@add | Tambah ke keranjang |
| PUT | `/cart/{id}` | CartController@update | Update kuantitas |
| DELETE | `/cart/{id}` | CartController@remove | Hapus dari keranjang |
| POST | `/cart/clear` | CartController@clear | Kosongkan keranjang |
| GET | `/checkout` | CheckoutController@index | Halaman checkout |
| POST | `/checkout` | CheckoutController@store | Proses checkout |
| GET | `/checkout/success/{id}` | CheckoutController@success | Halaman sukses |

### Admin Routes

| Method | URL | Controller | Fungsi |
|--------|-----|------------|--------|
| GET | `/admin/users` | AdminController@users | Daftar pengguna |
| PUT | `/admin/users/{id}/role` | AdminController@updateRole | Ubah role user |
| GET | `/admin/orders` | AdminController@orders | Daftar pesanan |
| GET | `/admin/products` | AdminProductController@index | Daftar produk |
| GET | `/admin/products/create` | AdminProductController@create | Form tambah produk |
| POST | `/admin/products` | AdminProductController@store | Simpan produk baru |
| GET | `/admin/products/{id}/edit` | AdminProductController@edit | Form edit produk |
| PUT | `/admin/products/{id}` | AdminProductController@update | Update produk |
| DELETE | `/admin/products/{id}` | AdminProductController@destroy | Hapus produk |

---

## 🚀 Instalasi & Konfigurasi

### Prasyarat

- PHP >= 8.1
- Composer
- MySQL 8.0+
- Node.js & NPM

### Langkah Instalasi

```bash
# 1. Clone repository
git clone <repository-url>
cd laravel-toko-online

# 2. Install dependencies PHP
composer install

# 3. Install dependencies JavaScript
npm install

# 4. Copy file environment
cp .env.example .env

# 5. Generate application key
php artisan key:generate

# 6. Konfigurasi database di .env
# DB_DATABASE=toko_online
# DB_USERNAME=root
# DB_PASSWORD=your_password

# 7. Jalankan migrasi database
php artisan migrate

# 8. Jalankan seeder (opsional)
php artisan db:seed

# 9. Build assets
npm run build

# 10. Jalankan server
php artisan serve
```

### Akun Default

Setelah menjalankan seeder:

| Role | Email | Password |
|------|-------|----------|
| Admin | admin@tokokeren.com | admin123456 |
| Manajer | manajer@tokokeren.com | manajer123456 |

---

## 🔧 Teknologi yang Digunakan

| Teknologi | Versi | Kegunaan |
|-----------|-------|----------|
| **Laravel** | 10.x | Backend Framework |
| **PHP** | 8.1+ | Server-side Language |
| **MySQL** | 8.0 | Database |
| **Blade** | - | Template Engine |
| **Vite** | - | Build Tool |
| **Eloquent ORM** | - | Database Abstraction |

---

## 📝 Catatan Pengembangan

### Fitur Keamanan
- Password di-hash menggunakan `bcrypt`
- Validasi input pada semua form
- CSRF protection pada semua request POST
- Middleware `auth` untuk proteksi route
- Middleware `guest` untuk halaman login/register

### Format Mata Uang
- Semua harga menggunakan format Rupiah Indonesia (Rp)
- Contoh: `Rp 150.000`

### Manajemen Stok
- Stok otomatis berkurang saat checkout berhasil
- Validasi stok sebelum menambah ke keranjang

---

## 📄 Lisensi

Proyek ini dibuat untuk keperluan pembelajaran dan pengembangan.

---

## 👨‍💻 Kontributor

- **Developer**: Yuri

---

*Dokumentasi ini dibuat secara otomatis berdasarkan analisis kode sumber.*
