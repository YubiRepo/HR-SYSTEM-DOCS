<!-- 📁 integrations/platform/plan.md -->
# Rencana: Integrasi HR System ke Platform Service

| | |
|---|---|
| **Status** | **Disetujui 2026-12-02, sedang dikerjakan.** P0 selesai (menunggu migrasi & seeder oleh user). |
| **Tanggal** | 2026-12-02 |
| **Pemicu** | Platform Service (identitas, company, otorisasi, langganan) sudah siap dipakai solution. HR menjadi solution pertama. |
| **Keputusan user** | (1) Pakai branch `platform-service-integration-1` di API dan backoffice (sudah berisi `development` per 2026-12-02). (2) Lingkungan baru **platform-dev** dengan database sendiri, terpisah dari dev utama dan staging. (3) Development lewat HTTP di IP LAN, tanpa HTTPS. (4) **Satu repo, dua mode lewat env** (`PLATFORM_ENABLED`), tanpa worktree. (5) K2–K4 mengikuti usulan. |
| **Pasangan** | Sisi platform: `platform-service/docs/plan/hr-integration.md` |
| **Berbeda dari** | [Integrasi Jewelry](../jewelry/README.md). Polanya mirip (HR menjadi resource server), tetapi identity provider-nya Platform Service, bukan Jewelry. Kedua branch berjalan terpisah. |

### Repo

| Tag | Path | Branch |
|---|---|---|
| `[HR-API]` | `/home/yubi/Data/projects/easy-hr/HR-SYSTEM-API` | `platform-service-integration-1` |
| `[HR-BO]` | `/home/yubi/Data/projects/easy-hr/HR-SYSTEM-BACKOFFICE` | `platform-service-integration-1` |
| `[PS]` | `/home/yubi/Data/projects/platform-service` | `main` (referensi; perubahan platform dicatat di plan pasangannya) |

Aturan kerja: commit hanya bila diminta; migrasi dan seeder ditulis tetapi **dijalankan user**; setiap fase diakhiri test dan laporan.

---

## 1. Kondisi saat ini

Branch integrasi berisi fase 1 lama (2026-10-31) yang sudah di-merge dengan `development`. Kode ter-build, tetapi belum pernah dijalankan setelah merge.

| Bagian | Isi branch | Masalah yang ditemukan |
|---|---|---|
| Verifikasi token | JWKS platform + `GET /auth/me`, cache sesi 30 detik | Cocok |
| Company → tenant | Tenant baru per company, dibuat saat pertama diakses | Masih membuat **langganan lokal** HR (trial) |
| User → akun HR | `userLinkStore` membuat atau menautkan user per **tenant** | **Rusak:** sejak `development` (migrasi `20261104000001`) user HR global dan keanggotaan lewat `tenant_members`; kolom `users.tenant_id` sudah tidak ada |
| | Menautkan akun lama hanya dari kesamaan email | **Celah:** tidak memeriksa email terverifikasi di platform (`email_verified_at`) |
| Cabang | Disalin sekali saat tenant dibuat | Nama dan status tidak pernah diperbarui |
| Permission | `effective-permissions`; selain `branch` dianggap seluruh tenant | **Celah:** scope custom platform akan melebar menjadi seluruh tenant |
| Katalog | `permissions/sync` tanpa grup dan tanpa `allowed_scopes` | 65 permission, 13 grup HR tidak ikut |
| Role | `make platform-bootstrap` membuat role global satu per satu (`permission_codes`) | **Kontrak lama**; platform sekarang memakai `roles/sync` |
| Endpoint lokal | `BlockLocalIdentityEndpoints` menutup login, password, RBAC lokal | Daftar path perlu dicocokkan dengan endpoint `development` terbaru (aktivasi, login Google, dsb.) |
| Akun karyawan | `core-hr` membuat akun **lokal** | Harus dibuat di platform |
| Backoffice | SSO PKCE (dengan fallback SHA-256 untuk HTTP), callback, login | Belum dicoba setelah merge |
| Migrasi | `20261102000001_platform_identity_mapping` | Index `(platform_user_id, tenant_id)` ikut hilang saat kolom `tenant_id` dihapus migrasi berikutnya |

