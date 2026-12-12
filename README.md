# 📦 Cek Resi - Manajemen & Rekonsiliasi Resi Harian

Aplikasi web ringan berbasis browser (*client-side*) untuk mempercepat proses pengecekan, ekstraksi, dan pengelompokan nomor resi pengiriman harian tanpa perlu upload data ke server.

## ✨ Fitur Utama

1. **Cek Keberangkatan**
   - Membandingkan daftar resi hari ini (input teks/TXT/CSV/Excel) dengan data Excel keberangkatan yang sudah di-scan.
   - Mendeteksi resi mana saja yang belum masuk daftar keberangkatan secara otomatis.
2. **Baca PDF Resi**
   - Membaca dan mengekstrak nomor resi dari banyak file label PDF sekaligus.
   - Otomatis melewati nomor resi duplikat (*deduplication*) dengan mode **Ganti daftar** atau **Tambah ke daftar**.
3. **Pisah Kilat / Biasa**
   - Mengelompokkan resi dari label PDF berdasarkan jenis layanan pengiriman (**Pengiriman Kilat** vs **Pengiriman Biasa**).
   - Mendukung pencarian cepat dan ekspor hasil ke clipboard (*Copy resi*) maupun file **CSV**.

## 🔒 Privasi & Keamanan Data
Seluruh proses pembacaan file Excel dan PDF dilakukan **100% secara lokal di browser** pengguna. Tidak ada data resi atau dokumen yang dikirim maupun disimpan ke server eksternal.
