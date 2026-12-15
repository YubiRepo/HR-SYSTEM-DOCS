<!-- 📁 integrations/platform/README.md -->
# Integrasi Platform Service — Identitas, Company, Otorisasi, dan Langganan

HR-SYSTEM dapat berjalan sebagai **solution** dari Platform Service: login, akun, company, cabang, role, dan langganan dikelola di platform, sedangkan HR mengelola data HR. Mode ini dipilih lewat environment (`PLATFORM_ENABLED`), sehingga satu kode melayani dua mode. Dokumen modul (`modules/*`) tetap menggambarkan HR mandiri; folder ini menjelaskan apa yang berbeda di mode platform.

Mulai dari [Mode Mandiri, Mode Platform, dan Migrasi](./mode-dan-migrasi.md) untuk cara menjalankan masing-masing mode dan memindahkan deployment mandiri ke platform.

| | |
|---|---|
| **Status** | Identitas & otorisasi (P0–P7), entitlement (E0–E6, E-K2), dan cabang aktif (C1–C3) selesai di platform-dev. Impor tenant mandiri, login langsung di HR, dan app launcher selesai (belum diuji di browser/staging). |
| **Branch** | HR-SYSTEM-API & HR-SYSTEM-BACKOFFICE: `platform-service-integration-1` (sudah berisi seluruh `-2`) |
| **Lingkungan uji** | platform-dev (worktree `*-DEV-PLATFORM`, DB `hr_system_platform`, API `:8112`, backoffice `:3133`) |
| **Platform** | `platform-service`: panduan integrasi di console `/docs` |

## Ringkasan

- **Platform = identity provider, pemilik company/cabang/role, dan pemilik langganan.** HR tidak menerbitkan token, tidak menyimpan password, dan tidak mengelola role, cabang, atau langganan. HR memverifikasi token platform (JWKS + `GET /auth/me`) dan membaca hak dari platform.
- **Tenant HR = company platform**, dibuat otomatis saat company pertama kali membuka HR. Cabang disalin dari platform. User HR global, ditautkan ke user platform (`platform_user_id`).
- **Role HR adalah role sistem di platform:** `tenant_admin` ("HR Admin", otomatis untuk admin company), `branch_admin` ("HR Admin Cabang"), `employee` ("Karyawan"). Katalog permission dan benefit HR disinkron saat API start dan lewat `make pdev-platform-sync`.
- **Langganan di platform:** plan Free (default otomatis), Starter, Pro, Enterprise. HR membaca entitlement platform untuk fitur dan kuota, dan melaporkan pemakaian karyawan dan mesin absensi.
- **Masuk HR** lewat halaman login HR sendiri (password diperiksa platform, lalu pilih company), atau lewat console (SSO). App launcher di navbar HR membuka aplikasi lain company dan console.
- **Migrasi:** deployment HR mandiri dipindah ke platform lewat impor per tenant (`make <env>-import-*`), lihat [mode-dan-migrasi.md](./mode-dan-migrasi.md).
- **Sinkron** lewat webhook platform; cache sesi, permission, dan entitlement dibuang saat ada perubahan.

## Perbedaan per modul

