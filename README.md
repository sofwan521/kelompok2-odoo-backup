# Cadangan Database Odoo Kelompok 2

Repositori ini menyimpan cadangan database Odoo Kelompok 2 (Sofwan, Akbar, dan Sholeh). Modul yang tercatat dalam cadangan mencakup Project, Website, Employees (HR), dan Timesheets.

- Nama database asal **Kelompok2_Sofwan_Akbar_Sholeh**
- Versi Odoo **19.0-20260908**
- Versi PostgreSQL asal **18.0**
- Arsip [Kelompok2_Sofwan_Akbar_Sholeh_2026-12-08_03-40-06.zip](./Kelompok2_Sofwan_Akbar_Sholeh_2026-12-08_03-40-06.zip)
- SHA-256 arsip **910771f65ccbc7e1ccca61d6c162ff5310d199cb0e945f982b1f2b0a744ab887**

Arsip berisi `dump.sql` (data PostgreSQL), `manifest.json` (metadata versi dan modul), serta `filestore/` (lampiran Odoo). Cadangan database dapat memuat data pribadi. Batasi akses repositori kepada anggota yang berwenang.

## Cara memulihkan database

1. Siapkan Odoo 19.0 dengan modul yang diperlukan. Gunakan PostgreSQL 18 untuk menyamai lingkungan asal.
2. Unduh arsip ZIP di atas dari GitHub dan biarkan arsip tetap dalam format ZIP.
3. Buka Database Manager pada server tujuan melalui `/web/database/manager`.
4. Pilih **Restore Database**, masukkan master password server Odoo tujuan, pilih arsip ZIP, lalu gunakan nama database baru, misalnya `kelompok2_restore`.
5. Setelah pemulihan selesai, masuk ke database hasil pemulihan dan periksa data serta lampiran.

[Dokumentasi Odoo 19.0 tentang pemulihan database](https://www.odoo.com/documentation/19.0/administration/hosting.html)
