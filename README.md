# Sistem Pelaporan Kerusakan Fasilitas Kampus (SPKK) — Portofolio Pengujian & QA

Repository ini berisi dokumen perencanaan pengujian, kasus uji (*test case*), bukti eksekusi (*evidence*), serta laporan evaluasi kualitas untuk **Sistem Pelaporan Kerusakan Fasilitas Kampus (SPKK)** berbasis web pada Program Studi Sistem Informasi, UIN Sulthan Thaha Saifuddin Jambi.

---

## Struktur Repository

- `01-test-plan/` — Dokumen *Project Charter* dan rencana pengujian.
- `02-test-case/` — *Requirement Traceability Matrix* (RTTM) dan daftar skenario uji.
- `03-evidence/` — Lembar hasil UAT serta tangkapan layar (*screenshot*) bukti pengujian aplikasi.
- `04-defect-log/` — Catatan temuan dan defect pengujian.
- `05-laporan/` — Laporan akhir terintegrasi analisis dan pengujian.
- `06-metrik/` — Rekapitulasi metrik evaluasi kualitas.
- `07-refleksi/` — Refleksi dan *lessons learned* tim.

---

## Dokumentasi Alur Sistem (User & Admin Flow)

Berikut adalah dokumentasi visual sistem yang diurutkan sesuai alur penggunaan aplikasi secara berurutan:

### 1. Landing Page (`EV-21`)
Halaman utama sistem (`laporyuk.my.id/SPKK/`) yang menampilkan informasi ringkas layanan serta tombol navigasi **Login** dan **Register**.
![Landing Page](03-evidence/leanding-page.png)

### 2. Halaman Login (`EV-09`)
Halaman autentikasi pengguna (Mahasiswa/Dosen) menggunakan **NIM/NIP** dan **Password** (`TC-WEB-POS-01`, `TC-WEB-NEG-01`).
![Halaman Login](03-evidence/login.png)

### 3. Dashboard Mahasiswa (`EV-10`)
Halaman utama setelah pengguna berhasil masuk ke sistem. Menampilkan ringkasan status laporan, daftar **Riwayat Aktivitas**, serta tombol **+ Laporan Baru** (`TC-WEB-POS-01`, `TC-WEB-POS-02`).
![Dashboard Mahasiswa](03-evidence/dasboard-user.png)

### 4. Form Pelaporan Kerusakan (`EV-11`)
Formulir pengajuan laporan kerusakan fasilitas yang mencakup Judul Laporan, Kategori, Lokasi, Tingkat Kepentingan, Deskripsi Kerusakan, dan unggah Foto Bukti (`JPG/PNG/JPEG`, maks. 2 MB) (`TC-WEB-POS-02`).
![Form Pelaporan Kerusakan](03-evidence/laporan.png)

### 5. Tracking Status: Diajukan / Riwayat Laporan (`EV-20`)
Setelah laporan dikirim, laporan tersimpan ke dalam daftar riwayat aktivitas pengguna dengan status awal **Menunggu (Diajukan)** sebelum diverifikasi oleh admin (`TC-WEB-EDG-01`, `TC-WEB-EDG-03`).
![Riwayat Aktivitas User](03-evidence/riwayat-user.png)

### 6. Tracking Status: Sedang Diproses (`EV-12` & `EV-22`)
Tampilan modal **Detail Tracking Laporan** ketika laporan telah diverifikasi dan sedang ditangani oleh pihak pengelola, dilengkapi catatan tindak lanjut dari admin (`TC-WEB-POS-03`, `TC-WEB-EDG-06`).
![Detail Tracking Diproses](03-evidence/traking.png)

### 7. Tracking Status: Selesai Diperbaiki (`EV-14`)
Tampilan modal **Detail Tracking Laporan** setelah perbaikan rampung dengan status **Selesai Diperbaiki** beserta dokumentasi foto hasil perbaikan (`TC-WEB-POS-05`).
![Detail Tracking Selesai](03-evidence/selesai.png)

### 8. Logout Pengguna (`EV-15`)
Tombol **Logout** pada bilah navigasi atas dashboard untuk mengakhiri sesi pengguna dan kembali ke halaman login (`TC-WEB-POS-06`).
![Dashboard Logout](03-evidence/logout.png)

---

## Dokumentasi Panel Admin

### 9. Admin: Kelola Semua Laporan (`EV-13`)
Halaman daftar laporan masuk pada panel admin (`laporyuk.my.id/admin/reports/pending`) dengan fitur pencarian dan filter berdasarkan status maupun prioritas (`TC-WEB-POS-04`).
![Admin Kelola Semua Laporan](03-evidence/cari.png)

### 10. Admin: Tindakan & Update Laporan (`EV-18`)
Halaman pengelolaan laporan bagi admin untuk memperbarui status (*Menunggu*, *Dalam Proses Perbaikan*, *Selesai Diperbaiki*, atau *Ditolak*), mengatur tingkat prioritas, mengunggah foto selesai, dan menambahkan catatan (`TC-WEB-POS-04`, `TC-WEB-NEG-05`).
![Admin Tindakan dan Update Laporan](03-evidence/tolak.png)

---

## Dokumentasi Pengujian Negatif & Validasi

### 11. Validasi Login Gagal (`EV-16`)
Pesan peringatan `"NIM atau password salah."` ketika pengguna memasukkan kredensial yang tidak valid (`TC-WEB-NEG-02`).
![Login Gagal](03-evidence/gagallog.png)

### 12. Validasi Form Kosong (`EV-17`)
Sistem menahan pengiriman laporan dan menampilkan peringatan pada kolom wajib yang belum diisi (`TC-WEB-NEG-03`).
![Peringatan Validasi Form](03-evidence/warning.png)

### 13. Detail Tracking Status: Laporan Ditolak (`EV-19`)
Tampilan tracking pada sisi pelapor apabila laporan ditolak oleh admin beserta keterangan alasan penolakan (`TC-WEB-NEG-06`).
![Detail Tracking Ditolak](03-evidence/cattntolak.png)

---

## Tim Penyusun (Kelompok 1 — Kelas 5E)

| No | Nama | NIM | Peran |
| :--- | :--- | :--- | :--- |
| 1 | Mu’ammar Rafi | 701240150 | Koordinator / Leader |
| 2 | Septian Zaki Pratama | 701240111 | Tester |
| 3 | Muhammad Alparabi | 701240131 | Documentation |
| 4 | Ardinata Saputra | 701240133 | Developer |
| 5 | Nursella Zakia Rahmah | 701240139 | Test Planner / QA |
| 6 | Zestia Ramadani | 701240144 | Reviewer |
| 7 | Mufniral | 701240154 | Documentation |