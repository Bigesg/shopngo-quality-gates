# Tugas 3B: Sprint 1 Review Report ShopNGo

**Catatan:** seluruh data Sprint 1 di laporan ini adalah data simulasi untuk keperluan tugas, bukan hasil pengukuran aplikasi yang berjalan.

| Item | Keterangan |
| --- | --- |
| Periode sprint | Senin 30 November sampai Jumat 11 Desember 2026 (10 hari kerja) |
| Sprint Review | Jumat, 11 Desember 2026 |
| Peserta | PO, PM-01, BE-01, BE-02, FE-01, FE-02, UX-01, QA-01 |
| Build | v0.1.0 (staging dan APK UAT internal) |
| Penyusun | PM-01, data metrik dari QA-01 |

## 1. Sprint Goal dan Ketercapaian

**Sprint goal:** pengguna bisa mendaftar, login, menjelajah katalog, dan menambahkan produk ke keranjang.

**Hasil: tercapai sebagian.** Registrasi, login, katalog, detail produk, filter kategori, dan add-to-cart lolos AC dan DoD. Fitur lupa password, pencarian, dan ubah jumlah di keranjang kembali ke backlog.

| Ringkasan | Hasil | Target | Status |
| --- | --- | --- | --- |
| Tiket lolos Acceptance Criteria | 10 dari 12 (83%) | - | - |
| Tiket Done (AC + DoD) | 9 dari 12 (75%) | ≥ 80% | Belum tercapai |
| Story point selesai (velocity) | 33 dari 42 SP (79%) | - | Baseline |
| Critical bug saat demo | 0 | 0 | Tercapai |
| Defect density | 1,5 per KLOC | ≤ 2,0 | Tercapai |
| Waktu muat katalog (p95) | 1,6 detik | < 2 detik | Tercapai |
| Crash-free sessions UAT | 99,4% | ≥ 99% | Tercapai |

## 2. Status Fungsionalitas (Acceptance Criteria)

| ID | User story / tugas | SP | AC | DoD | Status | Catatan |
| --- | --- | --- | --- | --- | --- | --- |
| SHOP-01 | Registrasi akun dengan email | 5 | Lulus | Lulus | Done | - |
| SHOP-02 | Login dan token JWT | 5 | Lulus | Lulus | Done | - |
| SHOP-03 | Lupa password via OTP email | 3 | Gagal | Gagal | Backlog | OTP tiba lebih dari 2 menit (AC: ≤ 60 detik), coverage 65%, belum ada di Swagger |
| SHOP-04 | Daftar katalog dengan pagination | 5 | Lulus | Lulus | Done | BUG-03 diperbaiki sebelum demo |
| SHOP-05 | Detail produk | 3 | Lulus | Lulus | Done | - |
| SHOP-06 | Pencarian produk dengan kata kunci | 3 | Lulus | Gagal | Backlog | Coverage 72%, p95 610 ms |
| SHOP-07 | Filter kategori | 3 | Lulus | Lulus | Done | - |
| SHOP-08 | Tambah produk ke keranjang | 5 | Lulus | Lulus | Done | Skenario UAT login + add-to-cart lulus |
| SHOP-09 | Lihat keranjang dan ubah jumlah | 3 | Gagal | Gagal | Backlog | Jumlah bisa melebihi stok (BUG-01), UAT gagal |
| SHOP-10 | Komponen dasar design system | 3 | Lulus | Lulus | Done | - |
| SHOP-11 | Pipeline CI (lint, test, SonarQube, gitleaks) | 2 | Lulus | Lulus | Done | - |
| SHOP-12 | Kontrak API awal di Swagger | 2 | Lulus | Lulus | Done | - |

Tim tidak mendemokan SHOP-03, SHOP-06, dan SHOP-09 di Sprint Review karena ketiganya belum memenuhi DoD. PO memprioritaskan SHOP-09 di urutan teratas backlog Sprint 2.

## 3. Tingkat Kepatuhan DoD

**9 dari 12 tiket (75%)** memenuhi seluruh butir DoD. Target Sprint 1 adalah 80%, jadi target ini **belum tercapai**.

