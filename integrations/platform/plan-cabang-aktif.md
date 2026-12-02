<!-- 📁 integrations/platform/plan-cabang-aktif.md -->
# Rencana: Cabang Aktif dari Platform

| | |
|---|---|
| **Status** | **Selesai 2026-12-02** (C1–C3); hasil uji di [hasil-uji-cabang-aktif.md](hasil-uji-cabang-aktif.md). Admin dengan beberapa cabang melihat seluruh cabangnya (keputusan a, §3 hasil uji). |
| **Tanggal** | 2026-12-02 |
| **Pemicu** | Di mode platform, backoffice tidak dapat memilih cabang: token platform hanya membawa company, dan `switch-branch` HR ditutup sejak P6. |
| **Keputusan user** | (1) Cabang aktif adalah konsep platform (claim `bid`, nullable). (2) Kosong = semua cabang yang boleh dilihat; admin cabang mendapat semua cabangnya, tanpa penguncian otomatis. (3) Memilih cabang tertentu mengunci sesi ke cabang itu. (4) SSO dari console meneruskan cabang aktif console. |
| **Pasangan** | Sisi platform: `platform-service/docs/plan/branch-session.md` |

### Repo

| Tag | Path | Branch |
|---|---|---|
| `[HR-API]` | `HR-SYSTEM-API-DEV-PLATFORM` (worktree) | `platform-service-integration-2` |
| `[HR-BO]` | `HR-SYSTEM-BACKOFFICE-DEV-PLATFORM` (worktree) | `platform-service-integration-2` |
| `[PS]` | `platform-service` | `main` |

---

## 1. Kondisi saat ini

- Mode lokal: `POST /auth/switch-branch` menerbitkan token HR dengan cabang aktif; `PrincipalMiddleware` mempersempit grant dengan `NarrowToBranch`.
- Mode platform: `switch-branch` ditolak `PLATFORM_MANAGED`, backoffice menyembunyikan pemilih, dan pop-up company menampilkan daftar cabang sebagai informasi (perbaikan 2026-12-02, belum di-commit).

## 2. Fase

### C1 — Identitas `[HR-API]`
- `platformapi`: `Me` membaca `session.branch_id`; klien `SwitchBranch` dan `Branches` tidak diperlukan di API (dipanggil backoffice langsung ke platform).
- Identitas platform: cabang platform → cabang lokal (`PlatformBranchLinks`) → `Principal.ActiveBranchID`. `NarrowToBranch` yang sudah ada bekerja seperti mode lokal. Cabang yang belum tersalin memicu sinkron cabang sekali.
- `GET /auth/me/branches` di mode platform: daftar dari `GET /auth/branches` platform, dipetakan ke cabang lokal.

### C2 — Backoffice `[HR-BO]`
- Pemilih cabang tampil lagi di mode platform; memilih memanggil `POST /auth/switch-branch` platform dengan token sesi, menyimpan token baru, lalu memuat ulang seperti ganti company.
- "Semua cabang" mengirim `null`.

### C3 — Uji
1. HR Admin memilih cabang A → data hanya cabang A; kembali ke semua cabang.
2. Admin cabang dengan cabang A dan B: bawaan melihat A dan B; memilih A → hanya A; tidak dapat memilih C.
3. Cabang aktif console diteruskan saat membuka HR dari launcher.
4. Cabang dihapus di console atau role cabang dicabut → token ditolak, sesi kembali ke semua cabang.
5. Regresi P3–P7 dan E6.

Hasil dicatat di `integrations/platform/hasil-uji-cabang-aktif.md`.

**Hasil (2026-12-02):** E2E 28/28 (termasuk daftar multi-cabang), UI 7/7, regresi lulus. Tambahan di luar rencana awal (permintaan user): tenant platform tidak lagi dibuatkan cabang "Default" lokal; satu-satunya cabang aktif menjadi bawaan, dengan beberapa cabang `branch_id` wajib.
