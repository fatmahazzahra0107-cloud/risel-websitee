RISEL Vercel-ready static prototype

Cara deploy:
1. Ekstrak ZIP ini.
2. Upload folder project ke repository GitHub (semua isi folder, bukan ZIP mentah).
3. Di Vercel pilih Add New > Project, import repository GitHub.
4. Framework Preset: Other. Build Command: kosongkan. Output Directory: public.
5. Klik Deploy.

Setelah deployment berhasil, kirim URL *.vercel.app agar QR Code dapat dibuat.
Catatan: file ini menyiapkan 50 halaman HTML dan tautan antarhalaman sesuai rute yang terdeteksi. Fungsi backend (akun, database, transaksi) belum tersedia.

Perbaikan prototype terbaru:
- Skema komisi RISEL diseragamkan menjadi 8% pada Laporan Keuangan Mitra.
- Customer diarahkan dari pengajuan ke Pembayaran Aman dengan skema escrow.
- Halaman Pembayaran Aman, status pembayaran, Info Pesanan, dan Garansi Digital saling terhubung dalam alur demo.
- Pembayaran/escrow tetap simulasi prototype; belum memproses dana atau transaksi nyata.
