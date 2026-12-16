## Tiket
SHOP-xx

## Perubahan dan alasannya
<!-- Konteks singkat: apa yang berubah dan kenapa -->

## Cara menguji
1.

## Bagian yang perlu perhatian reviewer
<!-- Author wajib menganotasi kode kompleks lewat komentar PR -->

## Reviewer
- Primary Reviewer (kelompok lain):
- Secondary Reviewer / QA:

## Checklist Definition of Done
- [ ] Kode lolos Cross-Team Peer Review (min. 1 Approve dari kelompok lain)
- [ ] Lolos Static Code Analysis (SonarQube/Linter) tanpa error kritikal atau security vulnerability
- [ ] Unit test dieksekusi dengan minimal 80% code coverage
- [ ] Dokumentasi API (Swagger/Postman) diperbarui sesuai endpoint terbaru
- [ ] Lolos UAT internal (skenario login dan add-to-cart berjalan tanpa crash)
- [ ] Tidak ada Technical Debt kategori Reckless yang ditinggalkan di branch utama
- [ ] gitleaks 0 temuan (tidak ada kredensial hardcoded)
- [ ] Latensi p95 endpoint baru < 500 ms pada 100 concurrent users
- [ ] Ukuran PR ≤ 400 baris
