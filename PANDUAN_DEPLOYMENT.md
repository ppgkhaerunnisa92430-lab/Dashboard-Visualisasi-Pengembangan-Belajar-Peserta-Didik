# Paket Aplikasi Web (PWA) — Dashboard Visualisasi Data Perkembangan Belajar Siswa SMK

Penyusun: **Khaerunnisa** (SMKN 3 GOWA)  
Program: **10.000 Karya Digital Guru 2026 — Dinas Pendidikan Provinsi Sulawesi Selatan**

## Isi Paket File
1. `index.html` — Halaman utama aplikasi web dashboard interaktif (siap unggah).
2. `manifest.json` — Konfigurasi Progressive Web App (PWA) agar aplikasi dapat diinstal ke layar utama HP Android/iOS maupun Desktop (Windows/macOS/Chromebook).
3. `sw.js` — Service Worker untuk dukungan akses cepat dan caching halaman utama.
4. `icon.svg` — Ikon vektor aplikasi beresolusi tinggi.
5. `PANDUAN_DEPLOYMENT.md` — Panduan langkah demi langkah publikasi daring.

---

## Cara 1: Publikasi Gratis via GitHub Pages (Direkomendasikan)
1. Masuk ke akun **GitHub** (https://github.com) lalu klik **New Repository**.
2. Beri nama repositori (misal: `dashboard-perkembangan-siswa-smk`), pilih **Public**, lalu klik **Create repository**.
3. Klik **uploading an existing file**, lalu unggah keempat file utama (`index.html`, `manifest.json`, `sw.js`, `icon.svg`) sekaligus.
4. Klik **Commit changes**.
5. Buka tab **Settings** -> menu **Pages** -> pada bagian **Branch**, pilih `main` dan folder `/root`, lalu klik **Save**.
6. Tunggu 1–2 menit hingga tautan HTTPS aktif di bagian atas halaman Pages.

## Cara 2: Publikasi Instan via Netlify Drop
1. Ekstrak file `.zip` ini menjadi satu folder biasa.
2. Buka https://app.netlify.com/drop di browser.
3. Seret (*drag & drop*) folder hasil ekstrak ke area unggahan Netlify.
4. Tautan aplikasi web langsung aktif dalam beberapa detik.

## Cara Instalasi ke HP atau Laptop (Seperti Aplikasi Native)
Setelah aplikasi dibuka melalui tautan HTTPS (GitHub Pages / Netlify):
- **Di Google Chrome / Microsoft Edge (Laptop/PC):** Klik ikon **Install App** (ikon layar dengan tanda panah ke bawah) di sisi kanan bilah alamat URL.
- **Di Android (Chrome):** Ketuk menu titik tiga (`⋮`) -> pilih **Tambahkan ke Layar utama / Install app**.
- **Di iPhone/iPad (Safari):** Ketuk ikon **Share** -> pilih **Add to Home Screen**.
