# Backoffice dua bahasa (Inggris + Indonesia)

## Context

Teks backoffice saat ini ditulis langsung di kode: mayoritas Inggris, sebagian masih Indonesia (71 file terdeteksi, termasuk komentar), dan `<html lang>` selalu `id`. Belum ada i18n. Tujuannya: user bisa memilih **English / Bahasa Indonesia** di seluruh backoffice, termasuk pesan error API.

Keputusan user:
- **Cakupan:** semua halaman, bertahap per modul.
- **Default:** ikut bahasa browser, fallback Inggris.
- **Error API:** API mengikuti `Accept-Language`.

Ukuran: ±290 file Vue, perkiraan kasar ±4.500 teks unik (belum termasuk template literal), 711 baris `toast.add`. Di API: 1.740 pemanggilan `kernel.WrapMsg`, ±1.185 literal unik.

## Desain frontend (HR-SYSTEM-BACKOFFICE)

**Library:** `@nuxtjs/i18n` (vue-i18n), versi dipin setelah dicek kompatibel dengan Nuxt 4.5. `pnpm-lock.yaml` ikut diperbarui karena Dockerfile memakai `--frozen-lockfile`. `package.json`/lockfile diubah lewat `make dev-pnpm` (pnpm tidak ada di host).

**Konfigurasi** (`nuxt.config.ts`): `strategy: 'no_prefix'` (URL tidak berubah), lazy load, fallback `en`, pilihan disimpan di cookie `hr_locale` supaya SSR langsung merender bahasa yang benar. Tanpa cookie: baca `Accept-Language` (server) / `navigator.languages` (client).

**Kamus:** `i18n/locales/{en,id}/<modul>.json` (`common`, `nav`, `auth`, `ess`, `hrSetting`, `employee`, `attendance`, `leave`, `payroll`, `approval`, `billing`, `platform`, `settings`, `recruitment`, `performance`). Inggris adalah sumber; key semantik (`leave.requests.submit`). Kata umum (Save, Cancel, Refresh, status) hanya di `common`.

**Pola migrasi:**
- Template: `{{ $t('…') }}`, `:label="$t('…')"`. Script: `const { t } = useI18n()` diambil saat setup, bukan setelah `await`.
- Kolom tabel, opsi select, menu, dan skema Zod menjadi `computed`, agar berubah tanpa reload.
- Konstanta label tingkat modul (`runStatusLabel`, `ATTENDANCE_STATUS_META`, `STATUS_LABEL`, dll.) menyimpan **key**, diterjemahkan saat render. Tidak memanggil `t` di module scope (bocor antar-request di SSR).
- `definePageMeta` `title`/`breadcrumb` berisi key; `useBreadcrumbs.ts` menerjemahkannya.
- Perbandingan logika memakai value/kode, bukan label. 5 kandidat perbandingan string ditinjau lebih dulu.
- Jamak dan sisipan memakai parameter/plural vue-i18n, bukan sambung string.

**Format:** composable baru `useFormat()` untuk tanggal, bulan, dan angka, menggantikan `'en-GB'`/`'en-US'`/`'id-ID'` yang tersebar di 49 file. Formatter di `app/utils/index.ts` yang bergantung bahasa (`formatDateLabel`, `formatDateRangeLabel`, `formatPeriodLabel`) pindah ke sana. Uang tetap `Rp 1.000.000` di kedua bahasa; input tanggal tetap dd/mm/yyyy.

**Integrasi:**
- `app/app.vue`: `<UApp :locale>` memakai `en`/`id` bawaan Nuxt UI, `lang` HTML dinamis.
- Pemilih bahasa di `UserMenu.vue` (semua portal) dan di `layouts/auth.vue` (sebelum login).
- `useApiClient.ts` (`rawEnvelope`, `rawBlob`) dan tiga `$fetch.raw` langsung (`usePayrollRuns`, `usePayrollReports`, `usePayrollPayments`) mengirim `Accept-Language`.
- `useWebPush.ts`: `browserLocale()` diganti bahasa pilihan; ganti bahasa mendaftarkan ulang device agar notifikasi ikut (API sudah mendukung `locale`).
- `leaveErrors.ts`: teks pindah ke kamus.

