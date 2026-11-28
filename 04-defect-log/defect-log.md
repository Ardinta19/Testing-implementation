# Defect Log SPKK

Defect fungsional (test case FAIL): **0**. Temuan non-fungsional: **6** (0 Critical, 0 High, 2 Medium, 4 Low), semuanya Open.

| ID | Temuan | Jenis | Severity | Owner | Status | Bukti | Test case |
|---|---|---|---|---|---|---|---|
| D-01 | Batas ukuran foto berbeda: SRS 5 MB, validasi aplikasi dan UAT 2 MB | Spesifikasi | Medium | Ardinata Saputra | Open | EV-01 (Batasan), EV-02 §4.6, EV-06, EV-07 | EDG-03, EDG-04 |
| D-02 | Bukti visual tidak tersedia untuk 4 dari 18 test case (POS-03 sampai POS-06) | Bukti pengujian | Medium | Septian Zaki Pratama | Open | EV-02 Lampiran A (EV-03 sampai EV-07) | POS-03 s.d. POS-06 |
| D-03 | Boundary hanya satu sisi: sesi diuji di 30m1s (tanpa 29m59s/30m), judul diuji di 255 (tanpa 256) | Desain test case | Low | Nursella Zakia Rahmah | Open | EV-06, EV-07 | EDG-05, EDG-06 |
| D-04 | Dokumentasi tidak konsisten: laporan menyebut Laravel 11/PHP 8.6, charter Laravel 13/PHP 8.4+; sesi kedaluwarsa ditulis "login kembali", lembar UAT mencatat Landing Page | Dokumentasi | Low | Muhammad Alparabi | Open | EV-01 (Platform), EV-02 §5 dan §4.3, EV-07 | EDG-05 |
| D-05 | Penolakan validasi (49 karakter, foto 2,1 MB) hanya tercatat "kembali ke form kosong": alasan penolakan tidak tercatat dan isian tidak dipertahankan | Usability (observasi) | Low | Ardinata Saputra | Open | EV-06, EV-07 | EDG-02, EDG-04 |
| D-06 | Kriteria "respons < 5 detik" tidak diukur; hasil hanya dicatat "cepat" | Pengukuran | Low | Septian Zaki Pratama | Open | EV-06 | EDG-03 |

## Dugaan akar penyebab dan tindakan korektif
| ID | Dugaan akar penyebab | Dasar bukti | Tindakan korektif |
|---|---|---|---|
| D-01 | Spesifikasi tidak dikendalikan satu baseline: SRS, validasi aplikasi, dan UAT berjalan sendiri-sendiri, sehingga angka 5 MB tidak ikut diperbarui saat 2 MB dipakai. | EV-01 Batasan; EV-02 §4.6 | Tetapkan satu nilai batas, catat di SRS dan RTTM, tautkan perubahan spesifikasi ke test case. |
| D-02 | Lampiran A disusun sebagai sampel representatif ("dipilih untuk mewakili"), bukan arsip bukti per TC; penamaan bukti belum mengikuti ID test case (risiko #7 charter). | EV-02 Lampiran A; EV-01 §G | Beri nama bukti sesuai ID TC dan simpan di 03-evidence; lengkapi POS-03 s.d. POS-06. |
| D-03 | Boundary UAT v0.1 dirancang pada nilai batas valid saja, tanpa pasangan nilai tepat di bawah dan di atas batas. | EDG-05, EDG-06 | Terapkan boundary value analysis dua sisi: n-1, n, n+1. |
| D-04 | Laporan UAT ditulis sebelum charter v0.2 yang menyesuaikan platform setelah kode dibaca; dokumen tidak disinkronkan antarversi. | EV-01 Kontrol Dokumen v0.2 | Cek composer.lock, seragamkan versi di semua dokumen, beri nomor versi. |
| D-05 | Lembar UAT mencatat "kembali ke form kosong" sebagai hasil yang diharapkan, sehingga perilaku itu dinilai benar; aspek usability bukan fokus UAT v0.1. | EV-06, EV-07 | Konfirmasi ke Developer apakah disengaja; uji pertahanan isian dan pesan alasan penolakan. |
| D-06 | Hasil yang diharapkan memuat ambang angka (< 5 detik) tetapi pencatatan aktual bersifat kualitatif tanpa alat ukur. | EV-06 | Ukur dengan alat browser (tab Network) atau stopwatch, catat nilai dan jumlah ulangan. |

Akar penyebab adalah dugaan berdasarkan bukti dokumen dan perlu dikonfirmasi Developer dan Reviewer.
