<!-- 📁 integrations/platform/plan-entitlement.md -->
# Rencana: Entitlement HR dari Platform Service

| | |
|---|---|
| **Status** | **Selesai 2026-12-02.** E0–E6 dan kuota cabang (E-K2) selesai; hasil uji di [hasil-uji-entitlement.md](hasil-uji-entitlement.md). |
| **Tanggal** | 2026-12-02 |
| **Pemicu** | Integrasi identitas, company, dan otorisasi selesai ([plan.md](plan.md), [hasil-uji.md](hasil-uji.md)). HR masih membuat dan membaca langganan lokal, sehingga plan dan kuota belum mengikuti platform. |
| **Batas** | Tanpa migrasi data: tidak ada impor langganan lama dan tidak ada mode banding. Dev utama dan staging tetap memakai langganan lokal. |
| **Pasangan** | Sisi platform: `platform-service/docs/plan/hr-entitlement.md`. Pemetaan kemampuan: `platform-service/docs/plan/subscription-hr.md`. |

### Repo

| Tag | Path | Branch |
|---|---|---|
| `[HR-API]` | `/home/yubi/Data/projects/easy-hr/HR-SYSTEM-API-DEV-PLATFORM` (worktree) | `platform-service-integration-2` (E-K1) |
| `[HR-BO]` | `/home/yubi/Data/projects/easy-hr/HR-SYSTEM-BACKOFFICE-DEV-PLATFORM` (worktree) | `platform-service-integration-2` (E-K1) |
| `[PS]` | `/home/yubi/Data/projects/platform-service` | `main` |

Aturan kerja sama dengan [plan.md](plan.md): commit hanya bila diminta, migrasi dan seeder dijalankan user, setiap fase diakhiri test dan laporan.

---

## 1. Kondisi saat ini

- Semua pemeriksaan hak sudah lewat satu pintu, `entitlementgate.Resolver.ResolveEntitlement`, yang diimplementasikan modul `platform` dari tabel langganan lokal. Middleware `RequireBenefit` dan pemeriksaan `EnsureQuota` di core-hr, attendance, leave, payroll, dan auth tidak perlu diubah.
- Backoffice membaca `GET /api/v1/entitlement/me` di setiap layout untuk menyembunyikan menu, dan memiliki halaman langganan, plan, dan invoice.
- Di mode platform, tenant baru masih dibuatkan langganan lokal Free lewat `ProvisionTrialSubscription`. Worker tetap menjalankan job perpanjangan dan dunning.
- Katalog benefit dan plan berasal dari `entitlement_catalog_seeder`: 5 fitur, 4 kuota, plan Free/Starter/Pro/Enterprise.

## 2. Arsitektur target (mode platform)

```
Backoffice ──/entitlement/me──▶ HR API ──ResolveEntitlement──▶ adapter platform ──▶ GET .../entitlements (cache)
                                   │                                  ▲
                                   │                                  └── webhook entitlement.changed / next_change_at
                                   └── perubahan karyawan & mesin ──▶ PUT .../usage/{max_employees|max_devices}
Console ── pilih / ganti plan ──▶ Platform (langganan, trial, override, gate)
```

| Hal | Dev utama (`PLATFORM_ENABLED=false`) | Mode platform |
|---|---|---|
| Sumber hak | Langganan lokal | `GET /companies/{cid}/solutions/{sid}/entitlements` |
| Pilih / ganti plan | Backoffice | Console |
| Override | Backoffice operator | Console platform admin |
| Kuota akun (`max_users`) | Hitungan lokal | Kursi platform (`platform.members`) |
| Invoice dan pembayaran | Lokal | Tidak dipakai (E-K3) |

## 3. Fase

### E0 — Persiapan `[PS]` (oleh platform admin)

Langkah 1 dan 4 plan platform: tambah scope client HR `entitlements:read` dan `usage:write`, lalu tambah event webhook `entitlement.changed`, `subscription.*`, dan `usage.limit_reached`.

