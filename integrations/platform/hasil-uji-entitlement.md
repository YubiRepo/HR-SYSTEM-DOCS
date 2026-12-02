<!-- 📁 integrations/platform/hasil-uji-entitlement.md -->
# Hasil Uji: Entitlement HR dari Platform Service (E6)

| | |
|---|---|
| **Tanggal** | 2026-12-02 |
| **Lingkungan** | platform-dev (HR API `:8112`, backoffice `:3133`, DB `hr_system_platform`), platform API `:8080`, console `:3331`, HTTP di IP LAN `192.168.1.29` |
| **Versi** | HR API `0ab9405`, backoffice `d93b33c` (branch `platform-service-integration-2`), platform `main` `51ba3f8` |
| **Keadaan platform** | Solution `hr-system` `access_mode = subscription`, `auto_subscribe` menyala; plan Free (default), Starter, Pro, Enterprise |
| **Hasil** | **Lulus.** Uji E6 34/34; regresi P3 16/16, P4 9/9, P5 11/11, P7 34/34, E3 5/5, E4 17/17; UI P7 5/5, UI E5 5/5. |
| **Rencana** | [plan-entitlement.md](plan-entitlement.md) fase E6 |

## 1. Cara uji

Skrip Python lewat API terhadap stack yang berjalan, dengan user dan company baru setiap kali. Keadaan HR dibaca dari `hr_system_platform`, keadaan platform dari API dan, untuk masa tenggang, dari database platform. Dua skenario yang bergantung pada waktu (masa tenggang, override berjangka) dibuat dengan memajukan tanggal lewat SQL atau memberi masa berlaku puluhan detik, lalu menunggu HR membaca ulang sendiri tanpa event. Tampilan backoffice diuji dengan Playwright.

## 2. Skenario dan hasil

### 2.1 Langganan otomatis di ketiga jalur masuk

| Pemeriksaan | Hasil |
|---|---|
| SSO dari console untuk company baru → langganan Free dibuat | Lulus |
| Login HR langsung dengan satu company → Free, token ber-company | Lulus |
| Login HR dengan dua company (tanpa company) lalu ganti company di HR → company kedua Free | Lulus |

### 2.2 Free: fitur, karyawan, dan kursi

| Pemeriksaan | Hasil |
|---|---|
| `/entitlement/me`: plan Free, fitur hanya `core_hr` | Lulus |
| Payroll dan absensi 403 `FEATURE_NOT_IN_PLAN` | Lulus |
| Akun karyawan ke-1 dan ke-2 dibuat (kursi 2–3 dari 3, pemilik memakai satu) | Lulus |
| Akun ke-3 (kursi ke-4): karyawan tersimpan, akun tidak, `account_error_code` `LIMIT_EXCEEDED`, tanpa member platform baru | Lulus |
| Karyawan ke-16 ditolak 402 `LIMIT_EXCEEDED` | Lulus |
| Console menampilkan karyawan 15/15 dan akun 3/3 | Lulus, ±3 detik |

### 2.3 Override berjangka

| Pemeriksaan | Hasil |
|---|---|
| Platform admin memasang karyawan 20 berlaku 25 detik → terbaca HR | Lulus, segera (webhook) |
| Karyawan ke-16 diterima selama override | Lulus |
| Override berakhir → kuota kembali 15 tanpa event, lewat `next_change_at` | Lulus, ±24 detik |
| Karyawan ke-17 ditolak lagi | Lulus |

### 2.4 Ganti plan dari console

| Pemeriksaan | Hasil |
|---|---|
| Pemilik mengganti ke Pro di console → payroll terbuka di HR | Lulus, ±2 detik |
| `/entitlement/me`: plan Pro, karyawan 500, akun 50 | Lulus |
| Akun karyawan baru dibuat lagi | Lulus |

### 2.5 Masa tenggang dan berakhirnya langganan

Langganan dibuat `past_due` dengan akhir periode tepat sebelum batas tenggang (168 jam), lalu sebelum batas baca saja (720 jam).

| Pemeriksaan | Hasil |
|---|---|
| Dalam masa tenggang: akses `full` | Lulus |
| Tenggang habis → HR `read_only` sendiri lewat `next_change_at` | Lulus, ±20 detik |
| `read_only`: baca 200, tulis 402 `SUBSCRIPTION_READ_ONLY` | Lulus |
| Batas baca saja habis → HR menolak | Lulus: 402 `SUBSCRIPTION_INACTIVE`, lalu 401 setelah sesi company dilepas platform |
| Worker platform menandai langganan `expired` dan mengirim `entitlement.changed` | Lulus |
| Company berlangganan lagi dari console → sesi HR baru diterima | Lulus |

