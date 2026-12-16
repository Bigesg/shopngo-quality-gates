# Tugas 3A: Quality Plan ShopNGo (Target Semester)

| Item | Keterangan |
| --- | --- |
| Proyek | ShopNGo, aplikasi e-commerce mobile dengan integrasi e-wallet |
| Periode | 16 minggu (8 sprint × 2 minggu), mulai 30 November 2026 |
| Teknologi | Flutter (mobile), Node.js + Express (API), PostgreSQL, GitHub Actions |
| Versi dokumen | 1.0, disusun PM-01 pada Sprint Planning 1 |
| Format | Quality Management Plan ringkas (ASQ) |

## 1. Objektif Kualitas Terukur

Tim mengacu pada ISO/IEC 25010 dan memilih empat karakteristik yang paling berpengaruh bagi aplikasi belanja: *functional suitability*, *performance efficiency*, *security*, dan *usability*.

| ID | Objektif | Karakteristik ISO 25010 | Target | Cara ukur |
| --- | --- | --- | --- | --- |
| Q1 | Demo akhir sprint bebas bug kritis | Functional suitability | 0 Critical bug saat demo | Bug tracker GitHub Issues |
| Q2 | Halaman katalog cepat dimuat | Performance efficiency | < 2 detik (p95), Android kelas menengah, 4G | Firebase Performance |
| Q3 | API responsif saat ramai | Performance efficiency | p95 < 500 ms pada 100 concurrent users | k6 di staging |
| Q4 | Logika inti teruji | Maintainability | Coverage ≥ 80% per modul | lcov di CI |
| Q5 | Cacat setelah rilis rendah | Functional suitability | ≤ 2 defect per KLOC per sprint | Issues label `bug` / KLOC |
| Q6 | Tiket benar-benar selesai | Semua | ≥ 90% tiket memenuhi DoD (akhir semester) | Papan Sprint |
| Q7 | Data pengguna aman | Security | 0 vulnerability High/Critical, 0 kredensial hardcoded | SonarQube, gitleaks |
| Q8 | Aplikasi stabil | Reliability | Crash-free sessions ≥ 99,5% | Firebase Crashlytics |
| Q9 | Mudah dipakai | Usability | Tingkat sukses tugas UAT ≥ 90% | Lembar UAT |

### Target bertahap per sprint

Tim menaikkan target secara bertahap agar Sprint 1 menjadi baseline yang realistis.

| Metrik | Sprint 1-2 | Sprint 3-4 | Sprint 5-6 | Sprint 7-8 |
| --- | --- | --- | --- | --- |
| Kepatuhan DoD | ≥ 80% | ≥ 85% | ≥ 90% | ≥ 95% |
| Unit test coverage | ≥ 80% | ≥ 80% | ≥ 85% | ≥ 85% |
| Defect density (per KLOC) | ≤ 2,0 | ≤ 1,5 | ≤ 1,0 | ≤ 1,0 |
| Crash-free sessions | ≥ 99% | ≥ 99% | ≥ 99,5% | ≥ 99,5% |
| Rasio technical debt (SonarQube) | ≤ 5% | ≤ 5% | ≤ 4% | ≤ 3% |

## 2. Standar, Prosedur, dan Regulasi

### Standar dan prosedur engineering

- Strategi branch GitFlow (`main`, `develop`, `feature/*`, `release/*`, `hotfix/*`). Detail ada di CONTRIBUTING.md.
- Penamaan: camelCase untuk variabel dan fungsi, PascalCase untuk class, snake_case untuk tabel dan kolom database.
- Database: PostgreSQL dengan migrasi berversi. Setiap tabel punya `id` (UUID), `created_at`, dan `updated_at`. Tim tidak mengubah skema tanpa file migrasi.
- API: REST JSON dengan prefix `/api/v1`, format error seragam `{ code, message, details }`, dan kontrak di `openapi.yaml`.
- Commit memakai Conventional Commits. PR maksimal 400 baris.
- Secrets disimpan di GitHub Actions Secrets dan file `.env` yang tidak masuk repositori.

### Standar industri dan regulasi

| Standar / Regulasi | Dampak bagi ShopNGo |
| --- | --- |
| ISO/IEC 25010 | Dasar objektif kualitas Q1 sampai Q9 |
| OWASP MASVS dan OWASP API Security Top 10 | Checklist keamanan mobile dan API saat audit Sprint 4 dan Sprint 8 |
| UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi | Persetujuan pengguna saat registrasi, enkripsi data pribadi, fitur hapus akun |
| Ketentuan penyedia e-wallet (sandbox dan produksi) | ShopNGo tidak menyimpan data kartu atau PIN. Pembayaran diproses oleh penyedia e-wallet. |
| Kebijakan Google Play | Kebijakan privasi, izin aplikasi minimal, target API level terbaru |

## 3. Aktivitas QA/QC dan Urutannya

Alur kualitas setiap tiket: **Coding → Unit Test → Peer Review → CI → System Test → UAT → Rilis**.

