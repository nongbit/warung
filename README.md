# warung
POS modular monolith berbasis Lazarus/Free Pascal + MariaDB.

## Fitur

- Penjualan tunai dengan kembalian
- Stok milik sendiri dengan metode WAC
- Stok konsinyasi per lot
- Settlement konsinyasi dan pembayaran supplier
- Shift kasir dan rekap kas
- Penerimaan barang dan penyesuaian stok
- Audit log transaksi
- Pembatalan dokumen melalui reversal

## Teknologi

- Lazarus / Free Pascal
- LCL
- MariaDB
- SQLDB
- DBML untuk dokumentasi skema

## Menjalankan

1. Pasang Lazarus dan Free Pascal.
2. Siapkan MariaDB dan buat database.
3. Salin `config/app.example.ini` menjadi `config/app.ini`, lalu sesuaikan koneksi.
4. Jalankan migration database.
5. Buka `WarungPOS.lpi` di Lazarus, build, dan jalankan.

## Dokumentasi

- `docs/architecture.md` - arsitektur dan batas lapisan
- `docs/business_rules.md` - aturan bisnis
- `docs/database_design.md` - desain database
- `docs/operational_manual.md` - prosedur operasional

## Status

Tahap desain dan persiapan implementasi.

## Lisensi

MIT
