# Kasir Warung — Versi Web App (siap host & jadi APK)

Folder ini isinya:
- `index.html` — aplikasi utamanya (semua kode ada di sini, tidak perlu proses build)
- `manifest.json` — supaya bisa "diinstall" sebagai app di Android
- `sw.js` — service worker, bikin app tetap bisa dibuka meski koneksi lemah
- `icon-192.png`, `icon-512.png` — ikon aplikasi

Semua data (produk, transaksi, QRIS) tersimpan di browser HP Anda sendiri (localStorage), bukan di server manapun.

## Fitur yang ada
- Kasir: transaksi, scan barcode (alat scanner atau kamera), pembayaran Tunai/QRIS/Hutang (cicilan), diskon & biaya tambahan (pajak/ongkir/kemasan), cetak struk
- Pelanggan: data nama/alamat/no. telp, pelacakan hutang per pelanggan, catat pembayaran cicilan
- Stok: produk lengkap dengan Harga Jual, Harga Pokok (modal), margin keuntungan otomatis, dan kelompok produk yang bisa ditambah/dihapus sendiri
- Laporan: pendapatan, keuntungan (untung bersih), total piutang beredar, grafik produk terlaris, export ke Excel (.xlsx) dan PDF
- Pengaturan: profil toko, upload QRIS, unduh backup data (.json), pulihkan dari file backup

## Catatan tentang koneksi internet
Aplikasi ini butuh internet saat:
- Pertama kali dibuka (memuat React, font, dsb.)
- Menggunakan scan kamera, atau export Laporan ke Excel/PDF (pustaka-pustaka ini dimuat on-demand dari CDN)

Setelah pertama kali dibuka, transaksi/stok/laporan harian tetap bisa dipakai walau sinyal lemah/offline, tapi untuk hasil paling stabil, buka aplikasi minimal sekali saat ada koneksi setiap harinya.

## Langkah 1 — Hosting gratis

Upload keempat file ini (jangan diubah namanya, biarkan sejajar di folder yang sama) ke salah satu:

**A. GitHub Pages (paling umum & gratis selamanya)**
1. Buat akun GitHub kalau belum punya (github.com)
2. Buat repository baru, misalnya `kasir-warung`
3. Upload semua file dari folder ini ke repository tersebut
4. Buka Settings → Pages → pilih branch `main` → Save
5. Setelah beberapa menit, app Anda online di: `https://<username-anda>.github.io/kasir-warung/`

**B. Netlify (drag & drop, tanpa akun GitHub)**
1. Buka https://app.netlify.com/drop
2. Drag folder ini langsung ke halaman itu
3. Netlify langsung kasih link online-nya, contoh: `https://nama-acak.netlify.app`

## Langkah 2 — Coba di HP Android

1. Buka link hosting-nya di Chrome Android
2. Ketuk menu titik tiga → **"Tambahkan ke Layar Utama" / "Install app"**
3. Ikon "Kasir" akan muncul di layar utama HP, buka fullscreen tanpa address bar — sudah terasa seperti aplikasi asli

## Langkah 3 (opsional) — Jadikan file .apk sungguhan

Kalau masih ingin file `.apk` yang bisa diinstall manual atau di-upload ke Play Store:

1. Buka **https://www.pwabuilder.com**
2. Masukkan URL hosting Anda dari Langkah 1 (misalnya link GitHub Pages/Netlify tadi)
3. Klik "Start" — PWABuilder akan mengecek app Anda
4. Pilih platform **Android** → klik "Generate Package"
5. Download file `.apk` (atau `.aab` kalau mau publish ke Play Store) yang dihasilkan
6. Pindahkan file `.apk` ke HP Android, buka, izinkan "Install dari sumber tidak dikenal" kalau diminta, lalu install seperti biasa

Catatan: APK dari PWABuilder tetap butuh koneksi ke link hosting Anda saat pertama kali dibuka (untuk memuat app), setelah itu bisa dipakai offline karena sudah di-cache oleh service worker.

## Update aplikasi nanti

Kalau saya bantu tambah fitur baru lagi, saya akan kasih ulang file `index.html` (dan kadang `sw.js`) yang sudah diperbarui — tinggal upload ulang/timpa file itu di GitHub Pages atau Netlify, tidak perlu bikin APK baru kalau cuma pakai versi web/PWA-nya (APK yang sudah diinstall otomatis ambil versi terbaru saat dibuka dan ada internet).

**Kalau setelah upload aplikasinya masih terasa belum berubah:**
1. Cek dulu di repo GitHub apakah file yang di sana memang sudah versi terbaru.
2. Buka linknya di jendela Incognito/Penyamaran — kalau di situ sudah tampak baru, berarti hanya cache lokal di HP/browser Anda yang perlu dibersihkan.
3. Di pengaturan browser → Site Settings/Setelan Situs → cari domain GitHub Pages Anda → "Clear data" → buka lagi aplikasinya.
4. Mulai file `sw.js` versi terbaru ini, aplikasi akan selalu mengecek versi terbaru dulu tiap dibuka (selama ada internet), jadi seharusnya masalah ini makin jarang terjadi ke depannya.
