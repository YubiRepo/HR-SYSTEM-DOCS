<!-- 📁 integrations/platform/hasil-uji.md -->
# Hasil Uji: Integrasi HR System ke Platform Service (P7)

| | |
|---|---|
| **Tanggal** | 2026-12-02 |
| **Lingkungan** | platform-dev (HR API `:8112`, backoffice `:3133`, DB `hr_system_platform`), platform API `:8080`, console `:3331`, semua lewat HTTP di IP LAN `192.168.1.29` |
| **Versi** | HR API `platform-service-integration-1` (worktree `HR-SYSTEM-API-DEV-PLATFORM`), backoffice `26935e3`, platform `feat/hr-integration` |
| **Hasil** | **Lulus.** Uji P7 34/34, regresi P3 16/16, P4 9/9, P5 11/11, UI backoffice 5/5. Satu kekurangan HR ditemukan dan diperbaiki (lihat §3). |
| **Rencana** | [plan.md](plan.md) fase P7 |

## 1. Cara uji

Uji dijalankan lewat API (skrip Python) terhadap stack yang sedang berjalan, dengan data baru setiap kali: user, company, dan cabang diberi akhiran unik. Pemeriksaan sisi HR dibaca langsung dari database platform-dev. Tampilan backoffice diuji dengan browser headless (Playwright) memakai akun hasil uji.

Login ke HR memakai dua jalur:

- **SSO** seperti dari launcher console: `POST /auth/authorize` dengan token console, lalu `POST /auth/token-exchange` dengan PKCE (`redirect_uri` backoffice). Sesi HR yang terbentuk adalah sesi turunan sesi console.
- **Login langsung** ke solution `hr-system` untuk akun yang tidak lewat console (karyawan, admin cabang).

## 2. Skenario dan hasil

### 2.1 Pemilik membuat company dan membuka HR

| Pemeriksaan | Hasil |
|---|---|
| Launcher console (`/auth/apps`) memuat HR System dengan URL backoffice | Lulus |
| SSO console → HR menghasilkan token untuk company yang sama | Lulus |
| HR menerima token SSO; tenant dibuat otomatis dan ditautkan ke company | Lulus |
| Pemilik company memegang role HR Admin (`payroll:approve`, `employees:write`) | Lulus |

### 2.2 Cabang dan member dari console muncul di HR

| Pemeriksaan | Hasil |
|---|---|
| Dua cabang baru tersalin ke HR lewat webhook | Lulus, 1,2–2,3 detik |
| Member baru dengan role `branch_admin` dapat masuk HR dan tercatat sebagai anggota tenant | Lulus |

### 2.3 Admin cabang A tidak melihat data cabang B

Admin HR membuat satu karyawan di cabang A dan satu di cabang B. Member diberi `branch_admin` dengan scope cabang A.

| Pemeriksaan | Hasil |
|---|---|
| Daftar karyawan memuat karyawan cabang A | Lulus |
| Daftar karyawan tidak memuat karyawan cabang B | Lulus |
| Detail karyawan cabang B ditolak (403/404) | Lulus |
| Detail karyawan cabang A dapat dibuka | Lulus |

### 2.4 Karyawan dibuat dari HR, aktivasi, lalu hanya melihat data sendiri

| Pemeriksaan | Hasil |
|---|---|
| Karyawan dengan `create_account` membuat akun di platform dan mengembalikan tautan aktivasi | Lulus |
| Aktivasi lewat tautan, lalu login ke HR | Lulus |
| `GET /core-hr/me/employee` mengembalikan data karyawan itu sendiri | Lulus |
| Daftar karyawan ditolak 403; detail karyawan lain ditolak | Lulus |
| Menambah unit organisasi ditolak 403 | Lulus |

### 2.5 Member dikeluarkan atau company ditangguhkan

| Pemeriksaan | Hasil |
|---|---|
| Member dikeluarkan di console → token HR-nya ditolak 401 | Lulus, 1,0–1,5 detik |
| Status anggota tenant HR menjadi `removed` | Lulus, < 0,5 detik |
| Company ditangguhkan platform admin → token karyawan ditolak 401 | Lulus, 1,5 detik (sesudah perbaikan §3) |
| Company ditangguhkan → token HR pemilik ditolak 401 | Lulus |
| Company diaktifkan kembali → login HR baru diterima | Lulus |

### 2.6 Sesi HR berakhir bersama sesi console

| Pemeriksaan | Hasil |
|---|---|
| Logout console → token HR hasil SSO ditolak HR | Lulus, 2,0 detik |
| Token yang sama juga ditolak platform | Lulus |
| Ganti password di console → token HR ditolak | Lulus, 1,5 detik |