**Hasil (2026-12-02):** dijalankan lewat API dengan akun platform admin. Client `cli_0cc7acbb67ee41d01a2f4f57` kini memiliki 10 scope (ditambah `entitlements:read`, `usage:write`); token service dengan kredensial HR menerima kedua scope dan dapat membaca entitlement company (`access_mode: none`, tanpa benefit, karena katalog dan plan belum ada). Webhook HR kini berlangganan 21 jenis event: ditambah `entitlement.changed`, lima `subscription.*` (`created`, `updated`, `renewed`, `plan_changed`, `status_changed`), dan `usage.limit_reached`. Branch `platform-service-integration-2` dibuat dari `-1` di kedua worktree.

### E1 — Katalog benefit `[HR-API]`

- `cmd/platform-sync` juga mengirim `PUT /solutions/{id}/benefits/sync` dari katalog benefit HR. Versi katalog berupa hash isi, seperti sync permission.
- Kode tetap sama dengan kode HR. Pemetaan tipe ada di plan platform §2: fitur menjadi `boolean`/`any_true`; `max_employees` dan `max_devices` menjadi `integer`/`gauge`/`reported`; `max_branches` memakai `platform.branches` dan `max_users` memakai `platform.members`.
- Setelah sync, platform admin mengisi plan (plan platform §3).

**Hasil (2026-12-02):**

- Katalog benefit dipindah ke satu sumber, `platform/domain/entitlement/constant.BenefitCatalog`, dipakai seeder lokal dan sync. Paket baru `platform/infrastructure/entitlement/platformcatalog` membangun body `benefits/sync` (versi = hash isi; grup console per modul) dan `platformapi.Client.SyncBenefits` mengirimnya.
- `cmd/platform-sync` (`make pdev-platform-sync`) dan start API kini juga menyinkronkan benefit. Di start API, sync permission/role dan sync benefit berjalan sendiri-sendiri, sehingga gagal satu tidak menahan yang lain.
- Sync pertama membuat 9 benefit; sync ulang `changed=false`. Tipe di platform sesuai pemetaan (`max_users` → `platform.members`, `max_branches` → `platform.branches`).
- Plan diisi lewat API platform admin: Free (default, `flat` 0), Starter dan Pro (`per_unit` per karyawan, trial 14 hari, `self_service`; Pro unggulan), Enterprise (`custom`, tidak publik). Masing-masing tiga siklus: bulanan, triwulanan (−5%), tahunan (−15%). Nilai benefit sama dengan seeder HR; kuota 0 ditulis eksplisit.
- Test: `TestSync_Benefits` (klien), `TestBenefits_Mapping` (pemetaan dan versi stabil); paket `platformapi`, modul `platform`, `seeders`, dan `auth/infrastructure/platform` hijau.

### E2 — Adapter entitlement `[HR-API]`

- Implementasi `Resolver` baru, dipasang bila `PLATFORM_ENABLED=true`: tenant → company platform → `GET .../entitlements` dengan token service.
- Pemetaan ke `Snapshot`: `access_mode` apa adanya. Benefit `boolean` menjadi `Enabled = granted && value`. Benefit `integer` menjadi `Enabled = granted && value != 0`, dengan `Quota` dari `value` (`-1` bila unlimited).
- Cache per company di Redis dengan `revision` dan `ETag`. Cache dibuang oleh webhook `entitlement.changed` dan selalu dibaca ulang setelah `next_change_at`. Batas umur cache tetap ada (mis. 5 menit) sebagai jaring pengaman bila webhook hilang.
- Platform tidak dapat dihubungi: pakai cache terakhir paling lama sampai `next_change_at`. Tanpa cache, kembalikan 503 dan jangan menganggap akses penuh (E-K4).
- `GET /entitlement/me` dan `GET /entitlement/usage` dibaca dari adapter yang sama, dengan bentuk respons yang sama agar backoffice tidak berubah. `used` untuk `max_users` dan `max_branches` diambil dari respons platform.
- Kursi: penolakan platform `DOMAIN_SEAT_LIMIT_REACHED` saat membuat akun karyawan dipetakan ke `LIMIT_EXCEEDED` (402). `EnsureQuota(max_users)` lokal di mode platform memakai `used` dari platform, agar pesan muncul sebelum karyawan dibuat.
- `max_branches`: lihat E-K2 (dikerjakan setelah E6, lihat hasil E-K2).

**Hasil (2026-12-02):**

