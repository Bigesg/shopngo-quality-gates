# Panduan Kontribusi dan Definition of Done ShopNGo

Seluruh 7 anggota tim menyepakati DoD ini secara aklamasi pada Sprint Planning 1, Senin 30 November 2026. Sebuah tiket berstatus **Done** hanya jika semua butir DoD dan semua Acceptance Criteria tiket itu terpenuhi. Tiket yang gagal tidak ikut demo Sprint Review dan kembali ke Product Backlog.

## 1. Definition of Done

| No | Kriteria | Ukuran lulus | Bukti |
| --- | --- | --- | --- |
| 1 | Cross-Team Peer Review | Minimal 1 *Approve* dari Primary Reviewer kelompok lain, 0 komentar `[blocker]` terbuka | Status PR di GitHub |
| 2 | Static Code Analysis | SonarQube Quality Gate *Passed*: 0 bug dan 0 vulnerability berstatus Blocker/Critical. Linter 0 error. | Laporan SonarQube di PR |
| 3 | Unit test | Semua test lulus, coverage kode baru ≥ 80% | Laporan coverage CI (lcov) |
| 4 | Dokumentasi | Endpoint baru atau berubah tercatat di Swagger (`openapi.yaml`) dan koleksi Postman. Wiki teknis diperbarui jika ada perubahan arsitektur. | Diff `openapi.yaml`, halaman Wiki |
| 5 | UAT internal | Skenario utama story berjalan tanpa crash di build staging, minimal skenario login dan add-to-cart | Lembar UAT internal QA-01 |
| 6 | Technical debt | Tidak ada debt kategori *Reckless* di `develop` atau `main`. Debt *Prudent* tercatat di Technical Debt Log beserta estimasi pelunasan. | Issue berlabel `tech-debt` |
| 7 | Keamanan | gitleaks 0 temuan, tidak ada kredensial atau API key hardcoded | Log job gitleaks |
| 8 | Performa | Endpoint baru: latensi p95 < 500 ms pada 100 concurrent users (k6, staging) | Laporan k6 |

### Checklist untuk deskripsi PR

- [ ] Kode lolos Cross-Team Peer Review (min. 1 Approve dari kelompok lain)
- [ ] Lolos Static Code Analysis (SonarQube/Linter) tanpa error kritikal atau security vulnerability
- [ ] Unit test dieksekusi dengan minimal 80% code coverage
- [ ] Dokumentasi API (Swagger/Postman) diperbarui sesuai endpoint terbaru
- [ ] Lolos UAT internal (skenario login dan add-to-cart berjalan tanpa crash)
- [ ] Tidak ada Technical Debt kategori Reckless yang ditinggalkan di branch utama
- [ ] gitleaks 0 temuan (tidak ada kredensial hardcoded)
- [ ] Latensi p95 endpoint baru < 500 ms pada 100 concurrent users

## 2. Beda DoD dan Acceptance Criteria

| Aspek | Definition of Done | Acceptance Criteria |
| --- | --- | --- |
| Jenis kualitas | Intrinsik (standar rekayasa) | Ekstrinsik (nilai bisnis bagi pengguna) |
| Berlaku untuk | Semua item Product Backlog | Satu user story |
| Pemilik | Developer / Scrum Team | Product Owner |
| Contoh ShopNGo | Coverage ≥ 80%, lolos SonarQube | Pengguna bisa menambah produk ke keranjang dari halaman detail produk |

## 3. Alur Kerja Git (GitFlow)

| Branch | Fungsi | Aturan |
| --- | --- | --- |
| `main` | Kode rilis | Hanya menerima merge dari `release/*` dan `hotfix/*`. BE-01 yang merilis. |
| `develop` | Integrasi harian | Hanya menerima PR yang lolos DoD. Push langsung diblokir. |
| `feature/SHOP-xx-deskripsi` | Pengerjaan satu tiket | Dibuat dari `develop`, dihapus setelah merge |
| `release/vX.Y.Z` | Persiapan rilis akhir sprint | Hanya perbaikan bug, tanpa fitur baru |
| `hotfix/deskripsi` | Perbaikan darurat di produksi | Dibuat dari `main`, di-merge ke `main` dan `develop` |

Pesan commit memakai Conventional Commits, contoh: `feat(cart): validasi stok di server` atau `fix(catalog): pagination mengulang item`.

## 4. Standar Penulisan Kode

| Elemen | Format | Contoh |
| --- | --- | --- |
| Variabel dan fungsi (Dart, JavaScript) | camelCase | `totalHarga`, `getProductById()` |
| Class dan widget | PascalCase | `ProductCard`, `CartRepository` |
| Konstanta | UPPER_SNAKE_CASE | `MAX_CART_ITEMS` |
| Tabel dan kolom database (PostgreSQL) | snake_case, nama tabel jamak | `products`, `cart_items.product_id` |
| Kolom wajib setiap tabel | UUID dan timestamp | `id`, `created_at`, `updated_at` |
| Endpoint REST | kebab-case, berversi | `/api/v1/cart-items` |
| File Dart | snake_case | `product_card.dart` |

## 5. Mengubah DoD

Anggota mengusulkan perubahan DoD lewat PR ke file ini. Tim membahasnya di Sprint Retrospective, dan perubahan berlaku jika semua anggota setuju. Perubahan berlaku mulai sprint berikutnya, tidak di tengah sprint.

### Persetujuan tim

| Anggota | Peran | Kelompok | Persetujuan |
| --- | --- | --- | --- |
| PM-01 | Project Manager & Tech Lead | Moderator | Setuju, 30 Nov 2026 |
| BE-01 | Backend Developer | A | Setuju, 30 Nov 2026 |
| FE-01 | Frontend Developer | A | Setuju, 30 Nov 2026 |
| UX-01 | UI/UX Designer | A | Setuju, 30 Nov 2026 |
| BE-02 | Backend Developer | B | Setuju, 30 Nov 2026 |
| FE-02 | Frontend Developer | B | Setuju, 30 Nov 2026 |
| QA-01 | QA Engineer | B | Setuju, 30 Nov 2026 |
