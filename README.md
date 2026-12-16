# 📦 Cek Resi - Manajemen & Rekonsiliasi Resi Harian

Aplikasi web ringan berbasis browser (*client-side*) untuk mempercepat proses pengecekan, ekstraksi, dan pengelompokan nomor resi pengiriman harian tanpa perlu upload data ke server.

## Cara Menjalankan

- **Dari komputer:** simpan `index.html` bersama seluruh folder `assets`, lalu buka `index.html` dengan Chrome atau Edge.
- **GitHub Pages:** publikasikan `index.html` dan seluruh folder `assets` dari proyek yang sama. Buka URL Pages untuk versi online.
- Kedua cara memakai aplikasi dan fitur yang sama; file PDF tetap diproses lokal di browser.

## ✨ Fitur Utama

1. **Cek Keberangkatan**
   - Membandingkan daftar resi hari ini (input teks/TXT/CSV/spreadsheet/PDF) dengan data keberangkatan yang sudah di-scan.
   - Membaca spreadsheet XLSX, XLS, XLSM, XLSB, ODS, atau CSV; PDF resi diekstrak ke daftar hari ini.
   - Mendeteksi resi mana saja yang belum masuk daftar keberangkatan secara otomatis.
2. **Baca PDF Resi**
   - Membaca dan mengekstrak nomor resi dari banyak file label PDF sekaligus.
   - Memproses halaman satu per satu dengan indikator kemajuan, termasuk untuk PDF tebal.
   - Menggunakan teks PDF yang bisa diseleksi tanpa OCR jika sudah memadai; OCR dicoba untuk halaman minim teks atau saat resi belum terdeteksi.
   - Ukuran render OCR dibatasi untuk mengurangi beban pada PDF besar; PDF hasil scan penuh tetap membutuhkan OCR per halaman.
   - Worker OCR dimuat langsung dari aset lokal agar dapat berjalan saat aplikasi dibuka dari file lokal.
   - Halaman yang memerlukan OCR diproses dengan pool 2–4 worker, pemindaian cepat lalu retry jika resi belum terdeteksi atau confidence rendah; status dibatasi agar UI tetap responsif.
   - Jika OCR atau pembacaan satu halaman gagal, halaman lain tetap diproses dan peringatannya ditampilkan.
   - Otomatis melewati nomor resi duplikat (*deduplication*) dengan mode **Ganti daftar** atau **Tambah ke daftar**.
3. **Pisah Kilat / Biasa**
   - Mengelompokkan resi dari label PDF berdasarkan jenis layanan pengiriman (**Pengiriman Kilat** vs **Pengiriman Biasa**).
   - Mendukung pencarian cepat dan ekspor hasil ke clipboard (*Copy resi*) maupun file **CSV**.
4. **Pisah per Ekspedisi**
   - Mengelompokkan resi unik ke 18 ekspedisi terdaftar, seperti JNE, J&T, SiCepat, SPX, GoSend, dan lainnya.
   - Prefix tiap nomor resi dipakai lebih dulu; teks ekspedisi di sekitar nomor hanya menjadi fallback.
   - Hanya resi yang ekspedisinya dikenali masuk ke total dan kategori; sisanya ditampilkan sebagai belum dikenali.
   - Kategori bisa dicari, disalin, atau diunduh sebagai **CSV**.
5. **PDF ke Spreadsheet**
   - Membaca PDF yang diunggah khusus di tab ini dan membuat satu baris untuk setiap nomor resi unik.
   - Menampilkan nomor resi, ekspedisi, data pengirim/penerima, tanggal, jenis layanan, dan nama file PDF jika terbaca.
   - Mendukung mode **Ganti daftar** atau **Tambah ke daftar**, pencarian, serta ekspor ke **XLSX** atau **ODS**.
   - Kolom yang tidak ditemukan dibiarkan kosong. Hasil pembacaan data label dapat berbeda tergantung tata letak PDF.

## 🔒 Privasi & Keamanan Data
Seluruh proses pembacaan file Excel dan PDF dilakukan **100% secara lokal di browser** pengguna. Tidak ada data resi atau dokumen yang dikirim maupun disimpan ke server eksternal.
