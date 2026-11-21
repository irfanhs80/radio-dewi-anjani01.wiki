
# PANDUAN PROSES BUILD APK
## RADIO DEWI ANJANI

## 1. Pengertian Build APK

Build APK adalah proses mengubah source code aplikasi menjadi file instalasi Android (APK).

Proses build aplikasi Radio Dewi Anjani menggunakan GitHub Actions.

## 2. Persiapan

Pastikan:
- Memiliki akun GitHub.
- Repository radio-dewi-anjani01 tersedia.
- Source code aplikasi sudah tersimpan.
- File konfigurasi workflow build tersedia.

## 3. Menjalankan Build APK

Langkah-langkah:

1. Buka GitHub melalui browser.
2. Masuk ke repository radio-dewi-anjani01.
3. Pilih menu Actions.
4. Pilih workflow Build APK Radio Dewi Anjani.
5. Tekan Run workflow.
6. Pilih branch main jika diminta.
7. Tekan Run workflow untuk memulai proses.

## 4. Memeriksa Proses Build

Setelah workflow berjalan:

1. Buka workflow yang sedang berlangsung.
2. Periksa setiap tahapan proses.
3. Tunggu hingga proses selesai.
4. Pastikan status menunjukkan tanda centang hijau.

Jika muncul tanda silang merah, berarti proses build mengalami kegagalan dan perlu diperiksa.

## 5. Mengunduh APK

Jika proses build berhasil:

1. Buka hasil workflow yang telah selesai.
2. Cari bagian Artifacts.
3. Pilih file APK yang tersedia.
4. Unduh file APK ke smartphone.
5. Instal APK untuk melakukan pengujian.

Catatan: Nama dan lokasi Artifact mengikuti konfigurasi workflow.

## 6. Jika Build Gagal

Beberapa hal yang perlu diperiksa:

- Struktur source code.
- File konfigurasi workflow.
- Dependensi Flutter.
- Konfigurasi Android.
- Pesan kesalahan pada log GitHub Actions.

Perbaiki kesalahan sebelum menjalankan build kembali.

## 7. Pembaruan Aplikasi

Setiap kali source code mengalami perubahan:

1. Simpan perubahan ke repository.
2. Jalankan workflow build.
3. Periksa hasil build.
4. Unduh APK terbaru.
5. Lakukan pengujian sebelum distribusi.

## 8. Persiapan Google Play Store

Sebelum aplikasi dipublikasikan:

- Pastikan aplikasi sudah diuji.
- Siapkan Android App Bundle (AAB).
- Pastikan konfigurasi signing release benar.
- Siapkan ikon dan screenshot aplikasi.
- Lengkapi informasi aplikasi di Google Play Console.

---

RADIO DEWI ANJANI FM 104.6
Anjani - Lombok Timur - NTB
