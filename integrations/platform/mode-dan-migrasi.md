<!-- 📁 integrations/platform/mode-dan-migrasi.md -->
# Mode Mandiri, Mode Platform, dan Migrasi

HR-SYSTEM berjalan dalam salah satu dari dua mode. Satu kode melayani keduanya; mode dipilih lewat environment saat deploy.

| | Mode mandiri (standalone) | Mode platform |
|---|---|---|
| Saklar | `PLATFORM_ENABLED=false` (API), `NUXT_PUBLIC_PLATFORM_ENABLED=false` (backoffice) | Keduanya `true` |
| Login & akun | HR: password, sesi, token HR sendiri | Platform Service: akun, password, dan token platform |
| Tenant, cabang, role | Dikelola di HR | Company, cabang, dan role dikelola di console platform; HR menyalinnya |
| Langganan & kuota | Langganan lokal, invoice, dunning | Langganan dan entitlement di platform; billing HR tidak dipakai |
| Data HR (karyawan, absensi, cuti, payroll) | HR | HR (tidak berubah) |

Mode berlaku untuk **seluruh deployment**, bukan per tenant. Tidak ada keadaan setengah-setengah: semua tenant satu deployment memakai mode yang sama, sehingga perpindahan ke platform adalah satu cutover untuk semua tenant.

Perbedaan per modul dan endpoint yang ditutup di mode platform ada di [README integrasi](./README.md).

## 1. Mode mandiri

**Menjalankan (dev):**

```bash
# HR-SYSTEM-API
cp .env.example .env            # PLATFORM_ENABLED=false
make jwt-keygen                 # kunci RS256 token HR
make dev-up
make dev-migrate-up
make dev-seed-all               # katalog permission + role platform HR
make dev-run

# HR-SYSTEM-BACKOFFICE
cp .env.example .env            # NUXT_PUBLIC_PLATFORM_ENABLED=false
make dev-up
```

**Perilaku:** pendaftaran (`/signup`), login di halaman login HR, pilih tenant dan cabang, kelola pengguna, role, cabang, langganan, dan invoice semua di HR. Operator memakai console admin HR (`/api/v1/platform/*`).

Dokumentasi modul (`modules/*`) menggambarkan mode ini.

## 2. Mode platform

### 2.1 Persiapan di platform (sekali per lingkungan)

Dilakukan platform admin di console platform:

| # | Langkah | Catatan |
|---|---|---|
| 1 | Daftarkan solution `hr-system` | URL aplikasi = alamat backoffice HR; redirect URI `https://<backoffice>/auth/callback` (harus sama persis) |
| 2 | Buat client service | Scope: `users:read users:write org:read org:write authz:check roles:write catalog:sync events:read entitlements:read usage:write`. Secret hanya tampil sekali |
| 3 | Daftarkan webhook | `POST https://<api-hr>/api/v1/integrations/platform/webhook`, event company, branch, company_member, user, role, role_assignment, entitlement, subscription. Simpan secret-nya |
| 4 | Plan & benefit | Benefit dikirim HR lewat sync (langkah 2.3). Plan (Free, Starter, Pro, Enterprise) dan siklusnya dibuat di console |
| 5 | Gate langganan | `access_mode = subscription` bila company wajib berlangganan; `auto_subscribe` agar company baru otomatis mendapat Free |

### 2.2 Environment

