# 05 · API Contract

Prefix `/api/v1/attendance`. Envelope standar HRMS. Dijaga Entitlement (fitur `attendance`) + RBAC (scope cabang/self).

---

## Ringkasan Endpoint

### Clock & Records
| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| POST | `/attendance/clock-in` | Clock in | `attendance:self` |
| POST | `/attendance/clock-out` | Clock out | `attendance:self` |
| GET | `/attendance/me` | Kehadiran sendiri (catatan absen) | `attendance:self` |
| GET | `/attendance/me/schedule` | **Jadwal sendiri** (shift ke depan) | `attendance:self` |
| GET | `/attendance/me/today` | Jadwal & status hari ini | `attendance:self` |
| GET | `/attendance/me/geofence` | Geofence efektif cabang sendiri (preview) | `attendance:self` |
| GET | `/attendance/me/rules` | Attendance rule efektif cabang sendiri (bentuk sama dengan `GET /attendance/rules`; `data: null` bila belum ada rule) | `attendance:self` |
| GET | `/attendance/records` | Daftar catatan (filter, termasuk `overtime_status`); tiap item membawa `overtime` — lihat [13 §6.1](./13-overtime-management.md#_6-1-lembur-di-daily-records) | `attendance:read` |
| POST | `/attendance/records` | Input manual (HR) | `attendance:write` |
| POST | `/attendance/records/evaluate` | Evaluasi periode, lalu menghitung lemburnya (`overtime` di hasil; `null` bila plan tanpa lembur): `{date_from, date_to, branch_id?}` (maks 31 hari, s/d kemarin). Hari tanpa record diisi record `source=system` (absent, workday tertutup cuti, holiday, day_off); record system lama dihitung ulang; record ber-clock-in/manual/terkoreksi tidak disentuh. Response: ringkasan jumlah per status + yang di-skip | `attendance:write` |
| POST | `/attendance/me/records/{id}/correction` | Ajukan koreksi atas catatan milik sendiri | `attendance:self` |
| POST | `/attendance/records/{id}/correction` | Ajukan/terapkan koreksi atas nama karyawan (HR), dibatasi cabang | `attendance:write` |
| GET | `/attendance/me/corrections` | Status pengajuan koreksi milik sendiri | `attendance:self` |
| POST | `/attendance/corrections/{id}/approve` · `/reject` | Setujui/tolak koreksi. Body `{ "notes": "..." }` (alias `note`) | approver step aktif (policy) atau `attendance:approve` — lihat §3c |
| GET | `/attendance/corrections/{id}/approval` | Timeline approval koreksi (`null` bila tidak dirutekan) | `attendance:read` (scope), pemilik, atau approver |

### Shift & Schedule
| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| GET | `/attendance/shifts` | Katalog shift | `attendance:read` |
| GET | `/attendance/me/shifts` · `/attendance/me/shifts/{id}` | Katalog shift untuk karyawan (label jadwal sendiri; isi sama dengan `/attendance/shifts`) | `attendance:self` |
| POST | `/attendance/shifts` | Buat shift | `attendance:config` |
| GET | `/attendance/schedule-patterns` | Daftar pola kerja (filter `mode`, `active`, `search`, `overtime_rule_id`) | `attendance:read` |
| POST | `/attendance/schedule-patterns` | Buat pola kerja (opsional `overtime_rule_id`, lihat 13 §9) | `attendance:config` |
| PATCH | `/attendance/schedule-patterns/{id}` | Ubah pola kerja | `attendance:config` |
| DELETE | `/attendance/schedule-patterns/{id}` | Nonaktifkan pola | `attendance:config` |
| POST | `/attendance/schedule-patterns/{id}/activate` | Aktifkan kembali pola | `attendance:config` |
| POST | `/attendance/schedule-patterns/{id}/generate` | Materialisasi pola rotation ke `schedules` | `attendance:write` |
| GET | `/attendance/schedules` | Jadwal (filter tanggal/karyawan) | `attendance:read` |
| POST | `/attendance/schedules` | Tugaskan shift (single/pola/rotasi) | `attendance:write` |
| POST | `/attendance/schedules/generate` | Generate baris dari pola (rentang tertentu) | `attendance:write` |
| GET | `/attendance/holidays` | Kalender libur | `attendance:read` |
| POST | `/attendance/holidays` | Kelola libur | `attendance:config` |
| GET | `/attendance/holidays/external` | Preview kalender libur eksternal (tidak disimpan) | `attendance:config` |
| POST | `/attendance/holidays/bulk` | Simpan hasil mapping preview (all-or-nothing) | `attendance:config` |

### Overtime & Rekap
| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| POST | `/attendance/me/overtime` | Ajukan lembur sendiri (`employee_id` diambil dari token) | `attendance:self` |
| POST | `/attendance/overtime` | Ajukan lembur atas nama karyawan (HR). `employee_id` wajib, dibatasi cabang | `attendance:write` |
| GET | `/attendance/me/overtime` | Status pengajuan lembur milik sendiri | `attendance:self` |
| POST | `/attendance/overtime/{id}/approve` | Setujui lembur (boleh mempersingkat window) | approver step aktif (policy) atau `attendance:approve` — lihat §3c |
| POST | `/attendance/overtime/{id}/reject` | Tolak lembur | approver step aktif (policy) atau `attendance:approve` — lihat §3c |
| GET | `/attendance/overtime/{id}/approval` | Timeline approval lembur (`null` bila tidak dirutekan) | `attendance:read` (scope), pemilik, atau approver |
| POST | `/attendance/me/overtime/{id}/cancel` | Batalkan ajuan sendiri (pending, atau approved sebelum mulai) | `attendance:self` |
| POST | `/attendance/overtime/{id}/cancel` | Batalkan atas nama karyawan (HR), dibatasi cabang | `attendance:write` |
| — | `/attendance/overtime-rules…`, `/attendance/overtime/transactions…` | Overtime rule & transaksi — lihat [13 §9](./13-overtime-management.md#9-api) | |
| GET | `/attendance/summary` | Rekap periode (untuk Payroll) | `attendance:read` |
| GET | `/attendance/summary/matrix` | Rekap periode dalam format matrix laporan payroll (grouping, subtotal, grand total); `?format=xlsx` untuk download Excel — lihat §3a | `attendance:read` |
| GET | `/attendance/daily-stats` | Jumlah record per tanggal (`date_from`, `date_to` wajib, maks. 92 hari; opsional `branch_id`): `on_time`, `late`, `other` (masuk di hari libur), `absent`, `incomplete` | `attendance:read` |

---

## 0. Kontrak Timezone (berlaku di semua endpoint di bawah)

Setiap field instant yang diterima dari client (`timestamp` pada clock-in/clock-out, `clock_in`/`clock_out` pada input manual & koreksi) **wajib RFC3339 dengan offset eksplisit** — `Z` atau `±HH:MM`; string tanpa offset (mis. `"2026-01-15T07:55:00"`) ditolak `422 INVALID_RECORD_ARGUMENT`/`INVALID_CORRECTION_ARGUMENT`.

Offset yang dikirim client **tidak menentukan** tanggal kalender atau jam dinding yang dipakai untuk hitung telat/pulang cepat/lembur. Server selalu me-reproyeksi instant tersebut ke timezone cabang karyawan yang bersangkutan (fallback: timezone tenant, lalu default platform — lihat [platform/tenant/04-data-model.md](../platform/tenant/04-data-model.md)), apa pun offset yang dikirim. Jadi `"2026-01-14T18:30:00Z"`, `"2026-01-15T01:30:00+07:00"`, dan `"2026-01-15T02:30:00+08:00"` — tiga representasi instant fisik yang sama — menghasilkan tanggal/status yang identik untuk cabang ber-timezone Asia/Jakarta (UTC+7), bukan tiga hasil berbeda tergantung offset yang kebetulan dikirim client itu. Ini defense-in-depth di server: berlaku sama untuk kiriman dari mobile app, kiosk, maupun integrasi pihak ketiga di masa depan, tanpa bergantung pada offset lokal perangkat pengirim.

---

## 1. POST /attendance/clock-in
```json
{ "timestamp": "2026-01-15T08:03:00+07:00", "lat": -6.200, "lng": 106.816, "source": "mobile", "photo_ref": "storage://..." }
```
**Response `201 Created`**
```json
{
  "success": true,
  "data": { "id": "att_01H8...", "clock_in": "08:03", "status": ["workday", "incomplete", "on_time"], "geofence": "ok" }
}
```
**Error:** `422 OUTSIDE_GEOFENCE`, `422 OUTSIDE_CLOCK_WINDOW`, `409 ALREADY_CLOCKED_IN`, `409 ON_LEAVE` (clock-in saat cuti seharian).

> **WiFi kantor:** field opsional `wifi_ssid` / `wifi_bssid` dan error `WIFI_NOT_CONNECTED`, `OUTSIDE_OFFICE_WIFI`, `WIFI_UNVERIFIABLE`, `OUTSIDE_WORK_AREA` untuk rule dengan WiFi kantor wajib. Lihat [`14-office-wifi.md`](./14-office-wifi.md) §4.

---

## 2. POST /attendance/schedules
Menugaskan shift massal — mendukung pemilihan target fleksibel (manual & by grup).
```json
{
  "target": {
    "mode": "group",
    "group_type": "department",
    "group_ref": "org_produksi",
    "include_employee_ids": [],
    "exclude_employee_ids": ["emp_cuti_panjang"]
  },
  "pattern": "weekly",
  "days": ["mon","tue","wed","thu","fri"],
  "shift_id": "shift_pagi",
  "date_from": "2026-01-01",
  "date_to": "2026-01-31"
}
```

**Pemilihan target (`target.mode`):**
| Mode | Cara |
|---|---|
| `manual` | Centang eksplisit via `include_employee_ids` |
| `group` | By grup (`department`/`position`/`branch`) via `group_type` + `group_ref` |

Keduanya bisa dikombinasi: pilih grup, lalu **kecualikan** sebagian via `exclude_employee_ids` (mis. yang sedang cuti panjang), atau **tambah** individu via `include_employee_ids`.

**Response `201 Created`** — jadwal dibuat untuk target × rentang tanggal. Baris `source: manual` yang sudah ada tidak ditimpa.

> **Scope:** `GET/POST /attendance/schedules` untuk HR/manajer (izin `read`/`write`, lihat/atur jadwal orang lain, difilter cabang). Karyawan memakai `/attendance/me/schedule` (izin `self`, hanya jadwal sendiri).

---

## 2b. GET /attendance/me/schedule

Karyawan melihat **jadwal shift-nya sendiri** ke depan. Read-only.

`GET /attendance/me/schedule?date_from=2026-01-15&date_to=2026-01-21`
```json
{
  "success": true,
  "data": [
    {
      "date": "2026-01-15", "shift_id": "…", "duty_call": false, "source": "fixed", "is_holiday": false,
      "shift": { "name": "Reguler", "code": "REG", "color": "#2563eb", "start_time": "08:00", "end_time": "17:00",
                 "cross_midnight": false, "breaks": [], "late_tolerance_min": 10 }
    },
    { "date": "2026-01-17", "duty_call": false, "source": "off", "is_holiday": false },
    { "date": "2026-01-18", "shift_id": "…", "shift": { "…": "…" }, "duty_call": false, "source": "fixed",
      "is_holiday": true, "holiday_name": "Contoh Libur" }
  ]
}
```
Menampilkan shift per tanggal (resolusi sama dengan clock-in: baris jadwal → pola *fixed* → tanpa shift), hari libur, dan day-off — agar karyawan tahu kapan & jam berapa harus masuk.
- `source`: `rotation` / `manual` / `duty_call` (baris jadwal), `fixed` (pola), `off` / `none`.
- `shift`: ringkasan shift (`name`, `code`, `color`, `start_time`, `end_time`, `cross_midnight`, `breaks`, `late_tolerance_min`); tidak ada bila tanpa shift.
- `is_holiday` / `holiday_name`: libur `is_observed` milik tenant atau cabang karyawan. Hari libur tetap membawa `shift` terjadwal; clock-in di hari itu mengikuti aturan hari libur (§2c `day_kind: holiday`).
- Rentang maks 62 hari.

---

## 2c. GET /attendance/me/today

Ringkasan hari ini untuk layar utama karyawan (mobile): jadwal hari ini + apakah sudah clock-in.
```json
{
  "success": true,
  "data": {
    "date": "2026-01-15",
    "shift": { "name": "Reguler", "start": "08:00", "end": "17:00" },
    "clock_in": "08:03",
    "clock_out": null,
    "status": ["workday", "incomplete", "on_time"]
  }
}
```

---

## 2d. `/attendance/schedule-patterns` (CRUD + activate + generate)

Pola kerja tenant-wide. Karyawan menempel ke pola lewat career path (`pattern_id`). Mode `fixed` memakai `weekly_shifts` (map hari → shift) dan di-resolve live; mode `rotation` memakai `rotation_sequence` + `anchor_date` dan baru menulis baris `schedules` setelah Generate.

`GET /attendance/schedule-patterns?search=&mode=fixed&active=true&page=1&per_page=20`
```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "tenant_id": "uuid",
      "name": "Senin–Sabtu (Jumat pendek)",
      "mode": "fixed",
      "color": "#0ea5e9",
      "description": "Sabtu setengah hari",
      "active": true,
      "weekly_shifts": [
        { "day": "mon", "shift_id": "uuid", "shift_name": "Reguler", "shift_code": "REG", "shift_color": "#22c55e" },
        { "day": "fri", "shift_id": "uuid", "shift_name": "Jumat Pendek", "shift_code": "JMT", "shift_color": "#f59e0b" },
        { "day": "sat", "shift_id": "uuid", "shift_name": "Setengah Hari", "shift_code": "STG", "shift_color": "#a855f7" }
      ],
      "working_days": ["mon", "tue", "wed", "thu", "fri", "sat"],
      "employee_count": 12,
      "created_at": "2026-01-01T00:00:00Z",
      "updated_at": "2026-01-01T00:00:00Z"
    }
  ],
  "meta": {
    "pagination": { "page": 1, "per_page": 20, "total_items": 1, "total_pages": 1, "next": null, "prev": null }
  }
}
```
- `weekly_shifts` (fixed) berurutan `mon`..`sun`, hanya hari yang punya shift; hari yang tidak ada = libur. `working_days` adalah turunan untuk pembaca lama.
- `shift_name`/`shift_code`/`shift_color` opsional (bisa absen bila shift tidak ditemukan).
- List filter: `search`, `mode` (`fixed`/`rotation`), `active` (`true`/`false`).

`POST /attendance/schedule-patterns`
```json
{
  "name": "Senin–Sabtu (Jumat pendek)",
  "mode": "fixed",
  "weekly_shifts": {
    "mon": "shift-uuid-reguler",
    "tue": "shift-uuid-reguler",
    "wed": "shift-uuid-reguler",
    "thu": "shift-uuid-reguler",
    "fri": "shift-uuid-jumat",
    "sat": "shift-uuid-setengah-hari"
  },
  "color": "#0ea5e9",
  "description": "Sabtu setengah hari"
}
```
Mode rotation:
```json
{
  "name": "Regu A",
  "mode": "rotation",
  "rotation_sequence": [
    { "shift_id": "shift-uuid-pagi", "days": 3 },
    { "shift_id": "shift-uuid-malam", "days": 3 },
    { "is_off": true, "days": 1 }
  ],
  "anchor_date": "2026-01-01",
  "phase_offset": 0
}
```
- Fixed: `weekly_shifts` wajib ≥1 entri; key harus `mon`..`sun`; value tidak boleh kosong; semua shift harus aktif. Field rotation diabaikan/dibersihkan.
- Rotation: `rotation_sequence` wajib; `cycle_length` boleh 0 (diturunkan); `anchor_date` wajib.

`PATCH /attendance/schedule-patterns/{id}` — field yang dikirim menggantikan nilai lama; `mode` tidak bisa diubah. `weekly_shifts` non-null **mengganti seluruh map** (map kosong ditolak karena fixed wajib ≥1 entri). Response = objek pola (sama seperti item list).

`DELETE /attendance/schedule-patterns/{id}` → `204`. Ditolak bila masih ada karyawan memakai pola. `POST /{id}/activate` → objek pola.

`POST /attendance/schedule-patterns/{id}/generate`
```json
{ "date_from": "2026-02-01", "date_to": "2026-02-28" }
```
```json
{ "success": true, "data": { "employees": 12, "generated": 336, "skipped_manual": 0 } }
```
Hanya untuk rotation (maks 366 hari). Baris `source: manual` tidak ditimpa; fixed tidak perlu generate.

---

## 3. GET /attendance/summary
Rekap per karyawan untuk satu rentang tanggal — data yang sama dikonsumsi Payroll (lewat `attendance.Contract.GetSummary`) sebagai variabel formula.

`GET /attendance/summary?date_from=2026-01-01&date_to=2026-01-31&employee_id=emp_01H8...`
(`period=2026-01` = singkatan untuk bulan kalender; Attendance tidak mengenal periode payroll — Payroll yang menerjemahkan periode menjadi rentang.)

**Filter (termasuk Working Time Filter):**
| Param | Fungsi |
|---|---|
| `period` / `date_from` / `date_to` | Rentang waktu |
| `employee_id` / `branch_id` / `department_id` | Cakupan subjek |
| `shift_id` | Filter shift tertentu |
| `work_time[status]` | Filter nilai status (03 §4). Boleh beberapa (diulang atau dipisah koma) — record harus memuat **semua** nilai, mis. `work_time[status]=late,overtime` |
| `work_time[min_hours]` / `work_time[max_hours]` | Filter jam kerja (mis. < 4 jam / > 10 jam) |
| `work_time[has_overtime]` | Hanya yang ada lembur |
| `work_time[has_late]` | Hanya yang telat |

> **Working Time Filter** (`work_time[...]`) memudahkan HR menyaring berdasar perilaku waktu kerja — mis. "siapa yang lembur bulan ini", "siapa yang jam kerjanya kurang", "siapa yang sering telat" — untuk laporan & tindak lanjut.
```json
{
  "success": true,
  "data": {
    "employee_id": "emp_01H8...",
    "work_days": 22,
    "present_days": 20,
    "late_count": 3,
    "late_minutes": 40,
    "absent_days": 1,
    "scheduled_days": 22,
    "incomplete_days": 0,
    "early_leave_count": 1,
    "early_leave_minutes": 30,
    "auto_clock_out_count": 0,
    "holiday_count": 1,
    "day_off_count": 8,
    "holiday_worked_days": 0,
    "day_off_worked_days": 0,
    "actual_work_minutes": 9600,
    "duty_call_days": 0,
    "shift_days": [{ "shift_id": "...", "shift_code": "DAY", "shift_name": "Day", "days": 22 }],
    "overtime_hours": 6,
    "overtime_weighted_hours": 10.5,
    "overtime": {
      "total_eligible_minutes": 360,
      "total_weighted_minutes": 630,
      "components": [
        { "component_code": "OT1", "component_name": "Jam pertama", "minutes": 60, "weighted_minutes": 90 },
        { "component_code": "OT2", "component_name": "Jam berikutnya", "minutes": 300, "weighted_minutes": 540 }
      ],
      "pending_review_count": 0
    },
    "leave": {
      "paid_days": 1,
      "unpaid_days": 0.5,
      "by_type": [
        { "type_code": "ANNUAL", "type_name": "Cuti Tahunan", "paid": true, "days": 1 },
        { "type_code": "UNPAID", "type_name": "Cuti Tanpa Gaji", "paid": false, "days": 0.5 }
      ]
    }
  }
}
```

Catatan perhitungan:
- `overtime_*` berasal dari **OT transaction `validated`** dengan `effective_date` di dalam rentang (bukan lagi dari `overtime_requests` yang approved). Blok `overtime` muncul bila `date_from` & `date_to` sama-sama terisi.
- `scheduled_days` / `shift_days` memakai snapshot `scheduled_shift_id` di record — shift dari pola **fixed** ikut terhitung walau tidak di-generate ke tabel `schedules`. `duty_call_days` hanya dari baris `schedules` dengan `duty_call`.
- Counter jenis hari (`holiday_count`, `day_off_count`, `scheduled_days`) mengandalkan setiap hari punya record — dijamin oleh evaluasi periode (`POST /attendance/records/evaluate`, sampai kemarin).
- `actual_work_minutes` tidak menghitung hari dengan auto clock-out.
- Blok `leave` diambil dari modul Leave (cuti approved, hanya hari di dalam rentang, pro-rata per hari kerja) — angka yang sama dengan `paid_leave_days` / `unpaid_days` / `leave_days_<KODE>` di payroll. Muncul bila `date_from` & `date_to` terisi.
- Rekap ini adalah data **mentah** yang disediakan Attendance; Payroll mengadaptasinya menjadi variabel formula (payroll `07` §1.1). UI-nya: Attendance → **Payroll Rekap Summary** (dibaca lewat §3a).

### 3a. GET /attendance/summary/matrix

Angka yang sama dengan §3, disusun seperti laporan register payroll (`/payroll/reports/register`): satu baris per karyawan, satu kolom per variabel formula payroll, dikelompokkan dengan subtotal dan grand total. Ini **alat cek sebelum run payroll**, bukan laporan final — angkanya live dan masih bisa berubah sampai periode dikunci.

Query:

| Param | Keterangan |
|---|---|
| `date_from`, `date_to` | Wajib (atau `period=YYYY-MM`) |
| `branch_id` | Opsional; dibatasi scope cabang pemanggil |
| `org_unit_id` | Opsional; unit tersebut + semua sub-unitnya. Dengan filter ini, grup department di-roll up ke anak langsung unit tersebut |
| `group_by` | `department` (default), `branch`, `none` |
| `format` | `xlsx` → download Excel; selain itu JSON |
| `sections` | Khusus xlsx: daftar section kolom dipisah koma (`presence,punctuality,dayTypes,overtime,otComponents,leave,leaveTypes,shifts`); kosong = semua |
| `hide_empty` | Khusus xlsx: `true` membuang kolom yang nol untuk semua karyawan |
| `duration` | Khusus xlsx: `hours` menampilkan kolom menit dalam jam |

Response (JSON):

```json
{
  "date_from": "2026-11-01", "date_to": "2026-11-30",
  "org_unit": { "id": "…", "name": "Operations" },
  "group_by": "department",
  "columns": [
    { "key": "present_days", "label": "Hadir", "section": "presence", "unit": "days" },
    { "key": "ot_min_OT1", "label": "Lembur OT1", "section": "otComponents", "unit": "minutes", "code": "OT1" },
    { "key": "shift_days_PAGI", "label": "Shift PAGI", "section": "shifts", "unit": "days", "code": "PAGI", "shift_id": "…" }
  ],
  "groups": [
    { "key": "…", "label": "Ops North",
      "rows": [ { "employee_id": "…", "employee_number": "E001", "full_name": "Ani", "department": "Ops North", "branch": "Jakarta", "pending_review": 0, "values": [20, 90, 18] } ],
      "subtotal": [20, 90, 18] }
  ],
  "total": [20, 90, 18],
  "employees": 1,
  "pending_review": 0
}
```

- `columns[].key` = nama variabel payroll; `values`, `subtotal`, `total` sejajar dengan `columns`. Satuan mentah (menit tetap menit).
- Label kolom & label grup "Semua karyawan" / "Tanpa departemen" / "Tanpa cabang" mengikuti `Accept-Language`.
- `pending_review` = transaksi lembur yang masih menunggu review; selama > 0, run payroll untuk rentang ini ditolak.
- XLSX: layout sama dengan laporan payroll (judul, baris periode/filter, header label + satuan dengan nama variabel di baris kedua, baris grup, subtotal, grand total, freeze pane).

`GET /attendance/overtime/transactions/summary` menerima `period=YYYY-MM` atau `date_from`/`date_to` dan kini juga mengembalikan `weighted_minutes`.

---

## 4. POST /attendance/overtime

```json
{
  "employee_id": "emp_123",
  "date": "2026-10-26",
  "planned_start_at": "2026-10-26T17:00:00+07:00",
  "planned_end_at": "2026-10-26T20:00:00+07:00",
  "reason": "Closing akhir bulan",
  "task_description": "Rekonsiliasi stok"
}
```
`requested_minutes` diturunkan dari window (180). Window boleh melewati tengah malam. Maksimal satu request pending/approved per karyawan per tanggal (`OVERTIME_REQUEST_EXISTS`).

### POST /attendance/overtime/{id}/approve
```json
{ "approved_end_at": "2026-10-26T19:00:00+07:00", "note": "Sampai 19:00 saja" }
```
`approved_end_at` opsional; tanpa field ini seluruh window disetujui. Nilai di luar window ditolak. Reviewer tidak boleh menyetujui request miliknya sendiri (`OVERTIME_SELF_APPROVAL`). Request adalah otorisasi — durasi aktual dihitung dari absensi (lihat [13](./13-overtime-management.md)).

## 3c. Approval berjenjang (lembur & koreksi)

Bila tenant punya policy approval aktif untuk `overtime_request` / `attendance_correction` (HR Setting → Approval Policies), dokumen yang diajukan **sesudahnya** dirutekan lewat engine approval ([modules/approval](../approval/README.md)). Tanpa policy: tetap satu langkah oleh pemegang `attendance:approve` (perilaku lama). Dokumen yang sudah pending sebelum policy dibuat tetap satu langkah.

| Aspek | Aturan |
|---|---|
| Siapa yang memutuskan | Approver step aktif. Step `any_approver`: pemegang `attendance:approve` dalam branch scope, bukan pemilik/pengaju. Route approve/reject tidak lagi digate permission; handler/engine yang memeriksa. |
| Lembur — step antara | Approve step antara tidak mengubah status (tetap `pending`). `approved_end_at` dari step antara disimpan sebagai **batas** window; step berikutnya hanya boleh mempersingkat lagi (`INVALID_OVERTIME_ARGUMENT` bila melebihi). Step terakhir menyetujui dengan batas tersebut. |
| Koreksi — step antara | Koreksi tetap `pending`; record absensi baru diubah saat step terakhir menyetujui (cek periode payroll terkunci tetap berlaku). |
| Semua step terlewati | Dokumen langsung disetujui saat diajukan (koreksi langsung diterapkan). |
| Reject | Lembur: status `rejected`, claim hari dilepas. Koreksi: `rejected`, record tidak berubah. |
| Cancel lembur | Approval yang berjalan ikut dibatalkan. |
| List | `GET /attendance/overtime`, `/me/overtime`, `/corrections`, `/me/corrections`: item pending membawa `approval_routed`, `current_approver_user_id`, `can_decide`. |
| Inbox | Kedua dokumen tampil di `GET /approval/inbox` dan `GET /approval/requests/{type}/{id}` (detail: window rencana, absensi aktual / nilai lama → baru, absensi hari itu). |

---

## 4b. Import hari libur dari kalender eksternal

Sumber saat ini: [api-libur opica](https://app.opica.id/api-libur/) — gabungan `/api` (libur nasional & cuti bersama) dan `/api/hari-nasional` (hari peringatan). Hasil di-cache di server 6 jam per (tahun, bulan).

### GET /attendance/holidays/external?year=2026&month=12
`year` wajib (2000–2100), `month` opsional (1–12). **Tidak menyimpan apa pun.** Setiap baris belum punya kategori (`type: null` → *Uncategorized*) dan belum ditentukan libur/tidak (`is_observed: null`) — user memetakannya di UI.
```json
{
  "success": true,
  "data": [
    { "date": "2026-12-22", "name": "Hari Ibu", "source": "national_observance", "source_type": "sosial",
      "description": null, "is_public_holiday": false, "type": null, "is_observed": null, "already_exists": false },
    { "date": "2026-12-25", "name": "Hari Raya Natal", "source": "national_holiday", "source_type": "libur_nasional",
      "description": null, "is_public_holiday": null, "type": null, "is_observed": null,
      "already_exists": true, "existing_holiday_id": "…" }
  ]
}
```
`source`: `national_holiday` (libur resmi/cuti bersama) atau `national_observance` (peringatan; `is_public_holiday` hanya petunjuk dari sumber). `already_exists`: tenant sudah punya libur dengan tanggal + nama sama (case-insensitive).

### POST /attendance/holidays/bulk
```json
{ "items": [
  { "date": "2026-12-24", "name": "Cuti Bersama Hari Raya Natal", "type": "collective_leave", "is_observed": false },
  { "date": "2026-12-25", "name": "Hari Raya Natal", "type": "national", "is_observed": true, "overtime_multiplier": 2.0 }
] }
```
Maks 500 item. `type` (kode `holiday_category` aktif) dan `is_observed` **wajib** per item. Satu item invalid → `422 INVALID_HOLIDAY_ARGUMENT` (pesan diawali `row N:`) dan tidak ada yang disimpan. Item yang sudah ada (tanggal + nama) di-skip, bukan error.

**Response `201 Created`**
```json
{ "success": true, "data": { "created": [ { "id": "…", "date": "2026-12-24", "type": "collective_leave", "type_name": "Collective Leave (Cuti Bersama)", "is_observed": false, "…": "…" } ],
  "skipped": [ { "date": "2026-12-25", "name": "Hari Raya Natal", "reason": "already_exists" } ] } }
```

---

## 5. Ringkasan Error

| Code | HTTP | Arti |
|---|---|---|
| `FEATURE_NOT_IN_PLAN` | 403 | Tenant tak berlangganan fitur attendance |
| `OUTSIDE_GEOFENCE` | 422 | Clock-in di luar area kerja |
| `OUTSIDE_CLOCK_WINDOW` | 422 | Clock-in/out di luar `clock_in_window`/`clock_out_window` shift |
| `ALREADY_CLOCKED_IN` | 409 | Sudah clock-in & belum clock-out |
| `NO_SCHEDULE` | 422 | Tidak ada jadwal & tanpa default |
| `ON_LEAVE` | 409 | Clock-in saat cuti seharian (approved); cuti setengah hari tidak diblokir |
| `WIFI_NOT_CONNECTED` · `OUTSIDE_OFFICE_WIFI` · `WIFI_UNVERIFIABLE` · `OUTSIDE_WORK_AREA` | 422 | WiFi kantor wajib tidak terpenuhi, lihat [`14-office-wifi.md`](./14-office-wifi.md) §4.4 |
| `CORRECTION_NOT_ALLOWED` | 409 | Periode sudah dikunci Payroll |
| `PAYROLL_PERIOD_LOCKED` | 409 | Tanggal ada di periode payroll terkunci — input record manual & pengajuan koreksi ditolak |
| `VALIDATION_ERROR` | 400/422 | Input tidak valid |
| `INVALID_HOLIDAY_ARGUMENT` | 422 | Data libur / parameter import tidak valid |
| `HOLIDAY_SOURCE_UNAVAILABLE` | 502 | Kalender libur eksternal gagal diakses |