| Modul | Mode lokal | Mode platform |
|---|---|---|
| **Auth** | Login, password, refresh, pilih tenant & cabang, user & role lokal | Token platform diverifikasi JWKS, sesi divalidasi ulang ke `GET /auth/me` (cache `PLATFORM_SESSION_CACHE_SECONDS`). Grant dari platform: scope company → `tenant`, cabang → `branch`, kunci self tetap `self`. Cabang aktif dari claim `bid` platform (`ActiveBranchID`), grant dipersempit seperti mode lokal; tanpa cabang aktif, admin cabang melihat seluruh cabangnya. Akun karyawan dibuat/diundang/ditangguhkan di platform. `GET /auth/me/branches` dari grant platform |
| **RBAC** | Role & assignment lokal | Role sistem disinkron (`roles/sync`), assignment di console. Kunci yang dikelola console tidak disinkron: `users:*`, `roles:*`, `branch:write`, `entitlement:manage`, `billing:*` |
| **Platform · tenant** | Provisioning, cabang lokal, cabang "Default" | Tenant per company (`EnsurePlatformTenant`), cabang disalin (`SyncBranches`), tanpa cabang "Default" lokal dan tanpa langganan lokal, tenant langsung `active`. Satu-satunya cabang aktif menjadi bawaan; dengan beberapa cabang `branch_id` wajib saat membuat karyawan |
| **Platform · entitlement** | Dari langganan lokal | Dari `GET .../entitlements` platform (`platformsource`): cache Redis, dibuang webhook, tidak dipakai lewat `next_change_at`; platform mati → salinan terakhir, tanpa salinan `503 PLATFORM_UNAVAILABLE`. `/entitlement/me` memuat `plan_name`, `trial_ends_at` |
| **Platform · billing** | Invoice, pembayaran, dunning | Tidak dipakai; endpoint ditutup, job worker melewati tenant platform |
| **Core HR** | Kuota cabang saat cabang dibuat | Kuota cabang saat karyawan **ditempatkan** (buat, impor, mutasi; `BranchSlots`). Respons buat karyawan memuat `account_error` / `account_error_code` bila akun tidak dibuat |
| **Kursi akun** | `max_users` dihitung lokal | Dihitung platform (`platform.members`); dicek lewat `entitlements/check`; `SEAT_LIMIT_REACHED` → `LIMIT_EXCEEDED` |
| **Pemakaian** | Dihitung lokal | Juga dilaporkan ke platform (gauge `max_employees`, `max_devices`): setelah tulis sukses dan rekonsiliasi per jam di proses API |
| **Worker** | — | Mode platform untuk impor karyawan dan mutasi terjadwal: entitlement platform, akun platform, kuota cabang |
| **Backoffice** | Halaman login, pengguna, role, langganan, invoice | Halaman login HR memeriksa password ke platform (`POST /auth/login`, pilih company bila lebih dari satu) atau "Masuk lewat Console" (SSO); logout kembali ke login HR; app launcher di dekat lonceng notifikasi. Pengguna, role, langganan membuka console; tab Tagihan menampilkan plan & kuota; toast batas plan dengan tautan console; pemilih cabang aktif memanggil `switch-branch` platform |

## Endpoint HR yang ditolak `403 PLATFORM_MANAGED`

Login dan sesi lokal (`/auth/login`, `select-tenant`, `token`, `logout`, `switch-tenant`, `switch-branch`, password, verifikasi email), `/auth/users/*`, undangan, `PATCH /auth/me`, `/signup`, `/platform/*` (operator), tulis `/rbac/*` dan `/branches`, `/billing/*`, serta `/entitlement/*` kecuali `GET /entitlement/me` dan `GET /entitlement/usage`. Pengecualian: webhook pembayaran.

## Webhook

`POST /api/v1/integrations/platform/webhook`, dilayani bila `PLATFORM_WEBHOOK_SECRET` terisi. Tanda tangan HMAC diperiksa; kiriman tanpa tanda tangan ditolak 401.

| Event | Tindakan HR |
|---|---|
| `company.updated` | Nama tenant, buang cache sesi dan entitlement company |
| `branch.*` | Sinkron ulang seluruh cabang company |
| `company_member.*` | Status anggota tenant (dibaca ulang dari platform), buang cache user dan entitlement |
| `user.updated` | Nama tampilan |
| `user.sessions_revoked`, `user.deleted` | Buang cache sesi user |
| `role_assignment.*` | Buang cache permission user dan entitlement |
| `role.*` | Buang cache permission semua user |
| `entitlement.changed`, `subscription.*` | Buang cache entitlement |

## Konfigurasi

**HR-SYSTEM-API**