**HR-SYSTEM-API** (lengkap di [README · Konfigurasi](./README.md#konfigurasi)):

```env
PLATFORM_ENABLED=true
PLATFORM_BASE_URL=https://<api-platform>
PLATFORM_ISSUER_URL=<sama persis dengan ISSUER_URL platform>
PLATFORM_SOLUTION_CODE=hr-system
PLATFORM_CLIENT_ID=...
PLATFORM_CLIENT_SECRET=...
PLATFORM_WEBHOOK_SECRET=...
```

**HR-SYSTEM-BACKOFFICE:**

```env
NUXT_PUBLIC_PLATFORM_ENABLED=true
NUXT_PUBLIC_PLATFORM_BASE_URL=https://<api-platform>
NUXT_PUBLIC_PLATFORM_CONSOLE_URL=https://<console-platform>
NUXT_PUBLIC_SOLUTION_CODE=hr-system
NUXT_PUBLIC_SSO_REDIRECT_URI=     # kosong = <origin>/auth/callback
```

### 2.3 Menjalankan (platform-dev)

```bash
# HR-SYSTEM-API (semua target pdev-* memakai .env.platform-dev)
make pdev-up
make pdev-migrate-up
make pdev-seed-all
make pdev-platform-sync        # katalog permission, role sistem, benefit → platform

# HR-SYSTEM-BACKOFFICE
make pdev-up
```

`pdev-platform-sync` juga berjalan saat API start; jalankan manual setelah mengubah katalog permission, role sistem, atau benefit. Di lingkungan lain tanpa target make, jalankan `go run ./cmd/platform-sync` dengan env lingkungan itu (boleh saat `PLATFORM_ENABLED=false`).

### 2.4 Cara user masuk

- **Login langsung di halaman login HR.** Email/telepon/username dan password diperiksa platform (`POST /auth/login` dengan `solution = hr-system`). User dengan beberapa company memilih company di halaman yang sama; company yang belum berlangganan ditampilkan nonaktif. Tautan "Lupa password" membuka console.
- **Masuk lewat console.** Tombol "Masuk lewat Console" di halaman login HR, atau launcher aplikasi di console (SSO authorization code + PKCE).
- **App launcher** di navbar HR (dekat lonceng notifikasi) menampilkan aplikasi lain yang bisa dibuka company aktif, dan tautan ke console.
- Logout selalu kembali ke halaman login HR.

### 2.5 Yang pindah ke console

Kelola pengguna, undangan, role & assignment, cabang, profil company, langganan, dan reset password dilakukan di console. Halaman HR yang bersangkutan membuka console; endpoint HR-nya ditolak `403 PLATFORM_MANAGED`.

## 3. Migrasi dari mandiri ke platform

Deployment HR mandiri yang sudah berisi data dipindah ke platform lewat **impor**: setiap tenant dikirim sebagai satu bundle (akun beserta hash password, cabang, role & assignment, langganan) ke platform, lalu id platform ditautkan ke baris HR. Data HR lain (karyawan, absensi, payroll) tidak dipindah; tetap di DB HR dan otomatis terhubung lewat tautan itu.

Runbook lengkap, termasuk cara membaca keluaran dan menangani error: `HR-SYSTEM-API/docs/integrations/platform-import.md`. Kontrak platform: `platform-service/docs/handoff/import-hr-system.md`.

### 3.1 Prasyarat

| # | Siapa | Langkah |
|---|---|---|
| 1 | Platform admin | Persiapan 2.1 selesai, ditambah scope `org:import` di client `hr-system` (cabut setelah selesai) |
| 2 | Platform admin | Plan di console sudah ada bila langganan ikut diimpor |
| 3 | Operator HR | Sync katalog sudah jalan (2.3): katalog dan role sistem sudah di platform |
| 4 | Operator HR | Env impor diisi (tabel di bawah); `PLATFORM_ENABLED` tetap `false` |
| 5 | Infra | Proxy di depan platform: timeout baca ≥ 120 detik |

| Variabel | Fungsi |
|---|---|
| `PLATFORM_IMPORT_INSTANCE` | Nama tetap deployment (mis. `hr-prod`). Menjadi kunci impor di platform: **jangan pernah diganti** setelah impor pertama |
| `PLATFORM_IMPORT_PLAN_MAP` | Nama plan HR → code plan platform, mis. `Starter=hr-starter,Pro=hr-pro:annual`. Kosong = langganan tidak diimpor, diatur di console |
| `PLATFORM_IMPORT_FREEZE` | `true` = membekukan perubahan identitas selama cutover (lihat 3.2) |

### 3.2 Langkah cutover

Semua langkah lewat `make`, dengan `<env>` = `dev`, `pdev`, atau `staging`. `ALL=1` untuk semua tenant, atau `TENANT=<slug|id>` untuk satu tenant.

| # | Langkah | Perintah | HR saat itu |
|---|---|---|---|
| 1 | **Latihan.** Export + dry run, perbaiki semua `ISSUE`, ulangi sampai bersih; lalu apply + link | `make <env>-import-list`<br>`make <env>-import-run ALL=1`<br>`make <env>-import-apply ALL=1` | Mandiri, normal |
| 2 | **Bekukan.** `PLATFORM_IMPORT_FREEZE=true`, restart app & worker | — | Mandiri; tulis akun/role/cabang/tenant/billing → `409 PLATFORM_IMPORT_FREEZE`. Login dan pekerjaan HR harian tetap jalan |
| 3 | **Impor final.** Bundle terbaru dikirim ke impor yang sama | `make <env>-import-run ALL=1`<br>`make <env>-import-apply ALL=1` | Beku |
| 4 | (opsional) Cek status | `make <env>-import-status ALL=1` | Beku |
| 5 | **Pindah mode.** `PLATFORM_ENABLED=true`, `PLATFORM_IMPORT_FREEZE=false` di API; `NUXT_PUBLIC_PLATFORM_ENABLED=true` di backoffice; restart app, worker, backoffice | — | Mode platform |
| 6 | **Uji.** Satu owner login di halaman login HR dengan password lamanya → harus masuk ke tenant **lama** dengan datanya | — | Mode platform |
| 7 | **Complete.** Platform menjadi sumber kebenaran; impor tidak bisa di-revert lagi | `make <env>-import-complete ALL=1` | Mode platform |

Langkah 1 boleh diulang berkali-kali sebelum complete. Apply ulang dengan bundle baru tetap mengisi company yang sama, dan link bersifat idempoten.

### 3.3 Batal

Sebelum langkah 7, platform admin bisa me-revert impor di console (company ditutup), lalu di HR:

```bash
make <env>-import-unlink TENANT=<slug> YES=1
```

Bila sudah di langkah 5, kembalikan juga `PLATFORM_ENABLED=false` dan restart. Setelah complete, tidak ada jalan kembali otomatis ke mode mandiri.

## 4. Hal yang perlu diperhatikan

**Sebelum mulai**

- Semua tenant pindah bersamaan. Tenant yang belum siap menahan seluruh cutover, atau dipindah ke deployment HR mandiri tersendiri.
- Plan platform tidak dibuat oleh impor. Buat dulu di console, lalu petakan lewat `PLATFORM_IMPORT_PLAN_MAP`.
- `PLATFORM_IMPORT_INSTANCE` tidak boleh berubah antara latihan, impor final, dan complete.
- File kerja `var/platform-import/` berisi hash password. Perlakukan seperti backup DB dan hapus setelah selesai.

**Yang ikut dan yang tidak**

| Ikut | Tidak ikut |
|---|---|
| Akun beserta password lama (hash Argon2id/bcrypt dipakai apa adanya) | Invoice, riwayat pembayaran, harga khusus, jumlah kursi lokal |
| Cabang (termasuk yang nonaktif) | Langganan `past_due` / `canceled` (diatur ulang di console) |
| Role custom dan assignment | Permission yang dikelola console (`users:*`, `roles:*`, `branch:write`, `billing:*`, `entitlement:manage`) |
| Langganan `active` / `trialing` dengan periode yang sama | Perubahan template role sistem di DB (`role_templates`); platform memakai definisi dari kode |
| | Role member yang masih `invited`; beri lewat console setelah aktivasi |

**Akun**

- Akun HR bersifat global. User yang ada di beberapa tenant dibuat di impor tenant pertama; di tenant berikutnya ia masuk sebagai `invited` dan harus menerima undangan. Role-nya tetap ikut.
- Bila semua owner sebuah tenant sudah punya akun dari tenant lain, impor ditolak `OWNER_NOT_ACTIVE`: jadikan member lain pemegang `tenant_admin`, atau minta platform admin mengimpor tenant itu (detail di runbook §5).
- Setiap tenant wajib punya minimal satu member `active` pemegang `tenant_admin` level tenant.

**Selama dan sesudah cutover**

- Selama freeze, pengguna tidak bisa menambah akun, mengubah role, cabang, tenant, atau langganan. Umumkan jadwalnya ke admin tenant.
- Setelah pindah mode, login dan reset password lewat platform. Password lama tetap berlaku.
- Tanpa tautan (link gagal atau dilewati), login pertama ke company itu membuat tenant HR baru yang **kosong**. Pastikan `import-apply` atau `import-link` sukses untuk semua tenant sebelum langkah 5.
- Apply menulis seluruh tenant dalam satu transaksi: gagal berarti tidak ada yang tertulis, dan mengulang dengan bundle yang sama aman.
