# Test Case Black-Box (baseline UAT v0.1)

| ID | Kategori | Area | Skenario | Hasil diharapkan | Hasil aktual | Status | Bukti |
|---|---|---|---|---|---|---|---|
| TC-WEB-POS-01 | Positive | Autentikasi & sesi | Login dengan kredensial benar (Mahasiswa/Dosen) | Sesi dibuat, masuk ke Dashboard User | Berhasil login dan masuk ke dashboard user | PASS | EV-03 |
| TC-WEB-POS-02 | Positive | Pelaporan | Mengirim laporan kerusakan | Laporan tersimpan, status Pending | Berhasil mengirim laporan dan tersimpan | PASS | EV-03 |
| TC-WEB-POS-03 | Positive | Tracking | Tracking laporan | Status tampil sesuai* | Status tampil sesuai | PASS | - |
| TC-WEB-POS-04 | Positive | Admin | Admin verifikasi dan prioritas | Status/prioritas berubah* | Status/prioritas berubah | PASS | - |
| TC-WEB-POS-05 | Positive | Admin | Admin menyelesaikan laporan | Status Selesai terlihat user* | Status Selesai terlihat user | PASS | - |
| TC-WEB-POS-06 | Positive | Autentikasi & sesi | Logout | Kembali ke halaman login* | Kembali ke login | PASS | - |
| TC-WEB-NEG-01 | Negative | Keamanan & akses | Akses URL admin tanpa login | Sistem memblokir dan redirect ke Login | Tetap di halaman login | PASS | EV-04 |
| TC-WEB-NEG-02 | Negative | Autentikasi & sesi | Login dengan kredensial salah | Tampil pesan "Login Gagal" | Menampilkan pesan gagal login | PASS | EV-04 |
| TC-WEB-NEG-03 | Negative | Pelaporan | Submit form dengan data kosong | Sistem menahan form, muncul peringatan | Muncul peringatan untuk mengisi form yang kosong | PASS | EV-04 |
| TC-WEB-NEG-04 | Negative | Pelaporan | Upload file bukan JPG/PNG | Validasi menolak file selain JPG/PNG, kembali ke form | Laporan tidak bisa dikirim, kembali ke form | PASS | EV-05 |
| TC-WEB-NEG-05 | Negative | Admin | Penolakan laporan tanpa keterangan | Admin harus mengisi keterangan penolakan | Penolakan mewajibkan keterangan | PASS | EV-05 |
| TC-WEB-NEG-06 | Negative | Keamanan & akses | Uji kerentanan XSS | Script disimpan sebagai teks biasa | Catatan/keterangan disimpan sebagai teks biasa | PASS | EV-05 |
| TC-WEB-EDG-01 | Boundary | Pelaporan | Deskripsi tepat 50 karakter (batas minimum) | Lolos validasi dan berhasil dikirim | Lolos validasi dan laporan terkirim | PASS | EV-06 |
| TC-WEB-EDG-02 | Boundary | Pelaporan | Deskripsi 49 karakter (di bawah batas) | Sistem menolak pengiriman, kembali ke form kosong | Kembali ke form pelaporan kosong | PASS | EV-06 |
| TC-WEB-EDG-03 | Boundary | Pelaporan | Foto berukuran 2 MB (batas maksimum) | Upload sukses (respons < 5 detik) | Upload sukses (respons "cepat", tidak terukur) | PASS | EV-06 |
| TC-WEB-EDG-04 | Boundary | Pelaporan | Foto berukuran 2,1 MB (melebihi batas) | Sistem menolak pengiriman, kembali ke form kosong | Kembali ke form pelaporan kosong | PASS | EV-07 |
| TC-WEB-EDG-05 | Boundary | Autentikasi & sesi | Sesi 30 menit 1 detik | Sesi expired, kembali ke Landing Page | Sesi expired, login ulang, kembali ke landing page | PASS | EV-07 |
| TC-WEB-EDG-06 | Boundary | Pelaporan | Judul 255 karakter (batas maksimum) | Data tersimpan, teks tidak terpotong | Data tersimpan dan tidak terpotong | PASS | EV-07 |

\* Hasil diharapkan POS-03 sampai POS-06 diturunkan dari hasil aktual ringkas (status PASS) karena lembar UAT aslinya tidak terlampir di laporan sumber. Perlu diverifikasi ulang (lihat defect D-02).

## Cakupan terhadap scope charter
| Area scope | Test case | Status | Catatan |
|---|---|---|---|
| Registrasi | - | Belum | Tidak ada test case |
| Login, logout, masa berlaku sesi | POS-01, POS-06, NEG-02, EDG-05 | Tercakup | Batas sesi baru diuji satu sisi (D-03) |
| Dashboard user dan form laporan | POS-02, NEG-03, EDG-01, EDG-02, EDG-06 | Tercakup | Batas judul baru diuji di 255 (D-03) |
| Upload foto bukti (format, ukuran) | NEG-04, EDG-03, EDG-04 | Tercakup | Batas 2 MB diuji dua sisi |
| Pelacakan status, riwayat, detail laporan | POS-03 | Sebagian | Satu TC; riwayat dan detail tidak diuji terpisah |
| Dashboard admin (verifikasi, prioritas, status, catatan, foto) | POS-04, POS-05, NEG-05 | Sebagian | Pencarian, filter, arsip, foto progres belum diuji |
| Ulasan dan rating pelapor | - | Belum | Tidak ada test case |
| Pembatasan hak akses guest/user/admin | NEG-01 | Sebagian | Hanya guest ke admin; user ke admin dan admin ke user belum |
| Keamanan dasar (5 sub-item charter) | NEG-01, NEG-02, NEG-04, NEG-06 | Sebagian | 4 dari 5 sub-item; akses lintas peran belum |
| Usability, responsif, kompatibilitas browser | - | Belum | Tidak ada test case maupun hasil per browser |

## RTTM
Pemetaan requirement ke test case ada di `RTTM_Form_Pelaporan_Kerusakan.docx` (R-01 sampai R-06 untuk fitur Form Pelaporan Kerusakan).
