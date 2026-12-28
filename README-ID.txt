PHOENIX PDF & DJVU TO EPUB — BLUE EDITION

ISI PAKET
- index.html: aplikasi utama
- manifest.webmanifest + sw.js: dukungan install PWA
- icon-192.png dan icon-512.png: ikon aplikasi

CARA MEMASANG DI IPAD (MEMERLUKAN HTTPS)
1. Unggah seluruh isi folder ini ke hosting web statis HTTPS (misalnya GitHub Pages atau Netlify).
2. Buka alamat situs tersebut memakai Safari di iPad.
3. Tekan tombol Share / Bagikan di Safari.
4. Pilih Add to Home Screen / Tambahkan ke Layar Utama.
5. Buka ikon Phoenix EPUB dari Home Screen.

CATATAN
- Ini adalah aplikasi web installable (PWA), bukan aplikasi App Store.
- PDF.js, DjVu.js, Tesseract.js, dan JSZip dimuat dari CDN; koneksi internet diperlukan saat pertama kali memuat pustaka dan data OCR.
- File sumber diproses di browser perangkat; tidak dikirim ke server aplikasi.
- Uji dengan salinan dokumen terlebih dahulu. OCR dapat salah membaca hasil scan; periksa EPUB sebelum digunakan.
- Untuk DJVU: mendukung dokumen bundled/satu file; indirect DJVU yang terdiri dari banyak file terkait tidak dijamin.
