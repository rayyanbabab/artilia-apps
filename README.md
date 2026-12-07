# 🏭 Artilia Apps — Sistem Manajemen Inventori, Peminjaman & Workshop Digital Twin

**Artilia Apps** adalah platform manajemen inventori, peminjaman peralatan, pemeliharaan aset, dan operasional bengkel/laboratorium terpadu berbasis **Laravel**, **Livewire**, dan **Inertia.js (Vue 3)**. Dirancang dengan pemisahan peran **Admin**, **Operator (Staff)**, dan **User**.

---

## 🚀 Fitur Utama

- **Manajemen Inventori & Aset**: Pengelolaan barang (*consumable* & *borrowable*), kategori, pemasok (*supplier*), lokasi penyimpanan, cetak label barcode/QR, dan impor/ekspor Excel.
- **Barang Masuk, Keluar & Peminjaman**: Alur pencatatan barang masuk/keluar, keranjang peminjaman (*borrowing cart*), pengajuan permintaan peminjaman, persetujuan admin/operator, dan pelacakan pengembalian.
- **Pengadaan & Stock Opname**: Pengajuan permintaan pengadaan (*procurement requests*), persetujuan, serta sesi pencocokan stok (*stock opname*).
- **Tanda Tangan Digital BAP & Verifikasi QR**: Pembuatan Berita Acara Peminjaman (BAP) bertanda tangan digital lengkap dengan verifikasi publik berbasis QR (`/verify/bap/{token}`).
- **Denah Interaktif Bengkel 2D (*Workshop Digital Twin*)**: Pengelolaan tata letak zona dan node lokasi peralatan di dalam workshop secara visual.
- **AI Defect & Wear Scanner**: Inspeksi kondisi/keausan barang dan penerbitan Berita Acara Kerusakan (BAK).
- **Kalibrasi Perkakas, Tooling Kit & Smart Logistics**: Pemantauan sertifikat kalibrasi, *tool life*, paket *tooling kit*, serta kalkulasi **EOQ/ROP**.
- **K3 Safety Interlock & Induksi APD**: Verifikasi kelayakan APD sebelum peminjaman, pelaporan insiden, dan ekspor audit keselamatan PDF.
- **Laporan, Analitik & Notifikasi**: Dashboard statistik, ekspor laporan PDF (**DomPDF**) & Excel (**PhpSpreadsheet**), log aktivitas, dan notifikasi WhatsApp.

---

## 🛠️ Tech Stack

- **Backend**: PHP 8.2+, Laravel, Livewire, Inertia.js
- **Frontend**: Vue 3, Tailwind CSS, Vite, Axios
- **Dokumen & QR**: `barryvdh/laravel-dompdf`, `phpoffice/phpspreadsheet`, `simplesoftwareio/simple-qrcode`
- **Database & Testing**: MySQL / MariaDB, PHPUnit, Laravel Pint

---

## ⚙️ Instalasi & Panduan Lengkap

1. **Clone repository & install dependensi**
   ```bash
   git clone https://github.com/rayyanbabab/artilia-apps.git
   cd artilia-apps
   composer install
   npm install
   ```

2. **Konfigurasi `.env` & kunci aplikasi**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
   Sesuaikan koneksi database MySQL pada file `.env`, lalu jalankan migrasi:
   ```bash
   php artisan migrate --seed
   ```

3. **Jalankan server development**
   ```bash
   php artisan serve
   npm run dev
   ```

> [!TIP]
> Dokumentasi setup cepat dan detail teknis tersedia di [`QUICK_START.md`](QUICK_START.md), [`CHECKLIST_PEMBUATAN.md`](CHECKLIST_PEMBUATAN.md), dan [`PANDUAN_PEMBUATAN_APLIKASI.md`](PANDUAN_PEMBUATAN_APLIKASI.md).
