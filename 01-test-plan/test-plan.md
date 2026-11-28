# Test Plan 

Disusun dari Project Charter v0.2 (`Project-Charter-v0.2.docx`) dan diselaraskan dengan 18 test case black-box (baseline UAT v0.1). Hasil eksekusi test case ada di `02-test-case`, bukan di dokumen ini.


## 1. Objek uji
SPKK berbasis web dengan hak akses user (mahasiswa, dosen/staf) dan admin. Versi build: dicatat pada setiap eksekusi (belum tercatat pada UAT v0.1).
Dasar pengujian saat ini adalah **18 test case black-box**: 6 positive (`TC-WEB-POS-01` sampai `POS-06`), 6 negative (`NEG-01` sampai `NEG-06`), dan 6 boundary (`EDG-01` sampai `EDG-06`). Daftar lengkapnya ada di bagian 5.

## 2. Strategi dan level uji
| Level | Teknik | Alat | Test case |
|---|---|---|---|
| Black-box / UAT | Positive, negative, boundary (dua sisi: n-1, n, n+1) | Browser (Chrome, Firefox, Edge, Brave), Postman | Seluruh 18 TC |
| Sistem end-to-end | Rangkaian pelaporan sampai status Selesai | Browser | POS-02, POS-03, POS-04, POS-05 |
| Keamanan dasar | Akses tanpa login, lintas peran, kredensial salah, XSS, upload tidak valid | Browser, Postman | NEG-01, NEG-02, NEG-04, NEG-06, EDG-05 (lintas peran belum ada TC) |
| White box | Unit/feature test, basis path testing, coverage, review statis | PHPUnit, PCOV atau Xdebug | Belum ada test case |

Komposisi 18 test case: Positive 6 (33,3%), Negative 6 (33,3%), Boundary 6 (33,3%).

## 3. Scope
**In scope:** registrasi, login/logout/sesi; dashboard user dan form laporan; upload foto; tracking, riwayat, detail; dashboard admin (statistik, pencarian, filter, arsip, status, prioritas, catatan, foto); ulasan dan rating; hak akses guest/user/admin; keamanan dasar; usability, responsif, kompatibilitas browser; white box AuthController, ReportController, model Report, User, Feedback; checklist kesiapan implementasi.
**Out of scope:** penetration test menyeluruh, load/stress, pengembangan fitur dan perbaikan kode, perubahan SRS, uji perangkat fisik, kondisi operasional jangka panjang.

### 3.1 Cakupan test case terhadap scope black-box
Tercakup berarti ada TC jalur normal dan minimal satu skenario negatif atau batas; Sebagian berarti hanya sebagian sub-fitur yang punya TC; Belum berarti tidak ada TC.

| Area scope | Test case | Cakupan | Catatan |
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

Ringkasan: 3 area tercakup, 4 sebagian, 3 belum dari 10 area.


## 3. Daftar test case
TC prioritas adalah seluruh TC positive (alur utama) ditambah NEG-01, NEG-02, NEG-06, dan EDG-05 (keamanan dan sesi), sehingga ada 10 TC prioritas dari 18.