### 2.6 Company ditangguhkan

| Pemeriksaan | Hasil |
|---|---|
| Entitlement company di platform menjadi `read_only` | Lulus |
| Token HR company itu ditolak 401 (sesi dilepas dari company) | Lulus |

Akses tulis untuk company yang ditangguhkan dengan demikian lebih ketat dari `read_only`: platform tidak lagi menerima sesinya.

### 2.7 Platform tidak dapat dihubungi

| Pemeriksaan | Hasil |
|---|---|
| Platform API dimatikan, cache HR dihapus → hak dari salinan terakhir, core-hr 200 | Lulus |
| Salinan terakhir juga dihapus → 503 `PLATFORM_UNAVAILABLE`, bukan akses penuh | Lulus |

### 2.8 Dev utama

Repo `HR-SYSTEM-API` dan `HR-SYSTEM-BACKOFFICE` tetap di `development` tanpa perubahan, dan `.env` keduanya tidak mengaktifkan mode platform.

### 2.9 Regresi dan tampilan

| Suite | Hasil |
|---|---|
| P3 identitas, P4 akun karyawan, P5 webhook, P7 E2E integrasi | 16/16, 9/9, 11/11, 34/34 |
| E3 laporan pemakaian, E4 langganan lokal mati dan gate | 5/5, 17/17 |
| UI P7 (SSO, data cabang, logout console) | 5/5 |
| UI E5 (ringkasan, tab Tagihan, kuota, toast batas plan) | 5/5 |

Skrip P3 dan P7 berlangganan Pro sebelum membuka HR, karena kursi Free (3) lebih kecil dari jumlah member yang mereka pakai.

## 3. Temuan selama E0–E6

| # | Fase | Temuan | Perbaikan |
|---|---|---|---|
| T1 | E2 | Batas kursi dan role ganda sama-sama `409 ERR_CONFLICT`; HR menganggap keduanya "role sudah ada" | Platform: `error_code` `SEAT_LIMIT_REACHED`. HR: dipetakan ke `LIMIT_EXCEEDED` |
| T2 | E2 | `used` kursi di cache HR tertinggal sampai 60 detik, sehingga cek awal meloloskan kursi ke-4 | Cek kursi lewat `entitlements/check` (dihitung platform saat dibaca); cache juga dibuang oleh event member dan role |
| T3 | E2 | Gagal membuat akun karyawan hanya tercatat di log | Respons memuat `account_error` dan `account_error_code`; backoffice menampilkannya |
| T4 | E4 | Job perpanjangan HR akan memproses 14 langganan lokal lama milik tenant platform | Query job memfilter tenant platform |
| T5 | E5 | Ringkasan company memanggil `/entitlement/subscription` yang ditutup di mode platform | `/entitlement/me` memuat `plan_name` dan `trial_ends_at`; `useMyBilling` membentuk ringkasan darinya |

## 4. Beban ke platform

Selama ±15 menit E6 dan seluruh regresi, dari HR: 66 `GET .../entitlements`, 93 `POST .../entitlements/check` (satu per pembuatan akun), 108 laporan gauge (`max_employees`, `max_devices`). Latensi endpoint entitlement dan usage di platform: p50 2,2 ms, p95 7,3 ms, maks 23 ms. Sebagian besar `GET .../usage` berasal dari polling skrip uji.

## 5. Batasan yang tersisa

- Nama benefit tampil dalam bahasa Inggris (katalog HR berbahasa Inggris sejak awal).
- **Kuota cabang (`max_branches`) belum ditegakkan di mode platform.** Keputusan E-K2 (menolak penempatan karyawan di cabang yang belum terpakai bila batas tercapai) sudah disetujui tetapi belum diimplementasikan; saat ini kuota cabang hanya ditampilkan. Jalurnya: buat karyawan, impor, dan mutasi cabang.
- Rekonsiliasi pemakaian berjalan di proses API, bukan worker; perubahan dari job latar terlihat di console paling lama satu jam kemudian.
- Billing, invoice, dan pembayaran untuk tenant platform belum ada (menunggu billing platform).
- Belum diuji di HTTPS, mobile, dan production; tenant dan langganan HR lama belum dimigrasi.
