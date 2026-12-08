# Cara dapat APK (tanpa install Android Studio)

1. Edit `www/index.html`: isi `PDF_BASE` dengan alamat server PDF Anda
   (atau isi kolom `pdf` di `www/catalog.json` dengan URL penuh https://...).
2. Buat repository baru di github.com, upload SEMUA isi folder ini
   (termasuk folder tersembunyi `.github`).
3. Buka tab **Actions** → **Build APK** → tunggu ±5 menit (hijau).
4. Klik run tersebut → bagian **Artifacts** → unduh `kitab-apk` → ekstrak → `app-debug.apk`.
5. Kirim ke HP, install (izinkan "sumber tidak dikenal").

Catatan: ini APK debug (bisa langsung dipasang). Untuk Play Store perlu APK/AAB yang ditandatangani.