| ID | Kategori | Area fungsi | Skenario | Hasil diharapkan | Prioritas |
|---|---|---|---|---|---|
| TC-WEB-POS-01 | Positive | Autentikasi & sesi | Login dengan kredensial benar (Mahasiswa/Dosen) | Sesi dibuat, masuk ke Dashboard User | Prioritas |
| TC-WEB-POS-02 | Positive | Pelaporan | Mengirim laporan kerusakan | Laporan tersimpan, status Pending | Prioritas |
| TC-WEB-POS-03 | Positive | Tracking | Tracking laporan | Status tampil sesuai* | Prioritas |
| TC-WEB-POS-04 | Positive | Admin | Admin verifikasi dan prioritas | Status/prioritas berubah* | Prioritas |
| TC-WEB-POS-05 | Positive | Admin | Admin menyelesaikan laporan | Status Selesai terlihat user* | Prioritas |
| TC-WEB-POS-06 | Positive | Autentikasi & sesi | Logout | Kembali ke halaman login* | Prioritas |
| TC-WEB-NEG-01 | Negative | Keamanan & akses | Akses URL admin tanpa login | Sistem memblokir dan redirect ke Login | Prioritas |
| TC-WEB-NEG-02 | Negative | Autentikasi & sesi | Login dengan kredensial salah | Tampil pesan "Login Gagal" | Prioritas |
| TC-WEB-NEG-03 | Negative | Pelaporan | Submit form dengan data kosong | Sistem menahan form, muncul peringatan | Reguler |
| TC-WEB-NEG-04 | Negative | Pelaporan | Upload file bukan JPG/PNG | Validasi menolak file selain JPG/PNG, kembali ke form | Reguler |
| TC-WEB-NEG-05 | Negative | Admin | Penolakan laporan tanpa keterangan | Admin harus mengisi keterangan penolakan | Reguler |
| TC-WEB-NEG-06 | Negative | Keamanan & akses | Uji kerentanan XSS | Script disimpan sebagai teks biasa | Prioritas |
| TC-WEB-EDG-01 | Boundary | Pelaporan | Deskripsi tepat 50 karakter (batas minimum) | Lolos validasi dan berhasil dikirim | Reguler |
| TC-WEB-EDG-02 | Boundary | Pelaporan | Deskripsi 49 karakter (di bawah batas) | Sistem menolak pengiriman, kembali ke form kosong | Reguler |
| TC-WEB-EDG-03 | Boundary | Pelaporan | Foto berukuran 2 MB (batas maksimum) | Upload sukses (respons < 5 detik) | Reguler |
| TC-WEB-EDG-04 | Boundary | Pelaporan | Foto berukuran 2,1 MB (melebihi batas) | Sistem menolak pengiriman, kembali ke form kosong | Reguler |
| TC-WEB-EDG-05 | Boundary | Autentikasi & sesi | Sesi 30 menit 1 detik | Sesi expired, kembali ke Landing Page | Prioritas |
| TC-WEB-EDG-06 | Boundary | Pelaporan | Judul 255 karakter (batas maksimum) | Data tersimpan, teks tidak terpotong | Reguler |


## 4. Traceability ke requirement
RTTM fitur Form Pelaporan Kerusakan (`02-test-case/RTTM_Form_Pelaporan_Kerusakan.docx`) memetakan requirement R-01 ke 8 test case: POS-02, NEG-03, EDG-01, EDG-02, NEG-04, EDG-03, EDG-04, EDG-06. Fitur lain belum dipetakan dan menjadi bagian kriteria selesai nomor 1.

## 5. Kriteria selesai
1. Setiap fitur prioritas punya Req ID dan terpetakan ke minimal satu test case (charter).
2. Seluruh test case black-box (18 TC baseline dan TC tambahan pada bagian 4.2) dieksekusi dengan bukti lengkap (target bukti 100%) (charter).
3. Defect Critical/High tidak ditutup sebelum lolos retest atau diberi rekomendasi tertulis (charter).
4. Checklist kesiapan implementasi terisi lengkap dengan bukti (charter).
5. Pass rate 100% untuk TC prioritas dan nol defect Critical/High terbuka.
6. Setiap parameter batas diuji pada dua sisi (n-1, n, n+1).

## 6. Bukti dan penamaan
Bukti dinamai `EV-xx_<nama-halaman>.<ekstensi>`, misalnya `EV-11_laporan.png`, disimpan di `03-evidence`, dan dicatat pada `evidence-index.md` dengan jenis, lokasi, tanggal, pemilik, dan test case yang dirujuk.
Satu bukti boleh dirujuk beberapa test case. Untuk TC negative dan boundary, bukti harus memperlihatkan input yang diuji dan hasilnya (pesan penolakan, nilai yang dimasukkan), bukan hanya halaman umum.

## 7. Manajemen defect
Severity: Critical (sistem tak dapat dipakai atau data hilang), High (fungsi utama gagal), Medium (menyimpang dari spesifikasi/bukti), Low (dokumentasi, observasi).
Status: Open, In progress, Retest, Closed. Setiap defect punya ID, severity, owner, status, bukti.