- Port `EntitlementSource` di `EntitlementQueries.compute`; di mode platform diisi adapter `platform/infrastructure/entitlement/platformsource` (`UsePlatformEntitlement`, dipasang di `cmd/api`). Gate, cek kuota, `/entitlement/me`, dan `/entitlement/usage` membaca platform tanpa perubahan di modul lain.
- Pemetaan: `boolean` aktif bila `granted` dan `true`; `integer` aktif bila `granted` dan bukan 0, nilainya jadi kuota (`-1` tanpa batas); akses `none` mematikan semua. Status dan akhir periode langganan ikut dipetakan. `used` kursi dan cabang dari platform ditampilkan di `/entitlement/usage`.
- Cache: Redis 60 detik yang sudah ada, kini juga tidak dipakai lewat `next_change_at` (`Entitlement.ValidUntil`). Dibuang oleh webhook `entitlement.changed`, `subscription.*`, `company.updated`, serta `company_member.*` dan `role_assignment.*` (pemakaian kursi). `ETag` tidak dipakai: isinya ikut berubah oleh pemakaian, sedangkan invalidasi lewat event sudah mencukupi.
- Platform mati: salinan terakhir di Redis dipakai paling lama sampai `next_change_at` (atau 24 jam bila tidak ada); tanpa salinan 503 `PLATFORM_UNAVAILABLE`. Gate kini meneruskan kode error resolver, bukan selalu 500.
- Kursi: cek awal lewat `POST .../entitlements/check` (dihitung platform saat dibaca), karena `used` di cache bisa tertinggal. Platform kini membedakan batas kursi (`SEAT_LIMIT_REACHED`) dari role ganda (`ERR_CONFLICT`); sebelumnya `AssignSystemRole` menelan keduanya sebagai "sudah punya role". Batas kursi dipetakan ke `LIMIT_EXCEEDED`.
- Pembuatan akun karyawan tetap *best-effort* (perilaku lama): karyawan dibuat, akun tidak. Respons kini memuat `account_error` (mis. batas akun paket), seperti `compensation_error`.
- Uji E2E (19/19): tanpa langganan `none` dan core-hr 402 `SUBSCRIPTION_INACTIVE`; langganan Free dari console terbaca ±1,5 detik, payroll 403 `FEATURE_NOT_IN_PLAN`; kursi ke-4 tanpa akun dan tanpa member platform baru; pemakaian akun 3/3 dari platform; override karyawan berlaku ±2 detik; ganti ke Pro membuka payroll ±2 detik; platform mati → salinan terakhir, lalu 503. Semua pengiriman webhook sukses.
- Test unit baru: `platformsource` (pemetaan, fallback, tenant tanpa company), `TestResolve_PlatformSource`, `TestResolveError_KeepsCode`, `TestEntitlementsAndCheck`, `TestIsSeatLimit`, `account_error` di `create_employee_test`, invalidasi di `TestWebhook_Apply`.
- **Sementara sampai E4:** company platform-dev tanpa langganan tidak dapat memakai HR (`none`), karena gate dan `auto_subscribe` baru dinyalakan di E4. Company uji perlu berlangganan lewat console; suite regresi P3–P7 dijalankan ulang setelah E4.

### E3 — Laporan pemakaian `[HR-API]`

- `max_employees` (karyawan aktif) dan `max_devices` (mesin terdaftar) dilaporkan sebagai gauge lewat `PUT .../usage/{benefitCode}` setelah perubahan: buat, impor, offboarding, aktifkan kembali karyawan; daftar dan hapus mesin.
- Laporan dikirim setelah commit lewat antrean worker, bukan di jalur request. `idempotency_key` = tenant + benefit + waktu hitung, `occurred_at` = waktu hitung, sehingga laporan lama yang terlambat diabaikan platform.
- Job worker berkala (mis. per jam) melaporkan ulang semua tenant platform sebagai rekonsiliasi.
- Penegakan kuota tetap lokal (`EnsureQuota` menghitung dari DB HR terhadap batas dari adapter). Platform hanya menampilkan pemakaian.

**Hasil (2026-12-02):**