| Variabel | Default | Keterangan |
|---|---|---|
| `PLATFORM_ENABLED` | `false` | Menyalakan mode platform (API dan worker) |
| `PLATFORM_BASE_URL` | `http://localhost:8080` | Alamat API platform dari sisi HR |
| `PLATFORM_ISSUER_URL` | — | Harus sama persis dengan `ISSUER_URL` platform (`iss` token) |
| `PLATFORM_SOLUTION_CODE` | `hr-system` | Code solution = `aud` token |
| `PLATFORM_CLIENT_ID`, `PLATFORM_CLIENT_SECRET` | — | Client service; wajib bila mode platform |
| `PLATFORM_WEBHOOK_SECRET` | — | Secret webhook; kosong = endpoint webhook tidak dilayani |
| `PLATFORM_SESSION_CACHE_SECONDS` | `30` | Cache validasi sesi (batas atas jeda logout tanpa webhook) |
| `PLATFORM_JWKS_CACHE_SECONDS` | `1800` | Cache JWKS |
| `PLATFORM_HTTP_TIMEOUT_SECONDS` | `10` | Timeout panggilan ke platform |
| `PLATFORM_IMPORT_INSTANCE` | — | Impor: nama tetap deployment, jangan diganti setelah impor pertama |
| `PLATFORM_IMPORT_PLAN_MAP` | — | Impor: nama plan HR → code plan platform (`Pro=hr-pro[:cycle],...`) |
| `PLATFORM_IMPORT_FREEZE` | `false` | Impor: bekukan perubahan identitas selama cutover (`409 PLATFORM_IMPORT_FREEZE`); hanya di mode mandiri |

Scope client: `users:read users:write org:read org:write authz:check roles:write catalog:sync events:read entitlements:read usage:write`, ditambah `org:import` selama migrasi.

**HR-SYSTEM-BACKOFFICE:** `NUXT_PUBLIC_PLATFORM_ENABLED`, `NUXT_PUBLIC_PLATFORM_BASE_URL`, `NUXT_PUBLIC_PLATFORM_CONSOLE_URL`, `NUXT_PUBLIC_SOLUTION_CODE`, `NUXT_PUBLIC_SSO_REDIRECT_URI` (kosong = `<origin>/auth/callback`).

**Menjalankan platform-dev:** `make pdev-up`, `make pdev-migrate-up`, `make pdev-seed-all`, lalu `make pdev-platform-sync` (katalog permission, role, benefit). Semua target `pdev-*` memakai `--env-file .env.platform-dev`.

## Batasan

- Platform admin tidak dapat masuk HR untuk company yang bukan tempatnya menjadi member (butuh impersonation).
- Mode berlaku per deployment: semua tenant pindah ke platform bersamaan (impor per tenant, cutover sekali).
- Impor tidak membawa invoice, harga khusus, jumlah kursi lokal, dan langganan `past_due`/`canceled`; plan platform dibuat manual di console.
- Invoice dan pembayaran untuk tenant platform belum ada (menunggu billing platform).
- Nama benefit tampil dalam bahasa Inggris.
- Belum diuji di HTTPS, mobile, dan production.

## Isi

| File | Isi |
|---|---|
| [`mode-dan-migrasi.md`](./mode-dan-migrasi.md) | Menjalankan mode mandiri dan mode platform, migrasi mandiri → platform, hal yang perlu diperhatikan |
| [`plan.md`](./plan.md) | Rencana integrasi identitas, company, otorisasi (P0–P7) beserta hasil per fase |
| [`hasil-uji.md`](./hasil-uji.md) | Hasil uji E2E integrasi (P7) |
| [`plan-entitlement.md`](./plan-entitlement.md) | Rencana entitlement dari platform (E0–E6, E-K2) beserta hasil per fase |
| [`hasil-uji-entitlement.md`](./hasil-uji-entitlement.md) | Hasil uji E2E entitlement dan kuota cabang |
| [`plan-cabang-aktif.md`](./plan-cabang-aktif.md) | Rencana cabang aktif dari platform (C1–C3) |
| [`hasil-uji-cabang-aktif.md`](./hasil-uji-cabang-aktif.md) | Hasil uji cabang aktif dan cabang bawaan |
