# ShopNGo Quality Gates

Dokumen kualitas proyek **ShopNGo**, aplikasi e-commerce mobile dengan integrasi e-wallet. Repositori ini berisi hasil tugas *Manajemen Kualitas & Testing Strategy* mata kuliah Manajemen Proyek.

Biges Gumilang · 33424005 · IK-3A

## Isi

| Tugas | File |
| --- | --- |
| 1. Formasi Tim Cross-Peer Review | [docs/01-tim-cross-peer-review.md](docs/01-tim-cross-peer-review.md) |
| 2. Definition of Done tim | [CONTRIBUTING.md](CONTRIBUTING.md) |
| 3A. Quality Plan (target semester) | [docs/02-quality-plan.md](docs/02-quality-plan.md) |
| 3B. Sprint 1 Review Report | [docs/03-sprint-1-review-report.md](docs/03-sprint-1-review-report.md) |
| Template PR dengan checklist DoD | [.github/pull_request_template.md](.github/pull_request_template.md) |
| Cek ukuran PR otomatis (CI) | [.github/workflows/pr-size.yml](.github/workflows/pr-size.yml) |

## Laporan untuk e-learning

Semua tugas dalam satu dokumen:

- Word: [laporan/33424005_BIGES_GUMILANG_IK3A_Quality_Plan_Sprint1_Review.docx](laporan/33424005_BIGES_GUMILANG_IK3A_Quality_Plan_Sprint1_Review.docx)
- PDF: [laporan/33424005_BIGES_GUMILANG_IK3A_Quality_Plan_Sprint1_Review.pdf](laporan/33424005_BIGES_GUMILANG_IK3A_Quality_Plan_Sprint1_Review.pdf)

## Contoh alur Cross-Team Peer Review

Dua PR berikut mensimulasikan aturan di [docs/01-tim-cross-peer-review.md](docs/01-tim-cross-peer-review.md). Semua peran dijalankan oleh satu akun, jadi persetujuan ditulis sebagai komentar review (GitHub tidak mengizinkan Approve pada PR sendiri).

| PR | Author | Reviewer | Alur |
| --- | --- | --- | --- |
| [#1](https://github.com/Bigesg/shopngo-quality-gates/pull/1) | QA-01 (Kel. B) | BE-01, FE-01 (Kel. A) | Komentar `[blocker]`, `[saran]`, `[tanya]` → commit perbaikan → approve → squash merge |
| [#2](https://github.com/Bigesg/shopngo-quality-gates/pull/2) | PM-01 | QA-01, BE-02 (Kel. B) | Unggah laporan Word/PDF → cek konsistensi data → approve → squash merge |

## Konteks simulasi

- Peran: Project Manager & Tech Lead
- Tim: 7 orang (PM-01, BE-01, BE-02, FE-01, FE-02, UX-01, QA-01), dibagi menjadi Kelompok A (Tim Katalog Produk) dan Kelompok B (Tim Keranjang Belanja)
- Status: Sprint 1 (30 Nov - 11 Des 2026) selesai