- Paket `platform/infrastructure/entitlement/platformusage`: `Reporter` mengirim `max_employees` (karyawan `is_active`) dan `max_devices` (mesin `active`) lewat `platformapi.Client.ReportGauge` (`PUT .../usage/{code}`), dengan `idempotency_key` per laporan dan `occurred_at` = waktu hitung. Hitungan memakai `EntitlementQueries.CurrentUsage` yang sudah ada.
- Pemicu langsung tidak menyisipkan kode di setiap use case, karena core-hr tidak menerbitkan event dan status karyawan berubah lewat banyak jalur. Middleware (mode platform) memanggil `Touch(tenant)` setelah request tulis yang sukses di `/api/v1/core-hr/` atau `/api/v1/attendance/devices`; laporan dikirim 3 detik kemudian, satu laporan untuk semua tulis dalam jendela itu (mis. impor).
- Rekonsiliasi berjalan **di proses API** (1 menit setelah start, lalu tiap jam) untuk semua tenant yang tertaut, bukan di worker seperti rencana awal: worker belum memakai mode platform, dan laporan gauge absolut sehingga duplikat antar replika aman. Ini menutup perubahan dari job latar (impor, tanggal keluar).
- Daftar tenant platform: `PlatformLinkRepository.ListLinkedTenants`.
- Uji E2E (5/5): 3 karyawan baru terlihat di platform ±3 detik; mesin didaftarkan → 1, dinonaktifkan → 0 (±3 detik); karyawan dinonaktifkan langsung di DB (meniru job latar) terlihat setelah rekonsiliasi pertama; `/entitlement/usage` HR tetap dari hitungan lokal. Log: rekonsiliasi 14 tenant tanpa gagal.
- Test unit: `platformusage` (hanya gauge milik HR, tenant tak tertaut dilewati, debounce, rekonsiliasi, middleware hanya untuk tulis sukses di prefiks) dengan `-race`; `ReportGauge` di `TestEntitlementsAndCheck`.

### E4 — Langganan lokal dimatikan di mode platform `[HR-API]`

- Provisioning tenant dari platform tidak lagi memanggil `ProvisionTrialSubscription`.
- Endpoint langganan, plan, override, invoice, dan pembayaran (self-service dan operator) ditolak `PLATFORM_MANAGED`, kecuali `GET /entitlement/me` dan `GET /entitlement/usage`.
- Job perpanjangan, trial, dan dunning tidak memproses tenant platform.
- Permission `entitlement:manage` dan `billing:*` tidak lagi disinkron ke platform (dikelola console lewat `subscription.manage`), seperti `users:*` di P3. `entitlement:read` tetap, untuk halaman pemakaian.
- Gate HR dinyalakan platform admin (langkah 5 plan platform). Company yang belum berlangganan otomatis mendapat Free saat masuk HR.

**Hasil (2026-12-02):**

- Provisioning tenant platform (`ExternalSubscription`) tidak membuat langganan lokal; tenant langsung `active`.
- Guard `PLATFORM_MANAGED`: `/api/v1/billing` dan semua `/api/v1/entitlement/*` kecuali `GET /me` dan `GET /usage`. `/api/v1/platform/*` sudah tertutup sejak P3.
- Job perpanjangan, trial berakhir, dan dunning memfilter tenant platform di query (`ListDueForRenewal`, `ListEndedTrials`, `ListOverdue`). Di platform-dev query perpanjangan kini melewati 14 langganan lokal lama milik tenant platform (dibuat sebelum E4); tanpa filter keempat belas itu akan diperpanjang dan ditagih lokal. Dev utama tidak terpengaruh.
- `entitlement:manage`, `billing:read`, `billing:write` tidak lagi disinkron (`consoleManaged`); di platform menjadi `deprecated` dan role sistem diperbarui. `entitlement:read` tetap.
- Gate (langkah 5 plan platform): pratinjau 14 company pemakai, 9 tanpa langganan; ke-9 didaftarkan ke Free lewat `enroll` (uji kering lalu nyata, tanpa gagal), lalu `access_mode = subscription` dan `auto_subscribe` dinyalakan. Tidak ada company yang terblokir.
- Uji E2E (17/17): company baru membuka HR lewat SSO → otomatis Free, tenant tanpa langganan lokal dan `active`; endpoint langganan/billing lokal 403, `/entitlement/me` dan `/usage` 200; HR Admin tanpa `entitlement:manage`/`billing:*`; langganan dihentikan platform admin → HR 402 `SUBSCRIPTION_INACTIVE` ±0,5 detik dan SSO 403 `SUBSCRIPTION_REQUIRED`; berlangganan lagi dari console → SSO diterima.
- Regresi dengan gate menyala: P3 16/16, P4 9/9, P5 11/11, P7 34/34, E3 5/5. Skrip P3 dan P7 kini berlangganan Pro sebelum membuka HR, karena kursi Free (3) lebih kecil dari jumlah member yang dipakai uji; penolakannya (`SEAT_LIMIT_REACHED`) adalah perilaku yang benar.
- Test unit: guard (`TestBlockLocalIdentityEndpoints`), katalog (`consoleManaged`), provisioning tanpa langganan lokal.

