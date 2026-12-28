# Perpustakaan Digital Litbang BPP GPIBI (PWA Siap GitHub Pages)

Paket ini sudah dilengkapi konfigurasi **Progressive Web App (PWA)** sehingga saat jemaat membuka link GitHub Pages di HP, muncul opsi **Install ke HP** dan ikon Perpustakaan Digital GPIBI langsung tersimpan di layar utama.

## Isi File
- `index.html` — Halaman utama aplikasi Perpustakaan Digital (16 modul, 4 rak)
- `manifest.json` — Konfigurasi nama aplikasi, warna tema, dan ikon PWA
- `sw.js` — Service Worker agar aplikasi bisa di-install dan tetap ringan
- `icons/icon-192.png` & `icons/icon-512.png` — Ikon resmi GPIBI untuk layar utama HP

## Cara Upload ke GitHub Pages (Gratis)
1. Login ke [github.com](https://github.com) lalu klik **New repository**.
2. Beri nama repositori, misalnya `perpustakaan-digital-gpibi`, pilih **Public**, lalu klik **Create repository**.
3. Klik **uploading an existing file**, lalu **unggah semua isi folder ini** (`index.html`, `manifest.json`, `sw.js`, dan folder `icons` beserta isinya). Pastikan `index.html` berada di posisi paling luar (root repositori).
4. Klik **Commit changes**.
5. Buka tab **Settings** → menu **Pages** (di sebelah kiri).
6. Pada bagian **Build and deployment → Source**, pilih **Deploy from a branch**, pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
7. Tunggu 1–2 menit. Link publik akan muncul di bagian atas halaman Pages (contoh: `https://username.github.io/perpustakaan-digital-gpibi/`).

## Cara Jemaat Install ke HP
- **Android (Chrome / Edge):** Buka link → ketuk tombol **"Pasang Aplikasi di HP"** yang muncul di bagian atas aplikasi → pilih **Install**.
- **iPhone / iPad (Safari):** Buka link → ketuk tombol **"Pasang di iPhone"** untuk melihat panduan singkat (ketuk ikon **Bagikan** → **Tambah ke Layar Utama**).