**Penjaga:** `scripts/check-i18n.mjs` (key en/id sama, parameter sama, key yang dipakai ada) dan `@intlify/eslint-plugin-vue-i18n` `no-raw-text`, diaktifkan sebagai error per folder yang sudah selesai.

## Desain API (HR-SYSTEM-API)

Pesan Inggris di kode menjadi key kamus, sehingga 1.580 pemanggilan literal tidak perlu diubah.

- Paket baru `internal/shared/i18n`: parse `Accept-Language` (dengan q-value), katalog `id` per modul, `Translate(lang, message)`. Pesan tanpa terjemahan jatuh ke teks aslinya. Pakai pola `catalog.ParseLang` dari modul notification.
- Middleware bahasa di `cmd/api/main.go` sebelum `ErrorHandler`; response menambah `Vary: Accept-Language`.
- Terjemahan dilakukan di `internal/shared/respond` (`body`), sehingga `httperror.Handle`, rate limit, dan middleware auth ikut tercakup.
- Pesan berparameter (66 `fmt.Sprintf`, 9 sambungan string): tambah `kernel.WrapMsgf(code, err, format, args...)` yang menyimpan format + args; `AppError.Message` tetap terisi Inggris. Situs itu dipindah ke `WrapMsgf`.
- `ErrCodeInternal`: satu teks umum dalam bahasa Indonesia, tanpa katalog per pesan.
- Literal Indonesia yang ada diubah ke Inggris dan dipindah ke katalog; `details` validator diterjemahkan per tag.
- Tes Go mengumpulkan literal `WrapMsg`/`WrapMsgf` lewat AST dan gagal bila modul yang sudah selesai punya pesan tanpa terjemahan.

Kode error, status HTTP, dan bentuk envelope **tidak berubah**. Tidak ada migrasi database.

**Dampak perlu diketahui:** client tanpa `Accept-Language` mendapat Inggris, termasuk "Data yang dikirim tidak valid." yang sekarang selalu Indonesia. Aplikasi mobile yang mengirim `Accept-Language: id` otomatis mendapat Indonesia.

## Di luar cakupan

Data dari database (nama jenis cuti, common code, nama komponen gaji, isi yang diketik user), email, file yang dibuat API (PDF slip gaji, Excel), data mock di recruitment/performance, dan teks push notification (katalognya sudah dua bahasa).

## Urutan kerja

| Tahap | Isi |
|---|---|
| 0 | Fondasi frontend: modul, kamus, `useFormat`, pemilih bahasa, `Accept-Language`, web push, checker |
| 1 | Fondasi API: `shared/i18n`, middleware, `WrapMsgf`, pesan validasi/umum, tes katalog |
| 2 | Komponen bersama (`App*`, select, filter, inbox approval), sidebar, breadcrumb, auth, `error.vue` |
| 3 | ESS + akun |
| 4 | HR Setting, employee, core-hr + katalog API core-hr, auth, approval |
| 5 | Attendance + leave + katalog API-nya |
| 6 | Payroll + katalog API-nya |
| 7 | Platform, billing, entitlements, settings, landing + katalog API platform, notification |
| 8 | Recruitment, performance, sisa; `no-raw-text` error untuk seluruh `app/` |
| 9 | Dokumentasi |

- Setiap tahap berdiri sendiri dan aplikasi tetap bisa dipakai; teks yang belum dimigrasi tampil seperti sekarang.
- Satu commit per tahap per repo di branch `development` yang sedang aktif, tanpa push.
- Terjemahan ditulis oleh saya; istilah HR yang punya padanan resmi memakai istilah Indonesia (cuti, lembur, slip gaji, BPJS, PPh 21). Daftar istilah ditulis di tahap 0 agar konsisten.
- Laporan hanya di akhir. Pekerjaan sebesar ini kemungkinan melewati beberapa sesi; kemajuan dicatat di dokumen tahap 9 yang dibuat sejak tahap 0.