### 2.7 Dev utama dan staging tidak berubah

| Pemeriksaan | Hasil |
|---|---|
| Repo `HR-SYSTEM-API` dan `HR-SYSTEM-BACKOFFICE` tetap di `development` tanpa perubahan | Lulus |
| `.env` dev utama tidak mengaktifkan mode platform (`PLATFORM_ENABLED`, `NUXT_PUBLIC_PLATFORM_ENABLED`) | Lulus |
| platform-dev memakai DB `hr_system_platform`, port, dan project compose sendiri | Lulus |
| Kontainer DB platform-dev tidak memuat database dev utama maupun staging | Lulus |

### 2.8 Regresi fase sebelumnya

| Suite | Isi | Hasil |
|---|---|---|
| P3 | Login, pemetaan company → tenant, cabang, grant `company`/`branch`, akun lama tidak diambil alih lewat email belum terverifikasi, endpoint lokal ditolak `PLATFORM_MANAGED` | 16/16 |
| P4 | Akun karyawan (aktivasi, undangan akun yang sudah ada, kirim ulang undangan), offboarding mencabut akses | 9/9 |
| P5 | Webhook: ganti nama cabang/company, hapus cabang, cabut role, ganti nama user, tangguhkan member, semua pengiriman sukses, kiriman tanpa tanda tangan ditolak | 11/11 |
| UI (P7) | Login console → buka backoffice lewat SSO → nama company tampil → daftar karyawan memuat cabang A & B → logout console di tab lain → backoffice diarahkan kembali ke login console | 5/5 |

Skrip UI P6 dengan akun lama berhenti di halaman pilih company console, karena akun itu kini anggota dua company. Itu perilaku yang benar dan sudah diuji di P6 (pemilih company).

## 3. Temuan dan perbaikan

| # | Temuan | Perbaikan |
|---|---|---|
| T1 | Setelah company ditangguhkan, token karyawan masih diterima HR sampai cache sesi (`PLATFORM_SESSION_CACHE_SECONDS`, 30 detik) habis. Webhook `company.updated` hanya memperbarui nama tenant. | `platformapi.Client.ForgetCompany` membuang cache `/auth/me` semua sesi company itu; dipanggil dari webhook `company.updated`. Unit test `TestMe_ForgetCompany`. Kini ditolak dalam ±1,5 detik. |

Catatan tampilan yang ditemukan saat uji, berasal dari `development` dan tidak diubah di sini:

- Daftar karyawan menampilkan "0 row(s) in total" walaupun ada baris.
- Subjudul user di header menampilkan kode role (`tenant_admin`), bukan namanya.

## 4. Pemeriksaan sisi platform

| Butir plan platform | Hasil |
|---|---|
| Sesi solution hasil SSO berakhir bersama sesi console (logout, ganti password) | Lulus (§2.6). Pencabutan dari daftar sesi memakai jalur yang sama (`user.sessions_revoked`). |
| Platform admin membuka HR untuk company yang bukan tempatnya menjadi member | Ditolak 403 (perilaku sekarang). Dicatat sebagai batasan: dukungan operasional butuh impersonation, di luar plan ini. |
| Beban validasi | Selama ±15 menit seluruh suite: 421 request ke platform, puncak 194/menit (sebagian besar dari skrip uji). Dari HR: 54 `GET /auth/me` dan 36 `effective-permissions`. Latensi p50 2,8 ms, p95 69 ms. |
| Pesan error dapat diterjemahkan (`Accept-Language`) | Lulus untuk platform dan HR (`id`/`en`). |

## 5. Batasan yang tersisa

- Platform admin tidak dapat masuk HR atas nama company lain (butuh impersonation).
- Entitlement dan langganan HR belum dari platform; HR terdaftar sebagai solution `open`.
- Tenant dan akun HR lama belum dimigrasi (keputusan K2).
- Belum diuji di HTTPS, perangkat mobile, dan production.
- Pemeriksaan tipe dan lint backoffice masih memuat kesalahan lama dari `development` (bukan dari integrasi ini).

## 6. Menjalankan ulang

Skrip uji ada di luar repo (scratchpad sesi). Langkah manual yang setara:

1. Pastikan stack platform (`make dev-up`) dan platform-dev HR (`make pdev-up`) berjalan, katalog tersinkron (`make pdev-platform-sync`), dan webhook HR aktif di console.
2. Ikuti skenario §2 dengan akun baru: buat company di console, buka HR dari launcher, tambah cabang dan member, buat karyawan dari HR, lalu cabut akses dari console.
3. Periksa tabel `tenants`, `branches`, `tenant_members`, dan `users` di `hr_system_platform`, serta riwayat pengiriman webhook di console.
