## 3. User Manual (Panduan Penggunaan Aplikasi)

### A. Untuk Pengunjung (Publik)
1. Buka tautan aplikasi (**Online** atau **Lokal**) melalui browser.
2. Denah parkir 20 slot akan langsung tampil tanpa perlu masuk/login.
3. Pantau status warna petak secara berkala:
   - **Hijau** = Kosong
   - **Merah** = Terisi
   - **Oranye** = Dalam Perbaikan
4. Status denah akan diperbarui otomatis sekitar setiap **2 detik**.

### B. Instalasi Pertama Kali (Admin Utama di Laragon)
1. Ekstrak seluruh isi arsip `Smart-Parking-Final-GitHub.zip` ke dalam folder `C:\laragon\www\smart-parking`. Pastikan file `sprint-3\public\index.html` sudah tersedia.
2. Buka **Laragon** lalu klik **Start All** untuk menjalankan Apache dan MySQL (pastikan PHP 8.1+ dengan ekstensi PDO MySQL aktif).
3. Buka **phpMyAdmin**, kemudian buat database baru bernama `smart_parking`.
4. Akses `http://localhost/smart-parking/sprint-3/public/index.html` di browser.
5. Klik **Login Admin → Register Perdana**.
6. Isi form konfigurasi dan akun utama:
   - **User & Password MySQL lokal** (kosongkan kolom password jika MySQL lokal tidak memakai password).
   - **Username**, **Email**, **Password** (8–72 karakter), dan **Konfirmasi Password** untuk akun admin utama.
7. Klik **Aktifkan admin utama**, lalu klik **Kembali ke Login Admin**.

### C. Panduan Operasional Admin
- **Login Admin:** Klik tombol **Login Admin** dan masukkan username/email beserta password yang sudah terdaftar.
- **Menjalankan & Menjeda Simulasi:** Klik **Mulai Simulasi** untuk mengaktifkan pergerakan kendaraan otomatis. Klik **Jeda** apabila ingin mengubah status petak (`Masuk`, `Keluar`, atau `Perbaikan`) secara manual.
- **Menjalankan Simulasi Latar (Lokal):** Jika ingin simulasi tetap berjalan saat semua tab browser ditutup, klik dua kali file `Aktifkan-Simulasi-Latar.vbs` di dalam folder `sprint-3`.
- **Reset Petak:** Gunakan tombol **Reset** untuk menjeda simulasi dan mengosongkan seluruh petak tanpa menghapus riwayat kejadian yang sudah tercatat.
- **Laporan Harian & Ekspor CSV:** Buka menu laporan, pilih tanggal (WIB), lihat grafik/tabel rekap, dan klik tombol ekspor untuk mengunduh file CSV.
- **Persetujuan Admin Baru:** Admin utama dapat meninjau daftar pendaftar berstatus `pending` dan memilih untuk menyetujui (`active`) atau menolak (`rejected`) permohonan akses.
```[cite: 2, 3]
