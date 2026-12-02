<!-- 📁 integrations/platform/hasil-uji-cabang-aktif.md -->
# Hasil Uji: Cabang Aktif dari Platform (C3)

| | |
|---|---|
| **Tanggal** | 2026-12-02 |
| **Lingkungan** | platform-dev (HR API `:8112`, backoffice `:3133`), platform API `:8080`, console `:3331` |
| **Hasil** | **Lulus.** E2E 28/28, UI 7/7, regresi P3 16/16, P4 9/9, P5 11/11, P7 34/34, E3 5/5, E4 17/17, E6 34/34, E-K2 9/9. Admin multi-cabang melihat seluruh cabangnya (§3, keputusan a). |
| **Rencana** | [plan-cabang-aktif.md](plan-cabang-aktif.md), platform `docs/plan/branch-session.md` |

## 1. Skenario

Company Pro dengan cabang A, B, C dibuat di console; karyawan di A dan B.

| # | Pemeriksaan | Hasil |
|---|---|---|
| 0 | Tenant baru tanpa cabang "Default" lokal; buat karyawan tanpa `branch_id` (3 cabang) ditolak 422 | Lulus |
| 1 | HR Admin memilih cabang A di platform: token membawa `bid`, HR hanya menampilkan karyawan A, `/auth/me` `active_branch_id` = A lokal | Lulus |
| 1 | Terkunci di A: membuat karyawan di B ditolak; tanpa `branch_id` masuk ke A | Lulus |
| 1 | Kembali ke semua cabang: tanpa `bid`, data A dan B | Lulus |
| 2 | Admin cabang (A dan B): daftar platform A dan B saja; HR `/auth/me/branches` A dan B dengan `platform_branch_id` | Lulus |
| 2 | Admin cabang tanpa cabang aktif melihat data A dan B; `?branch_id=B` → hanya B; `?branch_id=C` ditolak 403 | Lulus |
| 2 | Daftar lain (kontrak, struktur organisasi, cuti, saldo, kalender, absensi, rekap, statistik harian, koreksi, grup, mesin, jadwal, roster, lembur, transaksi lembur, batch lembur) 200 untuk admin A+B | Lulus |
| 2 | `GET /core-hr/org-units/structure` (id bukan UUID) → 404, sebelumnya 500 (perbaikan bug lama) | Lulus |
| 2 | Admin cabang memilih A → hanya A; memilih B → hanya B; memilih C ditolak 403 | Lulus |
| 3 | Console memilih cabang B, buka HR lewat SSO: token HR membawa `bid` B, data hanya B | Lulus |
| 4 | Role cabang A dicabut saat terkunci di A: token HR ditolak 401; refresh melepas cabang; data tinggal cabang B (±2,5 detik, cache permission dibuang webhook) | Lulus |
| 4 | Cabang C dihapus saat terkunci di C: token ditolak 401; refresh kembali ke semua cabang | Lulus |
| 5 | Company dengan satu cabang: karyawan tanpa `branch_id` masuk ke cabang itu | Lulus |

**UI:** pemilih "Cabang aktif" di menu company console; subjudul menampilkan cabang aktif; HR dari launcher langsung di cabang yang sama; pemilih cabang backoffice (Semua Cabang, A, B) mengganti data sesuai cabang.

**Regresi:** suite P4 dan E6 disesuaikan dengan perilaku baru (company tanpa cabang bawaan wajib memberi `branch_id`; E6 membuat satu cabang).

## 2. Perubahan

- Platform: claim `bid`, `GET /auth/branches`, `POST /auth/switch-branch`, SSO meneruskan cabang console, pemilih cabang di console (detail di plan platform).
- HR API: `bid` → `Principal.ActiveBranchID` (cabang lokal, sinkron ulang sekali bila belum tersalin), sehingga `NarrowToBranch` mempersempit grant seperti mode lokal. `/auth/me/branches` memuat `platform_branch_id`.
- HR API: tenant platform tanpa cabang "Default" lokal. Tanpa cabang bawaan, satu-satunya cabang aktif dipakai; dengan beberapa cabang `branch_id` wajib (422).
- Backoffice: pemilih cabang aktif di mode platform memanggil `switch-branch` platform lalu memuat ulang aplikasi; "Semua Cabang" juga untuk admin cabang.

## 3. Catatan: admin dengan beberapa cabang

Sebelumnya admin cabang (role di A dan B) tanpa cabang aktif hanya melihat **cabang pertamanya** di daftar HR (perilaku lama `branchscope.ResolveForListIn`). Keputusan user: **(a) daftar HR mendukung beberapa cabang sekaligus.**

- `branchscope.ResolveForListIn` mengembalikan daftar cabang: principal ber-scope cabang tanpa filter = seluruh cabangnya; `branch_id` yang diminta harus salah satunya (selain itu 403). `OneForList` mempertahankan perilaku satu cabang untuk aksi yang memang menyasar satu cabang (buat batch lembur, aturan absensi, evaluasi, buat payroll run).
- Filter repository mendapat `BranchIDs []string` (`branch_id = ANY(...)`) di core-hr (karyawan, kontrak, mutasi, struktur organisasi, ekspor), leave (pengajuan, saldo, kalender), payroll (run, laporan, kompensasi), dan attendance (absensi, rekap, statistik harian, koreksi, grup, mesin, jadwal, roster, lembur, transaksi & batch lembur). Kalender cuti memakai zona waktu cabang hanya bila tepat satu cabang.
- Berlaku juga di mode lokal (principal dengan beberapa cabang).

## 4. Yang belum diubah

- Cabang "Default" lokal pada tenant platform-dev yang dibuat sebelum perubahan ini tetap ada.