### E5 — Backoffice `[HR-BO]`

- Halaman langganan dan plan diganti ringkasan dari `/entitlement/me` (plan, status, trial, pemakaian) dengan tombol **Kelola langganan di console** (`/companies/{companyId}/subscriptions`). Halaman invoice disembunyikan.
- Pesan `LIMIT_EXCEEDED`, `FEATURE_NOT_IN_PLAN`, dan `SUBSCRIPTION_READ_ONLY` memberi tautan ke halaman langganan console.
- Callback SSO yang mendapat 403 `SUBSCRIPTION_REQUIRED` menampilkan halaman penjelasan dengan tautan console, bukan error mentah.
- Halaman operator plan, benefit, dan langganan lintas tenant tetap disembunyikan (K4).

**Hasil (2026-12-02):**

- API: `/entitlement/me` di mode platform memuat `plan_name` (dari `GET /plans/{id}` platform, di-cache 10 menit) dan `trial_ends_at`. Respons buat karyawan memuat `account_error_code` (mis. `LIMIT_EXCEEDED`) di samping `account_error`.
- `useMyBilling`: di mode platform tidak memanggil `/entitlement/subscription`, `/entitlement/plans`, `/billing/*`; `subscription` dibentuk dari `/entitlement/me`, sehingga ringkasan company (plan dan status) berjalan tanpa diubah.
- Tab Tagihan: plan, status, akhir periode, dan trial dari platform; tombol **Kelola langganan di console** (`/companies/{id}/subscriptions`); pemberitahuan bahwa langganan dikelola di console; fitur dan kuota dengan pemakaian (akun dan cabang dihitung platform). Siklus, kursi, tarif, invoice, pembayaran, ganti plan, dan pilihan trial lokal disembunyikan. Peringatan akses `read_only`/`none` diberi tombol ke console.
- `notifyPlanLimit` (dipanggil `useApiClient`): `LIMIT_EXCEEDED`, `FEATURE_NOT_IN_PLAN`, `SUBSCRIPTION_READ_ONLY`, `SUBSCRIPTION_INACTIVE` di mode platform memunculkan satu toast **Batas plan langganan** dengan tombol ke console (sekali per kode per 15 detik); pesan layar asal tetap tampil. Buat karyawan yang akunnya tidak dibuat menampilkan peringatan `account_error`.
- SSO saat company tidak berlangganan sudah ditangani console (`/authorize` menampilkan tombol ke halaman langganan), sehingga callback backoffice tidak diubah.
- Uji UI (5/5, akun Free dengan kursi penuh): SSO ke backoffice; ringkasan menampilkan plan Free; tab Tagihan menampilkan Free, tombol console dengan tautan tepat, tanpa bagian invoice; kuota akun 3/3; halaman payroll memunculkan toast batas plan dengan tombol console. Tidak ada panggilan ke endpoint langganan/billing yang ditutup.
- Typecheck backoffice 113 error, sama persis dengan sebelum E5; lint file yang diubah hanya 2 error lama (`err: any`).
- Catatan: nama kuota tampil dalam bahasa Inggris ("Active Employees") karena katalog benefit HR berbahasa Inggris sejak awal.

### E6 — Uji ujung ke ujung

