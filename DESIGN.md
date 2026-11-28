---
version: alpha
name: heypost
description: Antarmuka kasir untuk pekerja toko yang perlu membaca menu, memeriksa pesanan, dan menyelesaikan pembayaran dengan cepat dan tenang.
colors:
  ground: "#F7F8F7"
  surface: "#ffffff"
  ink: "#111713"
  muted: "#68736C"
  signal: "#F5B900"
  line: "#E5E9E6"
typography:
  display:
    fontFamily: Archivo Variable
    fontSize: 32px
    fontWeight: 720
    letterSpacing: -0.035em
  body:
    fontFamily: Figtree Variable
    fontSize: 14px
    lineHeight: 1.45
rounded:
  sm: 8px
  md: 12px
spacing:
  sm: 8px
  md: 16px
  lg: 24px
components:
  button-primary:
    backgroundColor: "{colors.signal}"
    textColor: "{colors.surface}"
    rounded: "{rounded.sm}"
    padding: 0 16px
---

## Overview

heypost adalah alat kerja kasir, bukan halaman pemasaran. Arah visualnya mengambil kejelasan struk dan label inventori: angka mudah dipindai, batas informasi tegas, dan aksi selalu terlihat. Identitas hitam, putih, dan kuning emas mengikuti aplikasi HeyPost; kuning dipakai sebagai aksen tindakan dan fokus tanpa mengurangi keterbacaan.

## Colors

- **Ground (#F7F8F7):** bidang kerja netral yang membedakan katalog dari panel pesanan.
- **Surface (#ffffff):** formulir, panel pesanan, tabel, dan dialog.
- **Ink (#111713):** judul, harga, total, dan angka operasional.
- **Muted (#68736C):** informasi sekunder dengan kontras yang tetap terbaca.
- **Signal (#F5B900):** aksen merek, tindakan utama, pilihan aktif, dan fokus. Gunakan teks gelap di atas bidang kuning untuk menjaga kontras.
- **Line (#E5E9E6):** pemisah struktural; tidak digunakan sebagai dekorasi.

## Typography

Archivo Variable dipakai untuk judul halaman dan angka utama. Figtree Variable dipakai untuk kontrol, isi, dan label. Harga, total, stok, serta metrik memakai angka tabular. Ukuran label kecil tidak boleh mengorbankan keterbacaan.

## Layout

Desktop memakai navigasi kiri, katalog yang mengalir, dan panel pesanan tetap. Mobile memakai dua kolom produk, navigasi bawah, serta keranjang sebagai panel bawah. Tidak ada aksi yang hanya tersedia melalui hover. Semua halaman memakai heading, toolbar, dan ritme spasi yang sama.

Autentikasi memakai komposisi dua kolom di desktop dan satu kolom di mobile. Navigasi mengikuti role: kasir hanya melihat Kasir dan Transaksi; manager juga melihat Produk dan Laporan; owner mendapatkan Pengaturan untuk outlet dan karyawan. Pemilih outlet tersedia di sidebar desktop dan bar workspace mobile. Halaman administrasi memakai daftar berbaris dengan formulir dalam dialog, bukan kartu bersarang.

## Elevation & Depth

Permukaan umumnya datar. Bayangan hanya untuk elemen yang benar-benar melayang di atas pekerjaan, seperti dialog. Navigasi bawah memakai permukaan solid agar tetap jelas di atas konten.

## Shapes

Radius 8 px untuk kontrol dan gambar produk; 12 px untuk panel besar. Hindari radius dan bayangan baru pada setiap kartu.

## Components

Gunakan kembali navigasi, tombol, kolom pencarian, tabel, dialog, dan token di halaman ini. Target interaktif minimal 44 px. State aktif harus terlihat melalui lebih dari sekadar perubahan warna halus.

## Do's and Don'ts

- Do utamakan total, harga, stok, dan aksi pembayaran dalam hierarki visual.
- Do sediakan state fokus, sentuh, kosong, muat, dan galat yang jelas.
- Don't change: identitas hitam, putih, dan kuning emas HeyPost, Archivo Variable, dan Figtree Variable.
- Don't use: gradien dekoratif, glassmorphism tanpa kebutuhan, kartu bersarang, label mono serba kapital, atau glassmorphism dekoratif dan gradien yang tidak memiliki fungsi.
