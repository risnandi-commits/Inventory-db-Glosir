# Database Inventori Gudang Grosir (MySQL)

Skema database relasional untuk mencatat stok barang, supplier, dan transaksi masuk/keluar di gudang grosir skala kecil. Proyek mandiri yang cocok sebagai bahan belajar, tugas kuliah, atau prototipe backend inventori.

![ERD](ERD-warehouse-inventory.jpg)

## Struktur Tabel

| Tabel | Primary Key | Foreign Key | Fungsi |
|---|---|---|---|
| `suppliers` | `supplier_id` | - | Data supplier dan kontak |
| `categories` | `category_id` | - | Pengelompokan barang |
| `products` | `product_id` | `category_id`, `supplier_id` | Data barang, harga, dan stok saat ini |
| `incoming_transactions` | `incoming_id` | `product_id` | Riwayat barang masuk |
| `outgoing_transactions` | `outgoing_id` | `product_id` | Riwayat penjualan/barang keluar |

--
## Fitur

- **Stok otomatis:** trigger `AFTER INSERT` menambah stok saat barang masuk dan mengurangi stok saat barang keluar.
- **Pencegah stok minus:** trigger `BEFORE INSERT` menolak penjualan jika stok tidak cukup (error `45000`).
- **Riwayat aman:** foreign key transaksi memakai `ON DELETE RESTRICT`, jadi barang yang punya transaksi tidak bisa dihapus.
- **2 View laporan:** `v_neraca_keuntungan` (omset dan profit per produk) dan `v_peringatan_stok` (barang dengan stok di bawah 20).
- **2 Stored Procedure:** `sp_restock_barang` dan `sp_penjualan_grosir` untuk input transaksi lebih mudah.
- **Index:** `idx_nama_barang` untuk pencarian nama barang.
- **Data contoh** dan **query pengujian** sudah termasuk di file SQL.

--
## Cara Pakai

1. Buka phpMyAdmin atau MySQL Workbench.
2. Import file `Inventory-Glosir-db.sql` (database `db_gudang_grosir` dibuat otomatis).
3. Atau lewat terminal:
   ```bash
   mysql -u root -p < Inventory-Glosir-db.sql
   ```

Diuji di MariaDB 10.11.

## Contoh Penggunaan

```sql
-- Laporan keuntungan
SELECT * FROM v_neraca_keuntungan;

-- Barang yang stoknya menipis
SELECT * FROM v_peringatan_stok;

-- Tambah stok barang ID 1 sebanyak 50
CALL sp_restock_barang(1, 50);

-- Catat penjualan: barang ID 1, 10 unit, total Rp320.000
CALL sp_penjualan_grosir(1, 10, 320000.00);
```

--
## Batasan Saat Ini

- `total_harga` transaksi keluar masih diinput manual.
- Transaksi keluar belum punya kolom tanggal.
- Belum ada tabel pelanggan, user, atau retur barang.

--
## Lisensi

Dilisensikan di bawah MIT License — bebas digunakan untuk keperluan pribadi maupun komersial.
