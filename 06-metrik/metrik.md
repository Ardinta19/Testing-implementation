# Metrik Kualitas SPKK (ISO/IEC 25010 dan 25040)

| Karakteristik | Metrik | Hasil | Target | Status | Bukti |
|---|---|---|---|---|---|
| Functional suitability: correctness | Persentase TC berstatus PASS | 18/18 = 100% | 100% | Terpenuhi (pada cakupan yang diuji) | EV-02 §6; EV-03 s.d. EV-07 |
| Functional suitability: completeness | Area scope black-box dengan minimal 1 TC | 7/10 = 70% (3 tercakup, 4 sebagian) | 100% | Belum terpenuhi | §2.2; EV-01 §C |
| Security: confidentiality dan authenticity | Sub-item keamanan dasar charter yang diuji; hasil uji | 4/5 sub-item diuji; 4/4 yang diuji lolos | 5/5 sub-item | Sebagian | NEG-01, NEG-02, NEG-04, NEG-06 |
| Reliability: fault tolerance | Input tidak valid ditangani tanpa kegagalan sistem | 5/5 (NEG-03, NEG-04, NEG-05, EDG-02, EDG-04) | 100% | Terpenuhi (pada skenario diuji) | EV-04 s.d. EV-07 |
| Reliability: availability dan maturity | Data uptime atau uji beban | Tidak ada (load/stress di luar scope) | Tidak ditetapkan | Belum dapat dinilai | EV-01 Out of Scope |
| Performance efficiency: time behaviour | Waktu respons upload foto 2 MB | Tidak terukur; dicatat "cepat" | < 5 detik | Belum dapat dinilai | EDG-03; D-06 |
| Usability | Jumlah TC usability dan responsif | 0 TC | Minimal 1 set TC | Belum dapat dinilai | EV-01 §C |
| Compatibility | Hasil uji per browser | Tidak terdokumentasi (charter: 4 browser) | Hasil per browser | Belum dapat dinilai | EV-01 §C |
| Maintainability | Cakupan white box (statement dan branch) | Tidak ada data | Ditetapkan di test plan setelah pengukuran awal | Belum dapat dinilai | EV-01 §B, §D |
| Kualitas proses (25040): bukti | TC dengan bukti visual tertaut | 14/18 = 77,8% | 100% (kriteria charter) | Belum terpenuhi | D-02; EV-03 s.d. EV-07 |
| Kualitas proses (25040): traceability | Requirement terpetakan ke TC | 6/6 = 100% untuk Form Pelaporan; fitur lain belum | Semua fitur prioritas | Sebagian | EV-08; EV-01 §B.d |
| Defect | Defect Critical atau High yang terbuka | 0 | 0 | Terpenuhi | Lampiran B |

Target mengikuti Project Charter bila ada; selain itu usulan dan ditetapkan di `01-test-plan`.

## Ringkasan
- Terpenuhi: 3, Sebagian: 2, Belum terpenuhi: 2, Belum dapat dinilai: 5 (dari 12 metrik).
- Pass rate: 18/18 (100%). Kategori: Positive 6/6, Negative 6/6, Boundary 6/6.
- Area fungsi: Pelaporan 8 (44,4%), Autentikasi dan sesi 4 (22,2%), Admin 3 (16,7%), Keamanan dan akses 2 (11,1%), Tracking 1 (5,6%).
- Go-live checklist: 10 dari 19 item terverifikasi (52,6%).

## Go-live checklist
| No | Kelompok | Item | Status | Bukti |
|---|---|---|---|---|
| 1 | Fungsional | Login dan logout berfungsi | Terverifikasi | POS-01, POS-06 |
| 2 | Fungsional | Pengiriman laporan dan penyimpanan status Pending | Terverifikasi | POS-02 |
| 3 | Fungsional | Validasi form kosong dan batas deskripsi | Terverifikasi | NEG-03, EDG-01, EDG-02 |
| 4 | Fungsional | Validasi format dan ukuran foto | Terverifikasi | NEG-04, EDG-03, EDG-04 |
| 5 | Fungsional | Pelacakan status oleh pengguna | Terverifikasi | POS-03 |
| 6 | Fungsional | Admin: verifikasi, prioritas, status Selesai | Terverifikasi | POS-04, POS-05 |
| 7 | Fungsional | Penolakan laporan mewajibkan keterangan | Terverifikasi | NEG-05 |
| 8 | Keamanan | Akses halaman admin tanpa login diblokir | Terverifikasi | NEG-01 |
| 9 | Keamanan | Input XSS disimpan sebagai teks biasa | Terverifikasi | NEG-06 |
| 10 | Keamanan | Sesi kedaluwarsa memaksa login ulang | Terverifikasi | EDG-05 |
| 11 | Konfigurasi | Pengaturan aplikasi produksi (mode debug nonaktif, kunci aplikasi, variabel lingkungan) | Belum diverifikasi | Tidak ada bukti |
| 12 | Basis data | Migrasi dan skema produksi sinkron dengan fitur (termasuk status ditolak), akun admin awal | Belum diverifikasi | Risiko #3 charter |
| 13 | Penyimpanan file | Izin tulis, tautan storage, dan kapasitas penyimpanan foto di produksi | Belum diverifikasi | Upload hanya diuji di lingkungan uji (EDG-03) |
| 14 | Lingkungan | Versi PHP dan dependensi sesuai composer.lock | Belum diverifikasi | Versi tidak konsisten (D-04) |
| 15 | Data | Backup dan pemulihan basis data serta file foto | Belum diverifikasi | Tidak ada bukti |
| 16 | Fungsional | Registrasi akun | Belum diverifikasi | Tidak ada test case |
| 17 | Fungsional | Ulasan dan rating pelapor | Belum diverifikasi | Tidak ada test case |
| 18 | Keamanan | Akses lintas peran (user ke admin, admin ke user) | Belum diverifikasi | Tidak ada test case |
| 19 | Kompatibilitas | Tampilan responsif dan kompatibilitas browser | Belum diverifikasi | Tidak ada hasil per browser |