**Dokumentasi:** `HR-SYSTEM-DOCS/plans/2026-11-29-backoffice-dua-bahasa.md` (desain, daftar istilah, kemajuan) dan bagian "UI text" di `HR-SYSTEM-BACKOFFICE/CLAUDE.md` diganti menjadi "semua teks lewat i18n, en + id wajib". Memory terkait diperbarui. Jalankan `graphify update .` di kedua repo kode.

## Verifikasi

Tiap tahap:
- Backoffice: `make dev-lint`, `make dev-typecheck`, `node scripts/check-i18n.mjs`, `pnpm build` di container.
- API: `go build ./...`, `go vet ./...`, `go test ./...`.

End-to-end di browser:
1. Tanpa cookie, browser `id` lalu `en`: halaman login memakai bahasa yang benar sejak HTML pertama, tanpa hydration warning.
2. Ganti bahasa di menu user: sidebar, breadcrumb, tabel, filter, form, toast, dan tanggal berubah tanpa reload; isian form tidak hilang; tetap sama setelah refresh.
3. Dua request SSR bersamaan dengan bahasa berbeda tidak saling bercampur.
4. `curl` endpoint yang gagal dengan `Accept-Language: id`, `en`, `fr`, dan tanpa header: `code` sama, hanya `message` yang berbeda.
5. Cek lebar teks Indonesia di ESS ukuran ponsel (bottom nav, tombol, badge).
6. Ganti bahasa pada browser dengan push aktif: `locale` device di API ikut berubah.

## Daftar istilah

| English | Indonesia |
|---|---|
| Employee | Karyawan |
| Leave / Leave balance | Cuti / Saldo cuti |
| Overtime | Lembur |
| Attendance | Kehadiran |
| Clock in / Clock out | Absen masuk / Absen pulang |
| Payslip | Slip gaji |
| Approval / Approve / Reject | Persetujuan / Setujui / Tolak |
| Branch | Cabang |
| Request | Pengajuan |
| Employee Self-Service | Layanan Mandiri |
| Payroll, BPJS, PPh 21, shift | tetap |

## Kemajuan

- [x] Tahap 0: fondasi frontend (`no-raw-text` ESLint belum diaktifkan; formatter lain yang memakai locale tertulis dipindah bersama modulnya)
- [x] Tahap 1: fondasi API + seluruh pesan `internal/shared`
- [x] Tahap 2: komponen bersama, sidebar, breadcrumb, auth, inbox notifikasi dan persetujuan, `error.vue`
- [x] Tahap 3: ESS + akun, termasuk toast `useAttendanceRecords`, `useLeaveRequests`, `useOvertimeRequests`, `useEmployeeExport`
- [x] Tahap 4a batch 1-3: komponen core-hr + composable-nya, halaman employee, riwayat impor, HR Setting (organizations, positions, job-grades, custom-fields, approval-policies)
- [x] Tahap 4b: katalog API core-hr, auth, approval
- [x] Tahap 5a: frontend cuti (overview, pengajuan, saldo, kalender, HR Setting jenis cuti)
- [x] Tahap 5b: frontend kehadiran (catatan harian, lembur, rekap, kalender, simulasi, HR Setting kehadiran). `devices.vue`, `enrollment.vue`, `useAttendance` adalah mock tanpa menu: dilewati
- [x] Tahap 5c: katalog API attendance dan leave
- [x] Tahap 6a: frontend payroll (komponen gaji, struktur, jadwal, pajak/BPJS, kompensasi, proses, pembayaran, slip gaji, periode, laporan). `adjustments.vue`, `loans.vue`, `usePayroll` adalah mock tersembunyi: dilewati
- [x] Tahap 6b: katalog API payroll
- [x] Tahap 7a: frontend platform (ringkasan, tenant, billing, paket & entitlement, akses, audit, pengaturan)
- [x] Tahap 7b: frontend settings perusahaan, dasbor tenant, dan landing
- [x] Tahap 7c: katalog API platform, notification, scheduler; katalog izin; pesan sukses
- [ ] Tahap 8: sisa kecil + lint `no-raw-text`
- [ ] Tahap 9: dokumentasi

