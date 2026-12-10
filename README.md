<div align="center">

# 📘 eRapor Pelengkap

**Export & Import data pelengkap siswa eRapor SMA — lewat Excel, langsung ke PostgreSQL.**

[![Download](https://img.shields.io/github/v/release/dhannyjsb/erapor-pelengkap?label=Download&style=for-the-badge&logo=github)](https://github.com/dhannyjsb/erapor-pelengkap/releases/latest)
[![Platform](https://img.shields.io/badge/Windows-64--bit-0078D6?style=for-the-badge&logo=windows)](#-syarat)
[![.NET](https://img.shields.io/badge/.NET-8.0-512BD4?style=for-the-badge&logo=dotnet)](https://dotnet.microsoft.com/download/dotnet/8.0)
[![Downloads](https://img.shields.io/github/downloads/dhannyjsb/erapor-pelengkap/total?label=Total%20Download&style=for-the-badge&logo=github&color=success)](https://github.com/dhannyjsb/erapor-pelengkap/releases)

</div>

---

## ✨ Apa ini?

Aplikasi desktop Windows untuk mengelola **data pelengkap siswa** (alamat, orang tua/wali,
asal sekolah, status keluarga, dsb.) pada database **eRapor SMA**. Data bisa ditarik ke
Excel, diedit massal, lalu dikembalikan ke database — tanpa input satu per satu.

## 🚀 Fitur

| Fitur | Keterangan |
|-------|-----------|
| 📤 **Export ke Excel** | Tarik data siswa per semester. Kolom yang boleh diedit disorot, dengan dropdown & proteksi sel otomatis. |
| 📥 **Import dari Excel** | Simpan kembali ke database. Preview dulu — hanya data yang **benar-benar berubah** yang di-update. |
| 🏠 **Upload Alamat Dapodik** | Isi alamat & telepon massal dari file export Dapodik (cocokkan via NISN), lengkap dengan RT/RW. |
| 🔎 **Preview & Validasi** | Setiap perubahan ditampilkan dan divalidasi sebelum disimpan, jadi aman dari salah input. |

## 📦 Download

Ambil versi terbaru di **[halaman Releases »](https://github.com/dhannyjsb/erapor-pelengkap/releases/latest)**
lalu jalankan file `EraporPelengkap-vX.X.X.exe`.

## 🧩 Syarat

- Windows 64-bit
- [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0)
- Database **eRapor SMA (PostgreSQL)** yang sedang berjalan

## 🛠️ Cara Pakai

1. **Jalankan** aplikasi. Buka **⚙️ Pengaturan** bila database ada di komputer/IP lain.
2. **Pilih semester**, lalu klik **Export** untuk mengunduh data ke Excel.
3. **Edit** di Excel — hanya pada kolom yang disorot/diizinkan.
4. Klik **Import**, periksa **preview** perubahan, lalu konfirmasi untuk menyimpan.
5. (Opsional) Gunakan **Upload Alamat** untuk mengisi alamat & telepon dari file Dapodik.

> 💡 **Tips:** selalu uji di database salinan dulu sebelum dipakai pada data asli.

## 📝 Riwayat Versi

Lihat catatan tiap rilis di halaman [**Releases**](https://github.com/dhannyjsb/erapor-pelengkap/releases).

---

## ⚠️ Disclaimer

> Aplikasi ini adalah **alat bantu pihak ketiga** dan **tidak berafiliasi** dengan tim
> pengembang resmi eRapor / Kemendikbud. "eRapor" dan "Dapodik" adalah milik pemiliknya
> masing-masing.
>
> Aplikasi disediakan **apa adanya (as-is)**, tanpa jaminan apa pun. Penggunaan
> sepenuhnya menjadi tanggung jawab pengguna. Pembuat **tidak bertanggung jawab** atas
> segala kerugian, kerusakan, atau kehilangan data yang timbul dari penggunaan aplikasi ini.
> **Selalu backup database sebelum melakukan import.**

---

<div align="center">

Dibuat oleh **[@dhannyjsb](https://github.com/dhannyjsb)** (Kurniawan Ramadhani) · © 2025–present

</div>
