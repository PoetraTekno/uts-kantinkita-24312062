# Acceptance Criteria Utama

## 1. Pencatatan Transaksi Kasir (Issue #5 & #6)

- **Given:** Kasir sudah masuk ke sistem dan berada di halaman transaksi.
- **When:** Kasir memilih dua jenis menu dengan jumlah berbeda dan menekan tombol hitung/simpan.
- **Then:** Sistem menampilkan subtotal per item, total keseluruhan transaksi secara akurat, dan menyimpan transaksi ke basis data.

## 2. Pembuatan Preorder Mahasiswa (Issue #9 & #10)

- **Given:** Mahasiswa memilih menu dengan stok tersedia (> 0).
- **When:** Mahasiswa mengisi waktu pengambilan pada jam operasional kantin dan mengonfirmasi pesanan.
- **Then:** Pesanan tercatat di sistem dengan status awal "Menunggu" dan muncul di daftar pesanan masuk pada layar kasir.

## 3. Validasi Stok Habis (Issue #15)

- **Given:** Pemilik stan mengubah stok suatu menu menjadi `0` atau stok habis terjual.
- **When:** Mahasiswa atau kasir membuka daftar menu.
- **Then:** Menu tersebut ditandai label "Habis" dan tidak dapat dimasukkan ke dalam keranjang pesanan.
