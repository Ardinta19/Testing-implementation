# Refleksi Kelompok (Start, Stop, Continue)

## Start
1. Menguji boundary dua sisi (n-1, n, n+1) untuk setiap parameter (D-03).
2. Menamai bukti sesuai ID test case dan menyimpannya per TC (D-02).
3. Mencatat versi build, tanggal eksekusi, dan penguji pada setiap eksekusi.
4. Mengukur kriteria kinerja dengan angka, bukan kata "cepat" (D-06).
5. Menetapkan target numerik di test plan sebelum eksekusi.
6. Menguji akses lintas peran sejak awal (risiko #2 charter).

## Stop
1. Menandai PASS tanpa bukti yang tertaut ke test case (D-02).
2. Memakai sampel bukti sebagai wakil seluruh TC.
3. Membiarkan angka spesifikasi berbeda antardokumen (D-01, D-04).
4. Menganggap hasil UAT lama sebagai final tanpa verifikasi ulang.

## Continue
1. Memetakan TC ke kategori positive, negative, dan boundary (6/6/6 seimbang).
2. Mencatat keterbatasan pengujian apa adanya (EV-02 §10).
3. Mengikuti batas aktual sistem (2 MB) sebagai acuan uji.
4. Meminta Reviewer dan client menyetujui skenario admin.
5. Menyusun RTTM agar requirement dapat ditelusuri ke test case dan bukti.

## Rekomendasi berprioritas
| No | Prio | Rekomendasi | Pemilik | Target terukur | Terkait |
|---|---|---|---|---|---|
| 1 | P1 | Eksekusi ulang 18 TC baseline terhadap build aktual; catat versi build, tanggal, dan penguji | Septian Zaki Pratama; verifikasi Zestia Ramadani | 18/18 TC dieksekusi ulang dengan tanggal dan versi tercatat sebelum pilot | D-02, risiko #1 charter |
| 2 | P1 | Seragamkan batas ukuran foto menjadi satu nilai pada SRS, validasi aplikasi, dan UAT | Ardinata Saputra (konfirmasi client); Muhammad Alparabi (dokumen) | 3 dari 3 sumber menyebut nilai yang sama; 0 selisih tersisa | D-01 |
| 3 | P1 | Rancang dan uji registrasi, ulasan/rating, serta akses lintas peran | Nursella Zakia Rahmah (rancang); Septian Zaki Pratama (eksekusi) | Minimal 1 TC positif dan 1 negatif per area; area ber-TC naik dari 7/10 ke 10/10 | §2.2 |
| 4 | P1 | Isi 9 item checklist konfigurasi, basis data, penyimpanan, dan lingkungan dengan bukti | Ardinata Saputra | 19/19 item checklist terverifikasi dengan bukti | §3.3 |
| 5 | P2 | Lengkapi bukti visual POS-03 s.d. POS-06 dan standarkan penamaan bukti per ID TC | Septian Zaki Pratama; Mufniral | 18/18 TC (100%) memiliki bukti tertaut di 03-evidence | D-02 |
| 6 | P2 | Tambah TC boundary sisi lain: sesi 29m59s dan 30m00s, judul 256 karakter | Nursella Zakia Rahmah | Minimal 3 TC boundary baru; setiap parameter diuji dua sisi | D-03 |
| 7 | P2 | Eksekusi white box pada AuthController dan ReportController serta ukur coverage | Ardinata Saputra; Nursella Zakia Rahmah | Semua method kedua controller punya minimal 1 kasus uji; angka coverage dicatat | Kriteria charter §B.d |
| 8 | P3 | Ukur waktu respons upload 2 MB dengan angka | Septian Zaki Pratama | Minimal 3 pengulangan; nilai tercatat dan dibandingkan dengan 5 detik | D-06 |
| 9 | P3 | Evaluasi pertahanan isian dan pesan alasan saat validasi gagal | Ardinata Saputra | Isian judul dan deskripsi tetap terisi; pesan alasan tampil pada 2 dari 2 skenario penolakan | D-05 |
| 10 | P3 | Sinkronkan dokumentasi platform dan alur sesi kedaluwarsa | Muhammad Alparabi | 0 inkonsistensi antar dokumen pada tinjauan Reviewer | D-04 |