1. Company baru membuka HR → otomatis Free; menu payroll dan absensi tersembunyi; endpoint payroll 403 `FEATURE_NOT_IN_PLAN`.
2. Karyawan ke-16 di Free ditolak 402 `LIMIT_EXCEEDED`; console menampilkan pemakaian 15/15.
3. Akun ke-4 di Free ditolak (kursi platform) dengan pesan HR.
4. Pemilik memilih Pro di console (trial) → HR membuka payroll tanpa menunggu cache.
5. Override platform admin (mis. karyawan 20 di Free) → berlaku di HR; override berakhir → kembali.
6. Langganan dibatalkan / masa tenggang habis → `read_only` (tulis 402) lalu `none`.
7. Company ditangguhkan → paling tinggi `read_only`.
8. Platform API mati sebentar → HR memakai cache; tanpa cache 503, bukan akses penuh.
9. Dev utama tidak berubah; regresi P3–P7 lulus.

Hasil dicatat di `integrations/platform/hasil-uji-entitlement.md`.

**Hasil (2026-12-02):** E6 34/34 dan seluruh regresi (P3–P7, E3, E4, UI P7, UI E5) lulus. Lima temuan selama E0–E6 sudah diperbaiki (ringkasan di [hasil-uji-entitlement.md](hasil-uji-entitlement.md) §3). Penegakan `max_branches` (E-K2) dikerjakan sesudahnya:

**Hasil E-K2 (2026-12-02):**

- `careerpath.BranchSlots`: cabang yang sudah punya karyawan aktif selalu boleh; menempatkan karyawan di cabang yang belum terpakai memanggil `EnsureQuota(max_branches, terpakai, 1)`. Karyawan yang dipindah tidak dihitung di cabang asalnya. Hitungan lewat `PostgresEmployeeRepository.BranchUsage` (satu query).
- Dipasang di buat karyawan (juga impor) dan `Applier.Apply` saat cabang berubah (mutasi langsung, persetujuan, mutasi terjadwal). Hanya di mode platform (`corehr.Module.EnforceBranchQuota`); di mode lokal batas cabang tetap ditegakkan saat cabang dibuat.
- **Temuan T6:** worker belum memakai mode platform, padahal impor karyawan dan mutasi terjadwal berjalan di sana. Akibatnya impor tenant platform ditolak per baris ("no active subscription") dan `create_account` akan membuat akun lokal. `cmd/worker` kini memasang sumber entitlement platform (dengan Redis), akun platform, dan kuota cabang di mode platform.
- Uji E2E 9/9 (buat karyawan, mutasi, impor dengan akun platform); regresi P4, P7, E6 lulus. Test unit `TestBranchSlots`, `TestCreateEmployee_BranchSlotRefused_NothingSaved`.

---

## 4. Di luar plan ini

| Bagian | Alasan |
|---|---|
| Migrasi langganan dan tenant HR lama | Tidak ada migrasi data (K2) |
| Invoice, pembayaran, dunning, prorata di mode platform | Billing platform ditunda |
| Harga khusus Enterprise sebagai perhitungan | Hanya `custom_price` informasi |
| Penghapusan kode langganan lokal | Masih dipakai dev utama dan staging |

## 5. Keputusan terbuka

| # | Pertanyaan | Usulan |
|---|---|---|
| E-K1 ✓ | Branch kerja | Branch baru `platform-service-integration-2` dari `-1`, di worktree yang sama |
| E-K2 ✓ | `max_branches` di mode platform: ditegakkan HR, atau hanya ditampilkan? | Ditegakkan saat menempatkan karyawan: cabang dihitung terpakai bila punya karyawan aktif; menempatkan karyawan di cabang yang belum terpakai ditolak bila cabang terpakai sudah mencapai batas. Pembuatan cabang di console tetap bebas. |
| E-K3 ✓ | Invoice dan pembayaran lokal di mode platform | Dimatikan; belum ada penagihan untuk tenant platform sampai billing platform ada |
| E-K4 ✓ | Platform tidak dapat dihubungi tanpa cache | 503 untuk semua route ber-gate (baca dan tulis), bukan akses penuh |
| E-K5 ✓ | Plan Enterprise | Tidak publik; dipasang platform admin di console, company dapat mengajukan lewat pengajuan plan |