## Koreksi saat implementasi

- Bahasa dibaca langsung di `respond` dari header; middleware bahasa tidak diperlukan. `Vary` dipasang di CORS middleware.
- Pesan sambungan string di API ±75 (bukan 9); dikonversi ke `WrapMsgf` per modul.
- `error.details` validator (`required`, `max=10`) tidak diterjemahkan: itu kode mesin.
- Modul yang katalognya selesai ditambahkan ke `translatedDirs` di `internal/shared/i18n/coverage_test.go`; file kamus baru ke `localeModules` di `nuxt.config.ts`.
- Label filter `useListFilters` menerima getter (`() => t(...)`); label statis tidak ikut saat bahasa diganti.
- `translate()` (`app/utils/translate.ts`) untuk store dan helper tanpa setup.
- `definePageMeta` `title`/`breadcrumb` sekarang berisi key `nav.*`. Segmen URL tanpa title memakai `nav.segment.*`.
- Label dari API di inbox persetujuan (jenis dokumen, nama field) masih Inggris; perlu keputusan di tahap 4.
- Jam selalu `HH:MM` (en-GB) di kedua bahasa; locale id-ID menghasilkan `08.00`. `formatTimeInZone`/`formatDateTimeInZone` masih id-ID, dirapikan di tahap 5.
- Panel yang dipakai ESS tetapi milik modul lain masih Inggris: field data pribadi/alamat, record section, kontrak, pola kerja (tahap 4), panel lembur (tahap 5), flag baris slip gaji (tahap 6).
- `STATUS_LABEL` di halaman admin diganti `employeeStatusLabel()` pada tahap 4.
- Uji halaman setelah login memakai build terpisah + API tiruan, tanpa akun nyata.
- Label statis di luar fungsi (kolom tabel, peta label, opsi, filter) memakai getter: `get label() { return t('…') }`. Jangan disebar (`...obj`) di luar `computed`, nilainya akan beku.
- Enam komponen tanpa pemakai (`CoreHrDepartment*`, `CoreHrPosition*`, `CoreHrEmployeesTable`, `CoreHrEmployeeModal`) serta komponen demo `CoreHrLeave*`/`CoreHrAttendanceTable` tidak diterjemahkan.
- Sisa HR Setting dari 4a digabung ke tahap 5 dan 6 (disetujui user).
- API: argumen pesan yang ikut diterjemahkan dibungkus `i18n.Text` (mis. nama jenis baris mutasi); argumen biasa adalah data dan dibiarkan.
- `AppError.Message` wajib tetap Inggris: impor karyawan mencocokkan isinya (`describe` di bulk/command). Dikunci di `kernel/errors_test.go`.
- Tes katalog menemukan sendiri fungsi pembantu yang meneruskan parameter sebagai pesan, dan membandingkan verb format kedua bahasa.
- Belum diterjemahkan di API: hasil per baris impor.
- Pesan 5xx umum dalam bahasa Indonesia hanya untuk kode `INTERNAL_ERROR` (awalnya semua 5xx).
- 24 kode error yang tidak ada di `httperror.statusByCode` (dibalas 500) sudah dipetakan; `status_map_test.go` mencegah terulang.
- Catatan yang disimpan ke API (mis. "Approved via Quick Action Overview") adalah data audit: tidak diterjemahkan.
- Pemindai teks tidak melihat kode mentah yang ditampilkan langsung (`row.original.gender` + `capitalize`). Uji tiap modul dengan API tiruan berisi data.
- `formatTimeInZone`, `formatDateTimeInZone`, `useFormat().formatDateTime` memakai jam HH:MM (en-GB) di kedua bahasa.
- Nilai bawaan yang ikut tersimpan tidak diterjemahkan: `Manual entry for testing`, `Rotation placement: …`.
- Belum: satuan durasi `formatMinutes` ("2h 30m"), metode verifikasi mesin (teks bebas dari agen), nilai lama/baru di daftar koreksi (ISO/kode mentah).
- API: pesan bersarang (`row 3: <error>`) memakai `i18n.ErrText(err)`; error tanpa kode kernel dibuat dengan `i18n.Msgf`, bukan `fmt.Errorf`.
- Belum diterjemahkan: hasil per baris impor pemetaan/registrasi mesin dan hasil evaluasi kehadiran (dikirim sebagai data dalam respons sukses).
- 6a: kolom matriks laporan, `taxNote`, pesan error per karyawan, dan masalah pratinjau aturan berasal dari API: periksa di 6b. "Step x of y" pada stepper (teks pembaca layar) tertulis tetap di reka-ui.
- Kode `contract_type` diterjemahkan ke nama common code (data), bukan lewat kamus.
- 6b: teks yang sudah dirangkai (error dan catatan pajak yang tersimpan di slip gaji, peringatan proses, pratinjau jadwal, hasil massal) tetap disimpan dalam Inggris dan diterjemahkan saat dibaca oleh `i18n.Rendered`, yang mencocokkannya dengan format katalog. Pesan baru tetap memakai `WrapMsgf`. Tes cakupan tidak menemukan teks `fmt.Sprintf`/`fmt.Errorf` ini: tambahkan ke katalog secara manual.
- Argumen `i18n.Texts` adalah daftar pesan di dalam pesan lain.
- Judul kolom laporan diterjemahkan di JSON saja; XLSX/CSV/PDF tetap (di luar cakupan).
- Tautan persetujuan proses payroll diperbaiki ke `/tenants/payroll/runs/…`.
- Inbox persetujuan: jenis dokumen diterjemahkan di frontend dari `document_type`; label, judul, dan nilai status di API (`approval/interfaces/http/localize.go`, kamus sendiri). Tes memastikan setiap label gateway punya terjemahan.
- Form login tidak lagi terisi kredensial admin bawaan.
- Keputusan user: halaman tersembunyi (recruitment, performance, mock kehadiran/payroll/core-hr lama, platform `access/index|sessions|clients` dan `health`) tidak diterjemahkan dan dikecualikan dari lint.
- 7a: kode siklus penagihan diterjemahkan oleh `billingCycleLabel` (kode tak dikenal ditampilkan apa adanya). Alasan bawaan penangguhan, pengakhiran, dan penutupan cabang tersimpan di audit: tetap Inggris. `usePlatformOverview` menyusun label saat memuat, jadi datanya dimuat ulang saat bahasa berganti.
- 7a belum: nama grup dan uraian izin, serta nama/uraian benefit, berasal dari API (periksa di 7c). Status pengguna di `useAccessUsers` dipakai sebagai nilai logika: dipisah di 7b.
- 7b: `check-i18n.mjs` menolak `@` yang tidak di-escape (vue-i18n melempar error dan halaman gagal dirender). Status akun di `useAccessUsers` tetap nilai Inggris; tampilannya `platform.acct.*`. `lastLogin` kini timestamp mentah. Nilai bawaan yang tersimpan (`country: 'Indonesia'`, metode `Transfer`) tidak diterjemahkan.
- Landing memakai `AppLocaleSelect` di footer sebagai pengganti tautan "Bahasa Indonesia".
- `settings/common-codes` saat dibuka langsung dan `NUXT_E1001` pada `loadMyTenants` sudah diperbaiki.
- 7c: tes cakupan kini menjaga seluruh `internal/modules`, termasuk modul baru. Nama grup dan uraian izin diterjemahkan di `auth/interfaces/http/role/localize.go`. Nama dan uraian benefit adalah data di database (dapat diubah staf platform): tidak diterjemahkan.
- Temuan di luar cakupan: hydration mismatch pada grup menu sidebar yang dapat dilipat (atribut `hidden`), tidak terkait bahasa.
