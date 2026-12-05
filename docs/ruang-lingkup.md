# Ruang Lingkup Proyek KantinKita (Rilis 1.0)

## Fitur Dalam Lingkup (In-Scope)

1. **Autentikasi & Manajemen Menu:** Login kasir, pencarian menu, tampilan harga, serta pengelolaan menu dan stok oleh pemilik stan.
2. **Transaksi Kasir (POS):** Pencatatan transaksi langsung, perhitungan total otomatis, pemilihan metode pembayaran, dan pembuatan bukti transaksi.
3. **Pemesanan Mandiri (Preorder):** Pembuatan pesanan oleh mahasiswa dengan pemilihan waktu pengambilan dan pelacakan status pesanan secara _real-time_.
4. **Laporan Penjualan:** Rekapitulasi laporan penjualan harian dan filter berdasarkan rentang tanggal untuk pengelola kantin.

## Fitur Di Luar Lingkup (Out-of-Scope)

1. **Integrasi Payment Gateway Otomatis:** Pembayaran masih dicatat manual oleh kasir (Tunai/QRIS statis) tanpa verifikasi mutasi bank otomatis.
   - _Alasan Pengecualian:_ Membutuhkan proses verifikasi legalitas usaha dan biaya administrasi transaksi pihak ketiga yang memperlambat target peluncuran rilis pertama.
2. **Layanan Pengantaran (Delivery) ke Gedung Kuliah:** Sistem hanya melayani pengambilan langsung di stan kantin (_pickup_).
   - _Alasan Pengecualian:_ Keterbatasan tenaga kurir di tiap stan kantin sehingga fokus utama rilis pertama adalah mengurai antrean di lokasi stan.
