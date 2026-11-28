# Test Plan SPKK (v0.2)

Disusun dari Project Charter v0.2 (`Project-Charter-v0.2.docx`). Target bertanda *(usulan)* belum ditetapkan di charter dan perlu disetujui Koordinator.

## 1. Tujuan
Menilai apakah SPKK bekerja sesuai harapan, baik saat dipakai dengan benar maupun saat menerima input atau akses yang tidak semestinya, dan apakah logika kodenya cukup teruji.

## 2. Objek uji
SPKK berbasis web dengan hak akses user (mahasiswa, dosen/staf) dan admin. Versi build: dicatat pada setiap eksekusi (belum tercatat pada UAT v0.1).

## 3. Strategi dan level uji
| Level | Teknik | Alat |
|---|---|---|
| Black-box / UAT | Positive, negative, boundary (dua sisi: n-1, n, n+1) | Browser (Chrome, Firefox, Edge, Brave), Postman |
| Sistem end-to-end | Rangkaian pelaporan sampai status Selesai | Browser |
| Keamanan dasar | Akses tanpa login, lintas peran, kredensial salah, XSS, upload tidak valid | Browser, Postman |
| White box | Unit/feature test, basis path testing, coverage, review statis | PHPUnit, PCOV atau Xdebug |

## 4. Scope
**In scope:** registrasi, login/logout/sesi; dashboard user dan form laporan; upload foto; tracking, riwayat, detail; dashboard admin (statistik, pencarian, filter, arsip, status, prioritas, catatan, foto); ulasan dan rating; hak akses guest/user/admin; keamanan dasar; usability, responsif, kompatibilitas browser; white box AuthController, ReportController, model Report, User, Feedback; checklist kesiapan implementasi.
**Out of scope:** penetration test menyeluruh, load/stress, pengembangan fitur dan perbaikan kode, perubahan SRS, uji perangkat fisik, kondisi operasional jangka panjang.

## 5. Peran
| Peran | Aktivitas utama |
|---|---|
| Koordinator (Mu’ammar Rafi) | Memantau progres sistem, memutuskan prioritas, menyetujui versi final |
| Tester (Septian Zaki Pratama) | Eksekusi black-box, mencatat hasil aktual dan bukti |
| Test Planner/QA (Nursella Zakia Rahmah) | Test plan, test case, RTTM, rancangan white box |
| Developer (Ardinata Saputra) | Lingkungan uji, skrip white box, menelusuri penyebab defect |
| Reviewer (Zestia Ramadani) | Meninjau test case dan hasil, memverifikasi retest |
| Documentation (M. Alparabi, Mufniral) | Dokumentasi, versi dokumen, defect log, tautan bukti |

## 6. Kriteria mulai
Charter disetujui; lingkungan uji dan akun admin uji siap; test case ditinjau Reviewer; versi build dicatat.

## 7. Kriteria selesai
1. Setiap fitur prioritas punya Req ID dan terpetakan ke minimal satu test case (charter).
2. Seluruh test case black-box dieksekusi dengan bukti lengkap (target bukti 100%) (charter).
3. White box mencakup semua method AuthController dan ReportController; target coverage ditetapkan setelah pengukuran awal (charter).
4. Defect Critical/High tidak ditutup sebelum lolos retest atau diberi rekomendasi tertulis (charter).
5. Checklist kesiapan implementasi terisi lengkap dengan bukti (charter).
6. Pass rate 100% untuk TC prioritas dan nol defect Critical/High terbuka.

## 8. Bukti dan penamaan
Bukti dinamai `EV-xx_<jenis>_<ID-test-case>.<ekstensi>`, disimpan di `03-evidence`, dan dicatat pada `evidence-index.md` dengan jenis, lokasi, tanggal, pemilik.

## 9. Manajemen defect
Severity: Critical (sistem tak dapat dipakai atau data hilang), High (fungsi utama gagal), Medium (menyimpang dari spesifikasi/bukti), Low (dokumentasi, observasi).
Status: Open, In progress, Retest, Closed. Setiap defect punya ID, severity, owner, status, bukti.

## 10. Jadwal
Mengikuti materi dosen secara bertahap, tanpa tanggal tetap (charter §D).

## 11. Risiko
Perilaku sistem berbeda dari dokumen lama; akses lintas peran belum tentu berjalan; skema database tidak sinkron dengan fitur; lingkungan uji tidak seragam; materi datang bertahap; keterwakilan penguji admin terbatas; bukti tidak tertaut ke test case (charter §G).
