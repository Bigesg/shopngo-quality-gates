# Tugas 1: Formasi Tim Cross-Peer Review

Di ShopNGo, kode dari satu kelompok wajib diperiksa kelompok lain sebelum masuk ke branch `develop`. Review silang ini mengurangi bias internal, mencegah *groupthink*, dan membuat kedua kelompok paham modul satu sama lain.

## 1. Pembagian Kelompok

| Kelompok | Fokus modul Sprint 1 | Anggota |
| --- | --- | --- |
| **Kelompok A**: Tim Katalog Produk | Daftar katalog, detail produk, pencarian, filter kategori, design system | BE-01 (Backend), FE-01 (Frontend), UX-01 (UI/UX) |
| **Kelompok B**: Tim Keranjang Belanja | Registrasi, login, keranjang, pipeline CI, pengujian | BE-02 (Backend), FE-02 (Frontend), QA-01 (QA) |
| **Moderator** | Semua PR lintas kelompok | PM-01 (Project Manager & Tech Lead) |

Kode peran mengikuti rencana kapasitas tim ShopNGo (7 orang, 16 minggu).

## 2. Struktur Peran

| Peran | Diisi oleh | Tugas | Batas waktu |
| --- | --- | --- | --- |
| **Author** | Pembuat PR (Kel. A atau B) | Menulis deskripsi PR: konteks, alasan perubahan, dan cara menguji. Menganotasi kode kompleks lewat komentar PR sebelum review dimulai. Memastikan unit test lulus dan CI hijau. | Sebelum meminta review |
| **Primary Reviewer** | Developer kelompok lain dengan keahlian yang sama | Memeriksa logika bisnis, pemenuhan Acceptance Criteria, keamanan, dan modularitas. Memberi *Approve* atau *Request changes*. | 8 jam kerja sejak PR dibuka |
| **Secondary Reviewer / QA** | Anggota kelompok lain, bukan Primary Reviewer | Memeriksa unit test coverage (min. 80%), efisiensi performa (query, render, ukuran gambar), dan kepatuhan pedoman UI/UX. | 8 jam kerja |
| **Moderator** | PM-01 | Menjaga diskusi tetap konstruktif, memutus perdebatan buntu, menolak debat gaya penulisan yang sudah diatur linter, dan mencatat metrik review. | Eskalasi selesai dalam 4 jam kerja |

## 3. Pasangan Reviewer

| Author | Kel. | Primary Reviewer | Secondary Reviewer / QA | Fokus khusus |
| --- | --- | --- | --- | --- |
| BE-01 | A | BE-02 | QA-01 | Query katalog dan pencarian, index database |
| FE-01 | A | FE-02 | QA-01 | State management katalog, widget test |
| UX-01 | A | FE-02 | QA-01 | Komponen design system, aksesibilitas (kontras, ukuran area sentuh) |
| BE-02 | B | BE-01 | FE-01 | Autentikasi, token, validasi stok di server |
| FE-02 | B | FE-01 | UX-01 | Alur keranjang, kesesuaian tampilan dengan desain |
| QA-01 | B | BE-01 | FE-01 | Skrip uji otomatis, data uji, skenario k6 |

Kelompok A tidak punya QA, jadi FE-01 dan UX-01 bergantian menjadi Secondary Reviewer untuk PR Kelompok B. QA-01 tetap membaca laporan coverage CI dari semua PR.

## 4. Aturan Review

- Satu PR berisi maksimal 400 baris perubahan, tidak termasuk lockfile dan file hasil generate. Author memecah PR yang lebih besar.
- PR boleh di-merge setelah Primary Reviewer dari kelompok lain memberi *Approve* dan Secondary Reviewer tidak memberi *Request changes*.
- Tim memakai slot review harian pukul 16.00 sampai 17.00 WIB untuk mengosongkan antrean PR.
- Reviewer memberi label pada setiap komentar: `[blocker]` wajib diperbaiki, `[saran]` boleh ditunda dengan alasan, `[nit]` hal kecil, `[tanya]` butuh penjelasan.
- Linter (ESLint, Prettier, `dart format`) memutuskan format, indentasi, dan urutan import. Reviewer tidak membahas hal itu di komentar.
- Komentar membahas kode, bukan orangnya. Reviewer menulis saran yang bisa langsung dikerjakan dan menyebut bagian yang sudah bagus.
- Jika Author dan Reviewer masih berbeda pendapat setelah 2 putaran komentar, Moderator memutuskan dalam 4 jam kerja.

## 5. Alur Review

1. Author membuat branch `feature/SHOP-xx-deskripsi` dari `develop`.
2. Author membuka PR dengan template, menganotasi bagian kompleks, dan memastikan CI hijau.
3. GitHub Actions menjalankan lint, unit test, coverage, SonarQube, dan gitleaks.
4. Primary dan Secondary Reviewer memeriksa PR sesuai fokus masing-masing pada slot review.
5. Author memperbaiki komentar `[blocker]` lalu meminta review ulang.
6. Setelah *Approve*, Author melakukan *squash merge* ke `develop`. Moderator mencatat waktu review dan jumlah putaran.

## 6. Metrik Review

| Metrik | Target | Sumber data |
| --- | --- | --- |
| Waktu sampai review pertama | ≤ 8 jam kerja | Timestamp PR di GitHub |
| Ukuran PR | ≤ 400 baris | Statistik PR |
| Putaran review per PR | ≤ 2 | Catatan Moderator |
| PR yang di-merge tanpa approve lintas kelompok | 0 | Audit mingguan PM-01 |
