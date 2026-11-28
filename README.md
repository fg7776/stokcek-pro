# StokCek Pro — Proyek Android

Proyek Android Studio yang membungkus file HTML StokCek Pro menjadi aplikasi Android berbasis WebView.

## Isi
- `app/src/main/assets/index.html` — file HTML asli yang diberikan.
- WebView dengan JavaScript dan DOM Storage aktif.
- Aset lokal disajikan melalui `WebViewAssetLoader` pada origin HTTPS lokal.
- Permintaan izin kamera WebView diteruskan ke izin kamera Android.
- Pemilih file untuk impor CSV/TSV/TXT/JSON dan pemindaian barcode dari gambar.

## Cara membuat APK
1. Ekstrak ZIP.
2. Buka Android Studio, pilih **Open**, lalu pilih folder `StokCekPro_AndroidStudio`.
3. Tunggu Gradle Sync selesai. Pastikan Android SDK Platform 35 dan JDK 17 tersedia.
4. Pilih **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. APK debug akan muncul di `app/build/outputs/apk/debug/app-debug.apk`.
6. Pindahkan APK ke HP Android, izinkan instalasi dari sumber tersebut jika diminta, lalu instal.

Alternatif lewat terminal pada folder proyek (setelah Gradle tersedia):
```bash
gradle assembleDebug
```

## Catatan penting
- Proyek ini belum dikompilasi atau diuji pada perangkat Android di lingkungan pembuatan ini. Karena itu, file APK belum disertakan.
- HTML asli masih memuat Tailwind, Lucide, Html5-QRCode, JsBarcode, dan Google Fonts dari CDN. Koneksi internet diperlukan agar bagian yang memakai CDN dapat dimuat.
- Data aplikasi menggunakan IndexedDB/localStorage WebView. Jangan hapus data aplikasi atau uninstall jika data lokal belum diekspor/dicadangkan.
- Kamera memerlukan izin saat pertama kali fitur scan digunakan. Pastikan memakai Android System WebView/Chrome yang mutakhir.
- Pemilih file menggunakan Android file picker; alur kamera langsung dari atribut `capture` dapat berbeda antarperangkat. Fitur scan melalui kamera WebRTC membutuhkan izin kamera.
- Untuk rilis publik, tambahkan ikon, kebijakan privasi, pengujian pada beberapa versi Android, dan penandatanganan release key sendiri.
