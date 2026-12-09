# Kopi Ruang Kita

Website profil coffee shop Kopi Ruang Kita, dikembangkan sebagai proyek akhir mata kuliah Pemrograman Web dan Basis Data di Universitas Sumatera Utara.

**Live Website:** https://kopiruangkita.web.id

## About

Kopi Ruang Kita merupakan website yang dirancang untuk memperkenalkan coffee shop, menampilkan menu dan promo, serta menyediakan informasi kontak bagi pengunjung.

## Features

- Landing page responsif.
- Informasi dan profil coffee shop.
- Daftar menu dan kategori produk.
- Informasi promo.
- Formulir pesan dan kontak.
- Panel admin dengan autentikasi untuk melihat pesan masuk dan ringkasan pesanan.

## Tech Stack

- React 19
- Vite 8
- Tailwind CSS 4
- JavaScript
- Supabase (PostgreSQL, Authentication, Storage, REST API)

## Architecture

Proyek ini menggunakan React sebagai frontend dan Supabase sebagai Backend as a Service (BaaS).

Supabase menangani kebutuhan database, autentikasi, penyimpanan gambar, dan API. Proyek tidak menggunakan server backend custom seperti Express.js.

## Getting Started

**Prerequisites:** Node.js 20+ dan npm.

1. Clone repository:

   ```bash
   git clone https://github.com/axelmychro/kopi-ruang-kita.git
   cd kopi-ruang-kita
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Buat file `.env` berdasarkan `.env_example`, kemudian isi konfigurasi Supabase:

   ```env
   VITE_SUPABASE_URL=your_supabase_url
   VITE_SUPABASE_PUBLISHABLE_KEY=your_publishable_key
   ```

4. Jalankan aplikasi:

   ```bash
   npm run dev
   ```

## Team

Developed by the Kopi Ruang Kita team.

---

Kopi Ruang Kita