| Butir DoD | Tiket lulus | Tiket gagal |
| --- | --- | --- |
| 1. Cross-Team Peer Review | 12/12 | - |
| 2. Static Code Analysis | 12/12 | - |
| 3. Unit test coverage ≥ 80% | 10/12 | SHOP-03 (65%), SHOP-06 (72%) |
| 4. Dokumentasi API | 11/12 | SHOP-03 |
| 5. UAT internal | 10/12 | SHOP-03, SHOP-09 |
| 6. Tanpa Reckless debt di branch utama | 12/12 | - |
| 7. gitleaks 0 temuan | 12/12 | - |
| 8. Latensi p95 < 500 ms | 11/12 | SHOP-06 (610 ms) |

### Hasil uji performa (k6, 100 concurrent users, staging, 9 Des 2026)

| Endpoint | p95 | Target | Status |
| --- | --- | --- | --- |
| `GET /api/v1/products` | 410 ms | < 500 ms | Lulus |
| `GET /api/v1/products/:id` | 230 ms | < 500 ms | Lulus |
| `POST /api/v1/auth/login` | 380 ms | < 500 ms | Lulus |
| `POST /api/v1/cart-items` | 450 ms | < 500 ms | Lulus |
| `GET /api/v1/products/search` | 610 ms | < 500 ms | Gagal |

## 4. Defect Density (Kepadatan Cacat)

QA-01 menghitung bug yang ditemukan setelah build v0.1.0 dirilis ke staging (saat UAT internal dan Sprint Review). Bug yang tertangkap saat code review dan CI tidak masuk hitungan.

| Tingkat | Jumlah | Sudah diperbaiki | Masih terbuka |
| --- | --- | --- | --- |
| Critical | 0 | 0 | 0 |
| High | 1 | 0 | 1 |
| Medium | 3 | 2 | 1 |
| Low | 5 | 2 | 3 |
| **Total** | **9** | **4** | **5** |

Ukuran kode Sprint 1 adalah 6,0 KLOC (API 2,6 KLOC, aplikasi Flutter 3,4 KLOC). **Defect density = 9 ÷ 6,0 = 1,5 defect per KLOC**, di bawah batas 2,0.

| ID | Deskripsi | Tingkat | Tiket | Status |
| --- | --- | --- | --- | --- |
| BUG-01 | Jumlah produk di keranjang bisa melebihi stok karena validasi hanya ada di aplikasi | High | SHOP-09 | Terbuka (Sprint 2) |
| BUG-02 | Gambar produk kosong tanpa placeholder saat koneksi lambat | Medium | SHOP-04 | Diperbaiki |
| BUG-03 | Pagination katalog mengulang item terakhir di halaman 2 | Medium | SHOP-04 | Diperbaiki |
| BUG-04 | Email OTP lupa password tiba lebih dari 2 menit | Medium | SHOP-03 | Terbuka (Sprint 2) |
| BUG-05 | Harga di detail produk tanpa pemisah ribuan | Low | SHOP-05 | Diperbaiki |
| BUG-06 | Badge jumlah keranjang baru berubah setelah layar di-refresh | Low | SHOP-08 | Terbuka |
| BUG-07 | Salah ketik label "Kategory" di filter | Low | SHOP-07 | Diperbaiki |
| BUG-08 | Keyboard menutupi tombol Daftar di layar kecil (5 inci) | Low | SHOP-01 | Terbuka |
| BUG-09 | Urutan kategori di filter tidak alfabetis | Low | SHOP-07 | Terbuka |

## 5. Technical Debt Log

Tim mengambil debt berikut secara sadar selama Sprint 1 agar demo katalog dan keranjang selesai tepat waktu. Klasifikasi tipe mengikuti Li et al. (2015) dan kuadran mengikuti Fowler.

