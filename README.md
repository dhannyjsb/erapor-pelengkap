# eRapor Pelengkap

Aplikasi desktop (Windows) untuk export/import data pelengkap siswa eRapor SMA
ke/dari Excel, serta upload alamat & telepon dari file Dapodik. Terhubung ke
database PostgreSQL eRapor.

## Download

Ambil file `.exe` terbaru di halaman **[Releases](../../releases)**.

## Syarat

- Windows 64-bit
- [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/8.0)
- Database eRapor SMA (PostgreSQL) berjalan di komputer/jaringan

## Fitur

- Export data siswa pelengkap ke Excel (dengan dropdown & proteksi kolom)
- Import perubahan dari Excel kembali ke database (hanya data yang berubah)
- Upload alamat & telepon dari file export Dapodik

## Penggunaan

1. Jalankan aplikasi, atur Host/IP database di menu Pengaturan bila perlu.
2. Pilih semester, lalu Export untuk mengambil data.
3. Edit di Excel pada kolom yang diizinkan, lalu Import kembali.

---
© 2025 dhannyjsb (Kurniawan Ramadhani)
