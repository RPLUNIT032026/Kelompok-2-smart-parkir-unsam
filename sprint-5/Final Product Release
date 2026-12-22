- **Nama Produk:** Smart Parking Digital Twin Kampus (Universitas Samudra)
- **Versi:** `v1.0.0` (Final Release – Sprint 5, Desember 2026)
- **Status:** Stabil / Siap Demo & Pengumpulan
- **Teknologi:** PHP 8.1+ (PDO MySQL, strict types, zona waktu `Asia/Jakarta` / WIB), MySQL (7 tabel), HTML5, CSS3, Vanilla JavaScript

### Ringkasan Fitur Utama
1. **Pemantauan Denah Real-Time (20 Slot):**
   - Satu denah interaktif berisi **10 petak motor (`M-01` s.d. `M-10`)** di sisi kiri dan **10 petak mobil (`C-01` s.d. `C-10`)** di sisi kanan.
   - Indikator status warna:
     - **Hijau:** Kosong (`empty`)
     - **Merah:** Terisi (`occupied`)
     - **Oranye:** Dalam Perbaikan (`maintenance`)
   - Data diperbarui secara otomatis dari MySQL melalui `public/api.php` sekitar setiap **2 detik**.
2. **Akses Publik & Panel Admin:**
   - Pengunjung dapat langsung memantau ketersediaan petak tanpa perlu login.
   - Admin yang terautentikasi dapat melihat detail pelat nomor, waktu masuk, serta mengendalikan status petak dan simulasi.
3. **Manajemen Akun Admin Berjenjang:**
   - Mendukung **Register Perdana** (menjadi *project owner* / admin utama saat instalasi lokal belum memiliki pemilik).
   - Pendaftar berikutnya berstatus `pending` dan menunggu persetujuan (`active` / `rejected`) dari admin utama.
4. **Simulasi Otomatis & Kontrol Manual:**
   - Mendukung 3 mode kecepatan: `slow`, `normal`, dan `fast`.
   - Fitur **Mulai / Jeda Simulasi** serta **Reset** (mengosongkan petak tanpa menghapus riwayat kejadian).
   - Mendukung eksekusi simulasi di latar belakang melalui `bin/worker.php` (dengan *file lock* satu proses per instalasi) dan peluncur Windows `Aktifkan-Simulasi-Latar.vbs`.
5. **Laporan Harian WIB & Ekspor CSV:**
   - Filter berdasarkan tanggal untuk menampilkan daftar kendaraan masuk (hingga 50 baris per halaman).
   - Grafik masuk/keluar per jam, rekap jenis kendaraan, 5 slot terpopuler, dan fitur unduh data ke format **CSV**.

### Keamanan & Integritas Data
- Transaksi database atomik (`beginTransaction` / `commit` / `rollBack`) untuk menjaga konsistensi tabel `slots`, `events`, dan `daily_reports`.
- Proteksi CSRF (`X-CSRF-Token` dengan `hash_equals`), cookie sesi `HttpOnly` & `SameSite=Lax`, serta enkripsi kata sandi dengan `password_hash()`.
- Pembatasan installer perdana (`public/pasang.php`) hanya untuk akses lokal (`localhost`, `127.0.0.1`, `[::1]`, `smart-parking.test`, `smart-parkir.test`) dengan `GET_LOCK` MySQL.
- Proteksi direktori sensitif (`bin/`, `database/`, `docs/`, `server/`, `tests/`) menggunakan `.htaccess`.