| ID | Deskripsi | Tipe | Kuadran Fowler | Bunga (dampak jika dibiarkan) | Estimasi | Rencana |
| --- | --- | --- | --- | --- | --- | --- |
| TD-01 | Pencarian memakai query `ILIKE` tanpa index full-text | Code / Architecture | Prudent, Deliberate | p95 610 ms dan makin lambat saat produk bertambah | 8 jam | Sprint 2, *planned repay* |
| TD-02 | Coverage SHOP-03 (65%) dan SHOP-06 (72%) di bawah 80% | Test | Prudent, Deliberate | Regresi tidak terdeteksi saat refactor | 6 jam | Sprint 2, *planned repay* |
| TD-03 | Gambar produk dikirim ukuran asli tanpa resize dan CDN | Infrastructure | Prudent, Deliberate | Katalog lambat di 3G, boros kuota pengguna | 5 jam | Sprint 2, *planned repay* |
| TD-04 | Endpoint lupa password belum tercatat di Swagger | Documentation | Prudent, Deliberate | Frontend menebak format request | 1 jam | Sprint 2, *planned repay* |
| TD-05 | Validasi stok keranjang hanya di aplikasi, belum di server (masih di branch fitur, tidak di-merge) | Requirements / Code | Prudent, Inadvertent | Pesanan melebihi stok (BUG-01) | 4 jam | Sprint 2, *planned repay* |
| TD-06 | Belum ada refresh token; access token berlaku 24 jam | Security | Prudent, Deliberate | Token curian berlaku lama | 6 jam | Sprint 3, *open debt* (sebelum integrasi e-wallet produksi) |

Total debt: **30 jam**. Sprint 2 melunasi TD-01 sampai TD-05 (24 jam), masih di bawah batas 15% kapasitas developer (sekitar 38 jam per sprint). Semua debt tercatat sebagai issue berlabel `tech-debt` di backlog.

## 6. Masukan Stakeholder

| Sumber | Masukan | Keputusan backlog | Prioritas |
| --- | --- | --- | --- |
| PO | Ingin melihat pembayaran e-wallet (sandbox) di Sprint 2 Review | Integrasi sandbox e-wallet tetap di Sprint 2 sesuai rencana | Tinggi |
| PO | Stok tidak boleh bisa dilewati saat checkout | SHOP-09 + TD-05 di urutan teratas Sprint 2 | Tinggi |
| Perwakilan pengguna | Gambar katalog lama muncul di jaringan lambat | TD-03 masuk Sprint 2 | Sedang |
| Perwakilan pengguna | Butuh filter harga dan urutan termurah | Story baru SHOP-13, kandidat Sprint 3 | Sedang |
| UX-01 (dari sesi UAT) | 3 dari 5 penguji mencari tombol keranjang di pojok kanan atas | Revisi posisi ikon keranjang di design system Sprint 2 | Rendah |

## 7. Metrik Proses Review

| Metrik | Hasil Sprint 1 | Target | Status |
| --- | --- | --- | --- |
| Jumlah PR di-merge | 31 | - | - |
| Rata-rata ukuran PR | 185 baris | ≤ 400 | Tercapai |
| PR melebihi 400 baris | 2 (dipecah sebelum merge) | 0 | Perlu perbaikan |
| Rata-rata waktu sampai review pertama | 6,5 jam kerja | ≤ 8 jam | Tercapai |
| PR tanpa approve lintas kelompok | 0 | 0 | Tercapai |

## 8. Keputusan Go/No-Go dan Rencana Sprint 2

**Keputusan PM-01: Go** untuk build v0.1.0 sebagai baseline UAT internal. **No-Go** untuk rilis ke pengguna umum, sesuai rencana karena fitur pembayaran belum ada.

| No | Aksi Sprint 2 (14-25 Des 2026) | PIC | Ukuran selesai |
| --- | --- | --- | --- |
| 1 | Validasi stok di server dan perbaiki BUG-01 (SHOP-09, TD-05) | BE-02 | UAT keranjang lulus |
| 2 | Index full-text untuk pencarian (TD-01) | BE-01 | p95 search < 500 ms |
| 3 | Naikkan coverage SHOP-03 dan SHOP-06 (TD-02) | QA-01, BE-01 | Coverage ≥ 80% |
| 4 | Ganti layanan email OTP dan catat endpoint di Swagger (BUG-04, TD-04) | BE-02 | OTP tiba ≤ 60 detik |
| 5 | Resize gambar dan CDN (TD-03) | BE-01, FE-01 | Katalog p95 < 1,5 detik di 3G |
| 6 | Tambah aturan CI: PR > 400 baris otomatis diberi label `too-large` | QA-01 | Label muncul otomatis |