---

## 2. Arsitektur target

```
Browser ──► Console platform (login, pilih company, kelola member/role)
   │            └─ SSO (code + PKCE) ──► HR-BO /auth/callback
   └──► HR-BO ──► HR-API  Authorization: Bearer <token user platform>
                     ├─ JWKS + GET /auth/me (cache per sesi)
                     ├─ token service ─► company, branch, effective-permissions, users
                     └─ webhook platform ─► sinkron company/member/branch/role
```

- **Platform pemilik:** akun, login, password, company, cabang, keanggotaan, role, assignment.
- **HR pemilik:** data HR (karyawan, absensi, cuti, payroll, pengaturan HR). Baris `tenants`, `branches`, `users`, `tenant_members` tetap ada sebagai **proyeksi** dengan kolom penaut ke ID platform.
- **Permission tidak di token.** HR membaca `effective-permissions` dan menyimpannya di cache, dikosongkan oleh webhook `role_assignment.*`, `role.permissions_changed`, dan `company_member.*`.
- **Langganan tetap lokal** sampai fase entitlement (di luar plan ini). Solution HR di platform tetap `access_mode = open`.

---

## 3. Fase

### P0 — Lingkungan platform-dev `[HR-API]` `[HR-BO]`

Tujuan: stack kedua yang tidak berbagi data, container, maupun build dengan dev utama.

> **K1 (diputuskan):** satu folder repo untuk dua stack. Mode dipilih lewat env (`PLATFORM_ENABLED`, `NUXT_PUBLIC_PLATFORM_ENABLED`), bukan branch. Konsekuensi: dev utama juga menjalankan kode branch yang sedang aktif; backoffice platform-dev memakai folder build `.nuxt-pdev`.

| File | Isi |
|---|---|
| `[HR-API]` `.env.platform-dev.example` (di-commit), `.env.platform-dev` (diabaikan git) | Salinan `.env.example` dengan nilai platform-dev: `DB_NAME=hr_system_platform`, `PLATFORM_ENABLED=true`, `PLATFORM_*`, port di bawah |
| `[HR-API]` `docker-compose.platform-dev.yml` | Stack lengkap dengan `container_name`, volume, dan network sendiri (`hr-system-api-pdev_*`). Postgres, Redis, RabbitMQ, dan SeaweedFS **tidak** dipakai bersama, agar antrean, cache, dan file tidak tercampur |
| `[HR-API]` `Makefile` | `pdev-up`, `pdev-down`, `pdev-ps`, `pdev-logs`, `pdev-seaweedfs-init`, `pdev-migrate-{up,status,version,rollback,down}`, `pdev-seed(-all)`, `pdev-backfill-{up,status}`, `pdev-psql`. `pdev-platform-sync` menyusul di P2 |
| `[HR-BO]` `.env.platform-dev(.example)` | `NUXT_PUBLIC_API_BASE_URL`, `NUXT_PUBLIC_PLATFORM_*`, `DEV_PORT=3133` |
| `[HR-BO]` `docker-compose.platform-dev.yml` | Container `hr-system-backoffice_platform_dev`, volume `node_modules` sendiri, `NUXT_BUILD_DIR=.nuxt-pdev`, menjalankan `nuxt dev --dotenv .env.platform-dev` |
| `[HR-BO]` `nuxt.config.ts` | `buildDir` dari `NUXT_BUILD_DIR` (default `.nuxt`) |
| `[HR-BO]` `Makefile` | `pdev-up`, `pdev-down`, `pdev-restart`, `pdev-logs`, `pdev-sh`, `pdev-install`. Typecheck tetap dari dev utama (`tsconfig.json` menunjuk `.nuxt`) |

Port platform-dev (sudah dicek bebas 2026-12-02):

| Layanan | Dev utama | platform-dev |
|---|---|---|
| HR API | 8111 | **8112** |
| Backoffice | 3132 | **3133** |
| Postgres | 5437 | **5438** |
| Redis | 6388 | **6389** |
| RabbitMQ / management | 5676 / 15676 | **5677 / 15677** |
| SeaweedFS S3 / master | 9009 / 9010 | **9013 / 9014** |
| Worker health | 9091 | **9092** |

