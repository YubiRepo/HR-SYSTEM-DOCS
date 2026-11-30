<!-- 📁 modules/mobile/issues/attendance.md -->
# Issues Backend — Attendance

Kekurangan endpoint modul **Attendance** di [API docs](../api/README.md) yang ditemukan saat integrasi aplikasi mobile. Tiap issue mengacu ke endpoint yang terdokumentasi dan dicek langsung ke server (akun karyawan `budi@gmail.com`, admin `nurdiansyah@gmail.com`, 11 Nov 2026). Status dicek ulang ke kode backend `1adf0b7` (16 Nov 2026) dan `a51daf4` (26 Nov 2026). Keterangan status & prioritas: [Issues Backend](./README.md).

| ID | Judul | Prioritas | Status |
|---|---|---|---|
| [ATT-1](#att-1) | Request endpoint baru: aturan absensi milik karyawan | P2 | `Done` |
| [ATT-2](#att-2) | Karyawan tidak bisa melihat hari libur | P2 | `Done` |
| [ATT-3](#att-3) | Jadwal hanya mengirim `shift_id` | P3 | `Done` |
| [ATT-4](#att-4) | Jadwal belum menandai hari cuti | P3 | `Done` (via Leave, 15 Nov) |
| [ATT-5](#att-5) | Jam di `/me/today` masih UTC | P1 | `Done` |
| [ATT-6](#att-6) | `/me/today` tidak mengirim `shift` untuk hari dari pola jadwal | P2 | `Done` |
| [ATT-7](#att-7) | `/leave/me/requests` belum bisa difilter tanggal | P3 | `Done` |
| [ATT-8](#att-8) | Clock-in tetap diterima saat cuti approved | P2 | `Done` |
| [ATT-9](#att-9) | `timestamp` clock-in/out dari client tidak dibatasi | P1 | `Done` |
| [ATT-10](#att-10) | `POST /attendance/me/overtime` masih mewajibkan `employee_id` | P2 | `Done` |
| [ATT-11](#att-11) | **Breaking:** Overtime Order dihapus, SPL menjadi overtime request | P1 | `Done` (BE) — mobile perlu menyesuaikan |
| [ATT-12](#att-12) | Hasil lembur ada di daily record | P3 | `Done` (BE) — opsional di mobile |

---

### ATT-1
**Request endpoint baru: aturan absensi milik karyawan** · P2 · `Done`

- **Konteks:** `GET /attendance/rules` dan `POST /attendance/rules` adalah endpoint **setting admin**, dipakai backoffice (*HR Setting → Attendance Rules*, `useAttendanceRules.ts`). Aturan bisa diatur di level **Default Tenant** atau per **cabang**; cabang tanpa aturan sendiri mengikuti Default Tenant. Karyawan tidak punya akses (`PERMISSION_DENIED`), dan memang bukan untuk karyawan — endpoint ini **tidak diubah**.
- **Sudah ada di backend & API docs (*Get My Geofence*, dicek 16 Nov 2026):** `GET /attendance/me/geofence` (scope `self`) — hanya geofence: `{geofence_enabled, branch_id, branch_name, office: {lat, lng}, radius_m, accuracy_threshold_m}`.
- **Kebutuhan:** app karyawan perlu aturan yang **berlaku untuk dirinya** (sesuai cabangnya, sudah di-resolve backend) untuk: membatasi absen dalam radius kantor, cek akurasi GPS, pengingat absen pulang, dan boleh absen lebih awal saat lembur di hari off/libur. `/me/geofence` belum mencakup aturan lembur & absen pulang.
- **Request:** endpoint baru, read-only, scope `self`. Path `/attendance/me/rules` **belum ada** di backend maupun backoffice (dicek 11 Nov 2026), jadi tidak bentrok dengan `/attendance/rules` milik admin. Nama path hanya usulan — silakan disesuaikan dengan konvensi `/me/` yang sudah ada (`/me/geofence`, `/me/schedule`, `/me/today`).

```http
GET /api/v1/attendance/me/rules
Authorization: Bearer {{access_token}}
```

Tanpa parameter — cabang diambil dari karyawan yang login (seperti `/me/geofence` via `SelfEmployeeResolver`), lalu resolusi aturan **sama persis** dengan `GET /attendance/rules?branch_id=` (`GetEffective`: aturan cabang → bila tidak ada, Default Tenant).

**Respons:** pakai DTO yang sudah ada, `AttendanceRuleResponse` (sama dengan `GET /attendance/rules`), tanpa membuat bentuk baru. Contoh (data asli tenant demo, 11 Nov 2026):

```json
{
  "success": true,
  "data": {
    "id": "017a6d31-f3fb-4dba-b5d9-26d0c1e6dcf5",
    "tenant_id": "a3bc8800-7dde-440c-b169-09fd570f07a8",
    "ot_requires_approval": true,
    "ot_clock_in_lead_min": 60,
    "geofence_enabled": true,
    "geofence_radius_m": 100,
    "office_lat": -6.200378,
    "office_lng": 106.815681,
    "geofence_accuracy_threshold_m": 50,
    "auto_clockout_enabled": false,
    "forgot_clockout_cap_hours": 23,
    "clockout_reminder_min": 30,
    "created_at": "2026-11-11T04:50:54.176267Z",
    "updated_at": "2026-11-11T04:50:54.176267Z"
  },
  "meta": { "request_id": "…", "timestamp": "…" }
}
```

- `branch_id` / `branch_name` ikut terisi bila aturan berasal dari cabang; kosong bila dari Default Tenant (perilaku `GetEffective` saat ini).
- **Belum ada aturan sama sekali** (Default Tenant pun belum dibuat): `GetEffective` saat ini membalas not found. Usulan untuk endpoint karyawan: balas `200` dengan `data: null`, karena bagi karyawan ini bukan error — app menganggap tidak ada pembatasan (sama dengan `/me/geofence` yang membalas `geofence_enabled: false`).

#### Untuk apa (per field)

Tujuannya: app karyawan **mengikuti setting yang diatur HR di backoffice** (per cabang / Default Tenant), bukan angka yang di-hardcode di app. Kolom "Di backend" dicek ke kode `1adf0b7` (16 Nov 2026).

| Field | Di backend | Dipakai app untuk (UI / perilaku) |
|---|---|---|
| `geofence_enabled`, `office_lat`, `office_lng`, `geofence_radius_m` | Validasi clock-in/out | **Tampilan lokasi absen:** titik kantor di peta + lingkaran radius, jarak karyawan ke kantor, label "Absen dalam radius 100 m dari Banyumas" atau "Absen bisa dari mana saja". Cek awal di luar radius sebelum kirim |
| `geofence_accuracy_threshold_m` | Validasi clock-in/out | Peringatan "GPS kurang akurat, tunggu sebentar" sebelum kirim, bukan setelah ditolak |
| `clockout_reminder_min` | **Tidak dipakai di mana pun** (hanya disimpan) | **Notifikasi pengingat absen pulang** N menit setelah shift selesai, sesuai setting HR. Setting ini hanya bisa dijalankan oleh app karyawan, tetapi app tidak bisa membacanya, jadi **saat ini setting HR tersebut tidak berpengaruh apa-apa**. App sementara memakai angka tetap 5 menit |
| `auto_clockout_enabled`, `forgot_clockout_cap_hours` | Job absen pulang otomatis (`auto_clock_out.go`) | Info di kartu "Sedang bekerja" / Live Activity: "Absen pulang otomatis 23 jam setelah masuk", supaya karyawan tidak kaget jamnya terisi sistem |
| `ot_clock_in_lead_min` | Jendela clock-in lembur di hari off/libur (`overtime_day.go:43`) | Tombol **Absen Masuk Lembur** aktif tepat saat jendela terbuka (mis. 60 menit sebelum lembur mulai) + hitung mundur. Sekarang karyawan bisa menekan terlalu awal lalu ditolak `OUTSIDE_OVERTIME_WINDOW` |
| `ot_requires_approval` | Logika masih dikomentari (`submit_overtime_request.go:84`) | Keterangan di form lembur: "perlu persetujuan atasan" vs langsung disetujui. Belum mendesak selama backend belum memakainya |
| `branch_id`, `branch_name` | — | Menampilkan asal aturan: "Aturan cabang Banyumas" / "Aturan perusahaan" |

#### Beda dengan `GET /attendance/me/geofence` (sudah ada)

`/me/geofence` memakai resolusi aturan yang **sama** (`GetEffective`), tetapi hanya mengembalikan bagian geofence. `/me/rules` = aturan **utuh**.

| Kelompok | `/me/geofence` | `/me/rules` |
|---|:-:|:-:|
| Geofence (koordinat, radius, akurasi) | ✅ | ✅ |
| Absen pulang (pengingat, otomatis, batas lupa) | ❌ | ✅ |
| Lembur (persetujuan, boleh masuk lebih awal) | ❌ | ✅ |

Bila `/me/rules` tersedia, app cukup memanggil endpoint itu; `/me/geofence` boleh tetap ada (tidak mengganggu).

#### Alternatif yang dipertimbangkan

| Opsi | Kenapa tidak dipilih |
|---|---|
| Buka `GET /attendance/rules` untuk scope `self` | Endpoint menerima `branch_id` bebas, jadi karyawan bisa membaca aturan & koordinat kantor cabang lain. Perlu logika khusus "self = paksa cabang sendiri" di endpoint admin yang dipakai backoffice |
| Tambah field absen pulang + lembur ke `/me/geofence` | **Boleh** bila backend tidak ingin endpoint baru, hasilnya sama bagi app. Kekurangannya: nama endpoint tidak lagi sesuai isi, dan bentuk respons (`office: {lat,lng}`, `radius_m`) berbeda dari DTO aturan |

- **Prioritas P2:** absen tetap berjalan tanpa endpoint ini (server memvalidasi semuanya); yang kurang adalah UX (pengingat tidak mengikuti setting HR, karyawan baru tahu aturan setelah ditolak).
- **Catatan:** validasi tetap di backend saat `POST /attendance/clock-in` / `clock-out`; endpoint ini hanya agar app bisa memberi tahu lebih awal (mis. "Anda di luar radius kantor") sebelum mengirim.
- **Dicek ulang 16 & 26 Nov 2026:** belum ada. Router `attendancerule` hanya `GET/POST /rules` (admin) dan `GET /me/geofence`.
- **Sementara di app:** geofence & akurasi GPS dari `/me/geofence`; pengingat absen pulang memakai offset tetap di app, belum dari `clockout_reminder_min`.
- **Catatan BE:** ditambahkan 26 Nov 2026 (Fase 3) sesuai usulan: `GET /attendance/me/rules` (`attendance:self`), cabang dari karyawan login, resolusi `GetEffective`, respons `AttendanceRuleResponse` (sama dengan admin, termasuk `branch_id`/`branch_name`). Belum ada aturan sama sekali → `200 data: null`. `/me/geofence` tetap ada. Lihat [api/attendance.md](../api/attendance.md) §1a. Catatan: `ot_requires_approval` masih belum dipakai backend (lihat tabel di atas).

### ATT-2
**Karyawan tidak bisa melihat hari libur** · P2 · `Done`

- **Endpoint:** `GET /attendance/holidays` (List Holidays) → `PERMISSION_DENIED` untuk karyawan. `GET /attendance/me/schedule` juga tidak menandai hari libur.
- **Temuan:** libur baru terlihat setelah lewat, dari `status: ["holiday", ...]` di `GET /attendance/me`.
- **Dampak:** kalender jadwal tidak bisa menampilkan libur nasional / cuti bersama ke depan.
- **Usulan (pilih salah satu):** izin baca `self` untuk `GET /attendance/holidays`, **atau** tambah `is_holiday` + `holiday_name` per hari di `GET /attendance/me/schedule`.
- **Terulang (26 Nov 2026, akun `rizky.presensi`, PT Nurdiansyah):** tanggal 26 Nov adalah libur tenant *"Bos Nikah Lagi"*. `GET /attendance/me/today` → `day_kind: "holiday"` (benar), tetapi `GET /attendance/me/schedule` untuk tanggal yang sama → `shift_id` shift *Normal*, `source: "fixed"`. Kalender jadwal di app menampilkan hari itu sebagai hari kerja 08:00, padahal absen akan ditolak.
- **Catatan BE:** diselesaikan 26 Nov 2026 (Fase 2) dengan opsi kedua: `GET /attendance/me/schedule` kini mengirim `is_holiday` + `holiday_name` per hari — libur `is_observed` milik tenant atau cabang karyawan (filter sama dengan clock-in). `GET /attendance/holidays` tetap admin. Hari libur yang terjadwal tetap membawa `shift`; app sebaiknya menampilkan libur bila `is_holiday: true`. Lihat [api/attendance.md](../api/attendance.md) §4.

### ATT-3
**Jadwal hanya mengirim `shift_id`** · P3 · `Done`

- **Endpoint:** `GET /attendance/me/schedule` (Get My Schedule)
- **Temuan:** tiap hari hanya `{date, shift_id, duty_call, source}`; app harus memanggil `GET /attendance/shifts` lalu menggabungkan sendiri (paginasi, maks 100 per halaman).
- **Usulan:** sertakan ringkasan shift per hari (`name`, `code`, `color`, `start_time`, `end_time`, `breaks`, `late_tolerance_min`) atau daftar `shifts` yang dipakai di periode itu.
- **Catatan BE:** diselesaikan 26 Nov 2026 (Fase 2): tiap hari di `/me/schedule` membawa `shift` (`name`, `code`, `color`, `start_time`, `end_time`, `cross_midnight`, `breaks[]`, `late_tolerance_min`), diambil dengan satu query batch. `shift_id` tetap ada. App tidak perlu lagi memanggil `/attendance/shifts`.

### ATT-4
**Jadwal belum menandai hari cuti** · P3 · `Done`

- **Endpoint:** `GET /attendance/me/schedule` (Get My Schedule)
- **Dampak:** hari yang sudah disetujui cuti masih tampil sebagai hari kerja di kalender jadwal.
- **Usulan:** tambah info cuti per hari (mis. `leave: { "leave_type": "Cuti Tahunan", "half_day": false }`) untuk cuti berstatus approved.
- **Keputusan (docs `abd2296`, 15 Nov 2026):** cuti **bukan** status/jenis hari. `on_leave` dihapus dari `day_kind` dan `status[]`; hari kerja tertutup cuti tercatat `["workday"]`. Client mengambil cuti dari `GET /leave/me/requests?status=approved`.
- **Di app (16 Nov 2026):** tab Hari Ini menampilkan "Cuti" dari ajuan cuti approved (full day); Ringkasan menandai record `["workday"]` tanpa clock-in sebagai Cuti. Filter tanggal: lihat [ATT-7](#att-7).
- **Catatan BE:** —

### ATT-5
**Jam di `/me/today` masih UTC** · P1 · `Done`

- **Endpoint:** `GET /attendance/me/today` (Get My Attendance Today)
- **Temuan (11 Nov 2026, akun `sari.presensi@gmail.com`, cabang Banyumas / WIB):** absen masuk pukul 15:43 WIB.
  - `GET /attendance/me` → `"clock_in": "2026-11-11T08:43:12Z"` ✅ (RFC3339, benar)
  - `GET /attendance/me/today` → `"clock_in": "08:43"` ❌ (seharusnya `"15:43"`)
  - Sama di akun budi: `"01:30"` untuk absen 08:30 WIB.
- **Penyebab:** `GetMyToday` di `attendancerecord/query/attendance_record_queries.go` memformat `record.ClockIn.Format("15:04")` langsung dari nilai UTC, tanpa `In(loc)` zona waktu cabang (padahal clock-in/out sudah memakai `resolveLocation`).
- **Dampak:** client mana pun yang menampilkan `clock_in` / `clock_out` dari endpoint ini salah 7 jam (WIB). Status `late` / `early_leave` tetap benar karena dihitung dari waktu sebenarnya.
- **Usulan:** konversi ke zona waktu cabang sebelum format, atau kirim RFC3339 seperti `/attendance/me`.
- **Dicek ulang 16 & 26 Nov 2026 (`1adf0b7`, `a51daf4`):** belum berubah, `record.ClockIn.Format("15:04")` di baris 237.
- **Sementara di app:** jam diambil dari `GET /attendance/me` (RFC3339). Setelah diperbaiki, app tetap kompatibel.
- **Catatan BE:** diperbaiki 26 Nov 2026 (setelah `a706d31`). `GetMyToday` me-resolve zona waktu karyawan → cabang → tenant (`command.ResolveLocation`, rantai yang sama dengan clock-in) lalu memformat `clock_in` / `clock_out` dengan `In(loc)`. Default `date` (tanpa parameter) juga kini tanggal di zona cabang, bukan zona server. Bentuk respons tidak berubah (`"HH:MM"`). Test: `attendancerecord/query/my_today_test.go`.

### ATT-6
**`/me/today` tidak mengirim `shift` untuk hari dari pola jadwal** · P2 · `Done`

- **Endpoint:** `GET /attendance/me/today`
- **Temuan (11 Nov 2026, akun budi & `tester.presensi`):** `day_kind: "workday"`, tetapi field `shift` tidak ada. Padahal `GET /attendance/me/schedule` untuk tanggal yang sama berisi `shift_id` (shift *Normal*, `source: "fixed"`).
- **Penyebab (dicek di kode, `9b2a9f2` 12 Nov 2026):** `GetMyToday` (`attendancerecord/query/attendance_record_queries.go:221`) hanya membaca jadwal tersimpan lewat `scheduleRepo.FindByEmployeeAndDate`. Clock-in / clock-out (`attendancerecord/command/resolve.go`, `dayResolver.resolve`) dan `/me/schedule` me-resolve: jadwal tersimpan → pola kerja *fixed* → libur. Karyawan dengan pola fixed tidak punya baris jadwal per hari, jadi `shift` selalu kosong di `/me/today`, padahal clock-in tetap memakai shift dari pola.
- **Terulang (12 Nov 2026, akun `tester.presensi`):** `/me/today` → `day_kind: "workday"` tanpa `shift`; `/me/schedule` tanggal yang sama → `shift_id` *Normal*, `source: "fixed"`.
- **Dampak:** client tidak tahu nama & jam shift hari ini dari endpoint ini (mis. untuk peringatan pulang cepat).
- **Usulan:** `GetMyToday` mengambil shift dari `dayResolver` yang sama dengan clock-in (`day_kind` di endpoint ini sudah dari resolver itu lewat `OvertimeDay`).
- **Sementara di app:** shift diambil dari `GET /attendance/me/schedule`; tombol absen memakai `day_kind`.
- **Dicek ulang 26 Nov 2026 (`a51daf4`):** belum berubah, `GetMyToday` masih hanya `scheduleRepo.FindByEmployeeAndDate` (baris 221).
- **Catatan BE:** diperbaiki 26 Nov 2026 (setelah `a706d31`). `OvertimeDayInfo` kini membawa `ShiftID` hasil `dayResolver.resolve` (jadwal tersimpan → pola *fixed*), dan `GetMyToday` mengambil `shift` dari situ. Catatan: pada hari libur yang punya shift, `shift` tetap terisi; pakai `day_kind` untuk menentukan hari kerja.

### ATT-7
**`/leave/me/requests` belum bisa difilter tanggal** · P3 · `Done`

- **Endpoint:** `GET /leave/me/requests` (dipakai Attendance untuk tahu hari ini cuti atau tidak, sesuai [api/attendance.md](../api/attendance.md) §3)
- **Temuan:** hanya filter `status`; docs sendiri menulis *"endpoint itu belum punya filter tanggal"*.
- **Dampak:** untuk cek cuti hari ini, app menarik semua cuti approved milik karyawan (sementara maks 100 baris), dan makin besar seiring waktu.
- **Usulan:** filter `date_from` / `date_to` (overlap dengan rentang cuti), sama seperti `GET /leave/requests` admin.
- **Catatan BE:** diselesaikan 26 Nov 2026 (Fase 2): `GET /leave/me/requests?status=&date_from=&date_to=` — overlap rentang, sama dengan `GET /leave/requests` admin. Format bukan `YYYY-MM-DD` → `VALIDATION_ERROR`. Lihat [api/leave.md](../api/leave.md) §5.

### ATT-8
**Clock-in tetap diterima saat cuti approved** · P2 · `Done`

- **Endpoint:** `POST /attendance/clock-in`
- **Temuan (kode `1adf0b7`, 16 Nov 2026):** `ClockInUseCase.Execute` (`attendancerecord/command/clock_in.go`) me-resolve `day.OnLeave` tetapi hanya meneruskannya ke `ComputeStatus`; tidak ada penolakan. Karyawan yang sedang cuti full-day tetap bisa absen masuk.
- **Pertanyaan:** disengaja (mis. batal cuti mendadak lalu masuk kerja) atau seharusnya ditolak dengan error khusus (mis. `ON_LEAVE`)? Bila disengaja, bagaimana nasib saldo cuti hari itu?
- **Di app:** tombol Absen Masuk disembunyikan saat cuti full-day approved (status "Sedang cuti"); validasi akhir tetap di backend.
- **Keputusan:** (26 Nov 2026) clock-in saat cuti full-day approved **ditolak** dengan error khusus `ON_LEAVE`. Bila karyawan ternyata masuk kerja, ia membatalkan cutinya dulu (saldo kembali otomatis), lalu absen. Cuti setengah hari tidak terpengaruh.
- **Catatan BE:** diimplementasikan 26 Nov 2026 (Fase 4). `POST /attendance/clock-in` → `409 ON_LEAVE` bila ada cuti approved yang **bukan** setengah hari pada tanggal itu. Kontrak Leave baru `IsOnFullDayApprovedLeave`; attendance memakainya lewat port opsional `FullDayLeaveProvider` (`dayContext.OnFullDayLeave`). Cuti setengah hari tetap bisa clock-in. Clock-out tidak diubah.

### ATT-9
**`timestamp` clock-in/out dari client tidak dibatasi** · P1 · `Done`

- **Endpoint:** `POST /attendance/clock-in`, `POST /attendance/clock-out` (field opsional `timestamp`).
- **Temuan (kode `a51daf4`, 26 Nov 2026):** `parseTimestampOrNow` (`attendancerecord/command/clock_in.go:153`) hanya memeriksa format RFC3339. Tidak ada batas terhadap jam server: client bisa mengirim jam masa lalu atau masa depan, dan jam itu yang dicatat sebagai jam absen (window shift dan geofence dicek terhadap jam itu juga).
- **Dampak (keamanan data kehadiran):** karyawan bisa *backdate* absen masuk (mis. tiba 09:00 tapi mengirim 07:55) atau mengisi absen pulang lebih lambat, sehingga status telat / pulang cepat / lembur bisa dimanipulasi dengan memanggil API langsung.
- **Konteks:** docs mobile (`api/attendance.md`) menyebut timestamp asli dipakai untuk antrean *offline*. App mobile saat ini **tidak** mengirim `timestamp` (selalu jam server), dan fitur offline ditunda sampai issue ini diputuskan.
- **Usulan:** batasi selisih `timestamp` vs jam server (mis. maks 5 menit ke depan, maks N jam ke belakang khusus `source=offline`), tandai record offline (`source` / flag) agar HR bisa meninjau, atau abaikan `timestamp` untuk source `mobile`.
- **Catatan BE:** sudah aman sejak `d10e16e` (12 Nov 2026): handler HTTP (`interfaces/http/attendancerecord/handler.go`, `dropClientTimestamp`) membuang `timestamp` dari client kecuali di environment development, jadi di staging/production jam absen selalu jam server. Temuan sebelumnya hanya melihat use case, bukan handler. Bila nanti antrean *offline* dibutuhkan, perlu desain baru (batas selisih + penanda record offline), dicatat sebagai issue terpisah.

### ATT-10
**`POST /attendance/me/overtime` masih mewajibkan `employee_id`** · P2 · `Done`

- **Endpoint:** `POST /attendance/me/overtime` (route self-service baru dari refactor `/me`, 27 Nov 2026).
- **Temuan (28 Nov 2026, staging):** body tanpa `employee_id` — sesuai [api/attendance.md](../api/attendance.md) *"tanpa `employee_id`"* — ditolak `422 VALIDATION_ERROR` `{"field": "employee_id", "issue": "required"}`. Dengan `employee_id` milik sendiri, ajuan diterima (`pending`).
- **Penyebab (dibaca dari kode, belum diubah):** `SubmitMine` bind ke `overtimecommand.SubmitOvertimeRequestRequest` yang punya `EmployeeID ... binding:"required"`; `ResolveSelf` baru mengisi `req.EmployeeID` **setelah** `ShouldBindJSON`, jadi validasi gagal duluan. `POST /leave/me/requests` tidak kena (DTO cuti tidak mewajibkan `employee_id`).
- **Dampak:** karyawan tidak bisa mengajukan lembur dari app yang mengikuti docs.
- **Di app (28 Nov 2026):** app tetap mengirim `employee_id` milik sendiri (dari `GET /core-hr/me/employee`); server menimpanya dengan karyawan login, jadi aman.
- **Usulan:** DTO terpisah untuk `/me` tanpa `employee_id`, atau hapus `binding:"required"` lalu validasi `employee_id` hanya di route HR.
- **Catatan BE:** diperbaiki 28 Nov 2026. `/me/overtime` kini bind ke DTO sendiri, `SubmitMyOvertimeRequestRequest` (`application/overtimerequest/command/dto.go`), tanpa `employee_id`; handler `SubmitMine` mengisinya dari karyawan login lewat `ForEmployee`. Body tanpa `employee_id` diterima; `employee_id` yang masih dikirim app lama diabaikan (tidak ditolak), jadi app tidak perlu diubah dan boleh berhenti mengirimnya. Route HR `POST /attendance/overtime` tetap mewajibkan `employee_id`. Test: `dto_test.go`.

### ATT-11
**Breaking: Overtime Order dihapus, SPL menjadi overtime request** · P1 · `Done` (BE) — mobile perlu menyesuaikan

- **Dari backend (29 Nov 2026):** Overtime Order tidak ada lagi. HR menerbitkan SPL sebagai kumpulan overtime request: tiap karyawan mendapat **satu request miliknya sendiri**, langsung `approved`, dengan header SPL di field `batch`. Ajuan karyawan sendiri tidak berubah (`batch: null`).
- **Endpoint:**

| Lama | Sekarang |
|---|---|
| `GET /attendance/me/overtime-orders` | Dihapus (`404`). Pakai `GET /attendance/me/overtime`; SPL = item dengan `batch` terisi |
| `GET /attendance/me/overtime-orders/{id}/pdf` | `GET /attendance/me/overtime-batches/{batch.id}/pdf` |
| `GET/POST /attendance/overtime-orders…` (HR) | `GET/POST /attendance/overtime-batches…`, tanpa draft dan tanpa `/issue` |

- **Field baru di overtime request:** `batch: {id, number, title, task_description, issued_at} | null` dan `cancel_note`.
- **Batal:** karyawan tidak bisa membatalkan lembur dari SPL → `409 OVERTIME_REQUEST_NOT_CANCELLABLE`. Sembunyikan tombol Batal bila `batch` terisi.
- **`GET /attendance/me/today`:** `overtime_access.source` sekarang selalu `request` (tidak ada lagi `order`); `overtime_access.label` tetap nomor SPL bila dari SPL. Jangan membedakan SPL lewat `source`.
- **Transaksi lembur:** `approval_source` tinggal `request` / `quota`; `overtime_order_id` dan `overtime_order_line_id` dihapus.
- **Notifikasi:** key `overtime_order.issued` / `overtime_order.cancelled` **tetap**, tetapi `ref_type` menjadi `overtime_request` dan `ref_id` menjadi id request karyawan. Notifikasi lama masih ber-`ref_type` `overtime_order` dengan id yang sudah tidak ada: buka daftar lembur saja, jangan memanggil detailnya.
- **Error code:** `OVERTIME_ORDER_*` diganti `OVERTIME_BATCH_NOT_FOUND`, `INVALID_OVERTIME_BATCH_ARGUMENT`, `OVERTIME_BATCH_NOT_CANCELLABLE`, `OVERTIME_BATCH_CONFLICT`.
- **Data lama:** SPL dari Overtime Order tidak dimigrasikan dan tidak tampil lagi.
- **Yang perlu dikerjakan di app:** hapus tab SPL dan pemanggilan `/me/overtime-orders`; tampilkan nomor SPL + tombol PDF di daftar lembur; sembunyikan Batal untuk item SPL; sesuaikan routing notifikasi.
- **Rilis:** tidak ada endpoint kompatibilitas, jadi tab SPL di versi app lama mendapat `404` begitu API naik. Koordinasikan waktu rilis dengan backend. Catatan perubahan lengkap: [plans/2026-11-29](../../../plans/2026-11-29-spl-bulk-overtime-request.md).
- **Mobile (30 Nov 2026, hr_app `7d58fd4`):** tab SPL dan `/me/overtime-orders` dihapus; SPL tampil di daftar lembur (nomor, judul, tombol PDF `/me/overtime-batches/{id}/pdf`, tanpa tombol Batal); Kelola SPL memakai `/attendance/overtime-batches` (langsung terbit, tanpa draft/issue/hapus); error `OVERTIME_BATCH_*` dipetakan; notifikasi `overtime_order` lama membuka daftar lembur. **Siap dirilis bersama API.**

### ATT-12
**Hasil lembur ada di daily record** · P3 · `Done` (BE) — opsional di mobile

- **Dari backend (29 Nov 2026):** `GET /attendance/me` membawa `overtime` per hari, jadi realisasi lembur bisa ditampilkan langsung di riwayat absen. Lihat [api/attendance.md §5](../api/attendance.md).
- **Layar hari ini & clock-out:** `GET /attendance/me/today` membawa `record_id` dan `overtime`; response `POST /attendance/clock-out` membawa `overtime`. Bila gagal dibaca nilainya `null` dan absennya tetap berhasil.
- **Detail:** `GET /attendance/me/records/{record_id}/overtime` (§5a) untuk catatan HR, break, jam yang disetujui, dan adjustment.
- **Label:** `paid_minutes` = menit yang diakui payroll. Tampilkan sebagai "Diakui", bukan "Dibayar".
- **Belum ada:** total lembur per periode dan paging di `GET /attendance/me` (maks 100 record). Buka issue bila dibutuhkan.
- **Tidak breaking:** `GET /attendance/me/overtime/transactions` tetap ada, tetapi deprecated. Item `NOT_REALIZED` baru tidak lagi dibuat, dan yang lama hilang saat harinya dihitung ulang.
- **Waktu hitung:** lembur dihitung segera setelah clock-out, bukan menunggu job harian.
- Catatan perubahan: [plans/2026-11-29](../../../plans/2026-11-29-overtime-di-daily-records.md).
- **Mobile (30 Nov 2026, hr_app `34b581b`):** riwayat absen menampilkan chip "Lembur diakui X" dari `overtime.paid_minutes` + nomor SPL, serta status menunggu persetujuan / ditinjau HR. Detail §5a belum dipakai.