| Tahap | Aktivitas | Jenis | Penanggung jawab | Jadwal | Kriteria lanjut |
| --- | --- | --- | --- | --- | --- |
| Coding | Menulis kode dan unit test | QC | Developer | Setiap tiket | Test lulus lokal |
| Peer review | Review silang antar kelompok | QC | Primary + Secondary Reviewer | Setiap sore 16.00-17.00 | 1 Approve lintas kelompok |
| CI | Lint, unit test, coverage, SonarQube, gitleaks | QC | GitHub Actions, dipantau QA-01 | Setiap commit dan PR | Semua job hijau |
| System test | Regresi otomatis (API + integration test Flutter), uji beban k6 | QC | QA-01 | Setiap malam 22.00 di staging; k6 hari ke-8 sprint | 0 Critical, p95 < 500 ms |
| UAT | Uji skenario bisnis oleh PO dan perwakilan pengguna | QC | PO, dipandu QA-01 | Hari ke-9 sprint | Sukses tugas ≥ 90% |
| Rilis | Keputusan Go/No-Go, merge `release/*` ke `main` | QC | PM-01 memutuskan, BE-01 merilis | Hari ke-10 sprint | Semua objektif sprint tercapai |
| Audit proses | Cek kepatuhan PR dan DoD | QA | PM-01 + QA-01 | Setiap Jumat | Temuan ditindaklanjuti |
| Retrospektif | Evaluasi proses dan perbaikan DoD | QA | Seluruh tim | Akhir sprint | Maks. 3 aksi perbaikan |

## 4. Matriks Tanggung Jawab (RACI)

R = Responsible (mengerjakan), A = Accountable (penanggung jawab akhir), C = Consulted (dimintai pendapat), I = Informed (diberi tahu). PO adalah Product Owner dari pihak klien.

| Aktivitas | PO | PM-01 | BE-01 | BE-02 | FE-01 | FE-02 | UX-01 | QA-01 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Menyusun Quality Plan | C | A/R | C | C | C | C | C | R |
| Menyepakati DoD | I | A | R | R | R | R | R | R |
| Menulis kode dan unit test | - | I | R | R | R | R | C | C |
| Code review lintas kelompok | - | A | R | R | R | R | R | R |
| Merge ke `develop` | - | A | R | R | R | R | - | R |
| Memelihara pipeline CI | - | A | C | R | - | - | - | R |
| Mengeksekusi system test | - | I | C | C | C | C | - | A/R |
| Mengeksekusi UAT | A/R | I | I | I | I | I | C | R |
| Keputusan Go/No-Go rilis | C | A/R | I | I | I | I | I | C |
| Merilis kode ke `main` dan produksi | I | A | R | C | I | I | - | C |
| Memegang kunci server dan secrets produksi | - | A | R | C | - | - | - | - |
| Audit proses mingguan | I | A | C | C | C | C | C | R |
| Menyusun Sprint Review Report | I | A/R | C | C | C | C | C | R |

BE-01 memegang kunci server dan secrets produksi. BE-02 menjadi cadangan dengan akses darurat yang tercatat di log audit. Developer lain tidak punya akses langsung ke server produksi.

## 5. Alokasi Sumber Daya QA

| Sumber daya | Alokasi |
| --- | --- |
| QA-01 | Penuh untuk strategi uji, otomasi, dan UAT; naik dari 20 ke 32 jam per minggu sesuai rencana kapasitas |
| Developer (4 orang) | Sekitar 20% waktu sprint untuk unit test dan review |
| PM-01 | 4 jam per minggu untuk audit proses dan metrik kualitas |
| Tools | GitHub Actions, SonarQube (SonarCloud), gitleaks, k6, Postman, Firebase Crashlytics dan Performance |
| Pelunasan technical debt | Maks. 15% kapasitas developer per sprint |

## 6. Program Audit

| Waktu | Jenis audit | Auditor | Yang diperiksa |
| --- | --- | --- | --- |
| Setiap Jumat | Audit proses | PM-01 + QA-01 | Sampel 5 PR: ukuran, approve lintas kelompok, waktu review, checklist DoD |
| Akhir sprint | Audit DoD | QA-01 | Semua tiket berstatus Done dicocokkan dengan bukti DoD |
| Sprint 4 (minggu 8) | Audit tengah semester | PM-01 + reviewer kelompok lain | Objektif Q1 sampai Q9, checklist OWASP MASVS, kepatuhan UU PDP |
| Sprint 8 (minggu 16) | Audit akhir | PM-01 + QA-01 + PO | Kesiapan rilis Google Play dan pencapaian target semester |

## 7. Metode Pengukuran (KPI)

| KPI | Rumus | Target | Frekuensi |
| --- | --- | --- | --- |
| Defect density | Jumlah defect setelah rilis sprint ÷ KLOC | ≤ 2 per KLOC | Per sprint |
| Kepatuhan DoD | Tiket memenuhi DoD ÷ total tiket sprint × 100% | ≥ 80% naik ke 95% | Per sprint |
| Unit test coverage | Baris yang dieksekusi test ÷ total baris × 100% | ≥ 80% | Setiap PR |
| Escaped defect | Bug ditemukan saat UAT atau produksi ÷ total bug × 100% | ≤ 20% | Per sprint |
| Latensi API p95 | Persentil ke-95 waktu respons pada 100 VU | < 500 ms | Per sprint |
| Waktu review | Rata-rata jam dari PR dibuka sampai review pertama | ≤ 8 jam kerja | Mingguan |
| Rasio technical debt | Estimasi waktu perbaikan ÷ estimasi waktu pembuatan (SonarQube) | ≤ 5% | Per sprint |

## 8. Penanganan Target yang Tidak Tercapai

1. QA-01 mencatat metrik yang meleset di Sprint Review Report.
2. Tim mencari akar masalah di retrospektif dan menetapkan maksimal 3 aksi perbaikan.
3. Jika metrik yang sama meleset 2 sprint berturut-turut, PM-01 menaikkan alokasi pelunasan debt atau mengurangi komitmen story di sprint berikutnya, lalu melapor ke PO.