Alamat (LAN): BO `http://192.168.1.29:3133`, API `http://192.168.1.29:8112`, platform `http://192.168.1.29:8080`, console `http://192.168.1.29:3331`. `PLATFORM_ISSUER_URL` harus sama persis dengan `ISSUER_URL` platform (`http://localhost:8080`).

Selesai bila: `make pdev-up` menyalakan stack, migrasi dan seeder dijalankan user ke `hr_system_platform`, dan dev utama tetap berjalan tanpa perubahan.

**Hasil (2026-12-02):** compose kedua repo valid; Postgres, Redis, RabbitMQ, dan SeaweedFS platform-dev menyala dengan volume sendiri, bucket dibuat; database `hr_system_platform` masih kosong; backoffice platform-dev menjawab di `:3133`; dev utama (`:8111`, `:3132`) tidak berubah. `app` dan `worker` platform-dev dinyalakan setelah migrasi. `PLATFORM_ENABLED` masih `false` sampai P1.

### P1 — Pendaftaran HR di platform `[PS]` (lewat console, oleh platform admin)

Langkahnya ditulis di plan pasangan. Hasil yang dipakai HR: solution `hr-system`, client service, dan redirect URI `http://192.168.1.29:3133/auth/callback`. Secret client hanya tampil sekali; simpan langsung ke `.env.platform-dev`.

### P2 — Katalog permission dan role `[HR-API]`

- `catalog.go`: `permissions/sync` dengan **grup** (13 grup HR, urutan menu) dan `allowed_scopes`:
  - key self-service (`employees:self`, `attendance:self`, `leave:self`, `payslip:self`, `directory:self`) → `["company"]`; HR tetap memaknainya `self`;
  - key lain → `["company", "branch"]`;
  - key `platform_*` tidak dikirim (milik console operator HR, tidak bermakna di company platform).
- Ganti `BootstrapGlobalRoles` dengan `roles/sync` (role sistem, token service, tanpa token admin): `tenant_admin` (ditandai `grant_to_company_admin`, sehingga pembuat company otomatis memegangnya), `branch_admin` (permission ber-scope `branch`), `employee`.
- Versi katalog dihitung dari isi, sehingga sync idempotent. Dijalankan saat start API (bila `PLATFORM_ENABLED`) dan lewat `make pdev-platform-sync`.
- Hapus `cmd/platform-bootstrap` dan `make dev-platform-bootstrap`.

Selesai bila: setelah sync, console menampilkan permission HR per grup dan tiga role sistem; sync kedua tidak mengubah apa pun.

### P3 — Identitas, company, dan cabang `[HR-API]`

- **Migrasi baru** (timestamp setelah `20261201000003`; perhatikan gotcha urutan migrasi HR): `users.platform_user_id` unik global, menggantikan index per tenant.
- **User:** satu user platform = satu `users` HR (global). Keanggotaan tenant di-upsert ke `tenant_members` dari klaim `cid`. Penautan ke akun HR lama lewat email **hanya bila `email_verified_at` terisi** di platform; selain itu buat akun baru. User tanpa email (karyawan dengan nomor telepon/username) didukung.
- **Company:** tetap tenant baru per company. Provisioning di mode platform tidak membuat admin lokal; langganan lokal tetap dibuat sampai fase entitlement.
- **Cabang:** sinkron nama dan status (bukan hanya buat), lewat webhook (P5) dan saat cabang tak dikenal muncul.
- **Grant:** hanya `company` dan `branch`. Scope lain **ditolak** (dilewati dan dicatat), tidak pernah melebar menjadi seluruh tenant.
- **Platform admin:** tetap mendapat semua permission HR, tetapi hanya untuk company yang ia pilih di console.
- `BlockLocalIdentityEndpoints`: daftar path disesuaikan dengan endpoint `development` terbaru, termasuk aktivasi akun dan login Google. Test memastikan tidak ada endpoint identitas lokal yang terbuka.
- `/auth/me` HR (profil) membaca dari platform; perubahan password, email, dan telepon diarahkan ke console.

