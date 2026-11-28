# Portofolio — Gideon Morris Simamora (Sakuga-Sec Edition)

Paket siap deploy ke **Vercel** berdasarkan file `portofolio_gideon_morris_simamora.html` lengkap dengan seluruh aset PDF sertifikat dan foto profil.

## Struktur Folder
- `index.html` — Kode utama dari `portofolio_gideon_morris_simamora.html`
- `vercel.json` — Konfigurasi header keamanan HTTP (CSP, HSTS, X-Frame-Options, COOP/CORP, dll.)
- `assets/images/` — Foto profil asli (`gideon-avatar.jpg`)
- `assets/certificates/` — 5 dokumen PDF sertifikat asli
- `assets/cv/` — Slot untuk menyimpan file `CV_Gideon_Morris_Simamora.pdf`
- `robots.txt` & `sitemap.xml` — Konfigurasi SEO

## Cara Deploy ke Vercel
1. Ekstrak seluruh isi ZIP ini ke folder proyek Anda.
2. Push ke repository GitHub (atau drag-and-drop folder via Vercel CLI `vercel --prod`).
3. Import repository di [vercel.com](https://vercel.com) dengan Framework Preset **Other**, lalu klik **Deploy**.

## Memperbarui konten
- Edit `PORTFOLIO_DATA.writeups` di `index.html` untuk menambahkan CTF write-up. Bagian ini kosong untuk sementara.
- `PORTFOLIO_DATA.projects` berisi HabitKu dan Brandify AI.
- Foto profil asli tampil secara default. Tombol MODE dapat beralih ke ilustrasi anime yang sudah ada.