Selesai bila: test adapter (token valid, sesi dicabut, company/member nonaktif, scope tak dikenal, email belum terverifikasi) hijau, dan login lewat SSO menghasilkan tenant, user, member, dan cabang yang benar.

### P4 — Akun karyawan `[HR-API]` `[HR-BO]`

- `CreateEmployeeAccount` di mode platform membuat akun lewat `POST /companies/{cid}/users` (token service `users:write`), dengan aktivasi lewat email atau tautan dari platform, lalu menautkan `employees.user_id`.
- Akun yang sudah ada di platform diundang lewat `POST /companies/{cid}/members`.
- Menonaktifkan karyawan → mengeluarkan member di platform (role ikut dicabut).
- Reset password karyawan oleh HR admin memakai endpoint reset company di platform (bila admin memegang hak atas akun itu).

### P5 — Webhook dari platform `[HR-API]`

- Endpoint `POST /api/v1/platform/webhooks/platform-service`: verifikasi `X-Platform-Signature` (HMAC-SHA256 `timestamp.body`, toleransi waktu), idempotent per `X-Platform-Event-Id`.
- Event: `company.updated`, `branch.*`, `company_member.*`, `user.updated`, `user.sessions_revoked`, `role_assignment.*`, `role.permissions_changed`.
- Efek: perbarui proyeksi, kosongkan cache sesi dan permission.
- Cadangan: job worker membaca `GET /events` dengan cursor tersimpan, bila webhook tertinggal (retensi event platform 90 hari).

### P6 — Backoffice `[HR-BO]`

- Login hanya lewat platform: halaman login mengarah ke `/authorize` console; `auth/callback` menukar kode; refresh token tunggal.
- Pemilih company memakai platform (`/auth/companies`, `switch-company`); tanpa company → arahkan ke console.
- Menu apps dari `GET /auth/apps`; logout ikut mencabut sesi platform.
- Sembunyikan halaman yang dipindah ke console: user, role, assignment, profil keamanan.
- Halaman operator HR (`/platform/*`: tenant, billing, entitlement) tetap ada, belum dipakai di mode platform.

### P7 — Uji ujung ke ujung

Di platform-dev, dengan dua company dan beberapa user:

1. Pemilik company login console → buat company → buka HR dari launcher → menjadi admin HR.
2. Admin menambah cabang dan member di console → muncul di HR.
3. Role `branch_admin` di cabang A tidak melihat data cabang B.
4. Karyawan dibuat dari HR → aktivasi → login → hanya melihat data sendiri.
5. Member dikeluarkan atau company ditangguhkan → token HR langsung ditolak.
6. Logout console → sesi HR ikut berakhir.
7. Dev utama dan staging tidak berubah.

Hasil dicatat di `integrations/platform/hasil-uji.md`.

---

## 4. Di luar plan ini

| Bagian | Alasan |
|---|---|
| Entitlement dan langganan dari platform | Plan tersendiri (urutan di catatan integrasi HR pada plan subscription platform) |
| Migrasi tenant dan akun HR lama | Butuh keputusan K2 |
| Aplikasi mobile | Login lewat platform butuh redirect URI skema aplikasi; setelah web stabil |
| Impersonation / sesi support | Belum ada di platform |
| HTTPS dan production | Setelah uji E2E |

## 5. Keputusan terbuka

| # | Pertanyaan | Usulan |
|---|---|---|
| K1 | Worktree terpisah, atau satu folder repo untuk dua stack? | **Diputuskan:** satu folder, mode lewat env |
| K2 ✓ | Tenant HR lama ikut dipindah ke platform? | Belum; platform-dev mulai dari data kosong |
| K3 ✓ | Role sistem HR di platform: `tenant_admin`, `branch_admin`, `employee` saja? | Ya; role lain sebagai role custom company |
| K4 ✓ | Halaman operator HR (`/platform/*`) di mode platform: disembunyikan atau tetap? | Disembunyikan sampai fase entitlement |
