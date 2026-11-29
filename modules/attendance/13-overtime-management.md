# 13 · Overtime Management

Pengelolaan lembur end-to-end di modul Attendance: aturan lembur (Overtime Rule) yang terpusat, klasifikasi hari dari modul sumber, dua sumber otorisasi (kuota auto-approve per day type dan Overtime Request, diajukan karyawan atau diterbitkan HR lewat SPL), realisasi dari data kehadiran, transaksi final dengan breakdown per komponen OT, dan rekap per periode yang siap dikonsumsi Payroll.

Semua durasi dalam **menit**.

---

## 1. Alur

```
HR Setting → Overtime Rules        : master rule + day types + tiers (OT1, OT2, …) + break; banyak rule boleh aktif
HR Setting → Working Patterns      : tiap pattern memilih overtime rule (schedule_patterns.overtime_rule_id)
HR Setting → Working Time (shift)  : pengukuran OT: mulai setelah / pembulatan / toleransi
Karyawan / HR → Overtime Request   : window rencana (mulai–selesai) → approve (boleh dipersingkat) / reject / cancel
Atasan / HR → SPL (bulk request)   : header bernomor + satu request approved per karyawan → issued / cancelled
Attendance                         : clock in/out, mesin, koreksi → attendance_records
Overtime processing                : fakta attendance + approval (request / kuota) + rule → overtime transaction + breakdown
HR → Daily Records                 : Evaluate (record + lembur), lihat hasil lembur per hari, review "needs review"
Attendance summary (per periode)   : total menit per komponen OT → dikonsumsi Payroll
```

Processing berjalan:
- otomatis **harian** (job `attendance.overtime.process_daily`, 02:00 UTC, memproses 3 hari terakhir s.d. kemarin);
- **setiap data harinya berubah**: clock-out, input manual HR, koreksi diterapkan (best-effort, setelah perubahannya tersimpan);
- setelah request di-review atau di-cancel, dan setelah SPL diterbitkan atau dibatalkan (best-effort);
- lewat **Evaluate** di Daily Records (dan evaluasi periode oleh payroll): punch mesin → daily record → lembur, untuk cabang dan rentang yang sama. Hari yang gagal masuk `errors`; hari yang dilewati beserta alasannya ada di `overtime.messages`.

Tenant tanpa benefit `attendance.overtime` tidak dihitung lemburnya (job harian mengikuti tenant yang memakai overtime rule).

Processing **idempoten**: input yang sama tidak mengubah apa pun.

---

## 2. Overtime Rule

Master konfigurasi. Tenant boleh punya banyak rule aktif; **Working Pattern** memilih rule yang dipakai (`schedule_patterns.overtime_rule_id`).

| Bagian | Isi |
|---|---|
| Header | `code`, `name`, kebijakan `unauthorized_policy` & `excess_policy` |
| Day Type (milik rule) | `code` = salah satu kode klasifikasi (§3, konstanta — kode lain ditolak `INVALID_OVERTIME_RULE_ARGUMENT`), `name`, `sequence` = **prioritas**, `active`, `unauthorized_auto_minutes` & `excess_auto_minutes` = **kuota auto-approve** (§5.3; 0–1440, wajib diisi bila policy terkait `auto_approved`, harus 0 bila tidak) |
| OT Component (master tenant, `overtime_components`) | `code` (unik per tenant, `^[A-Z][A-Z0-9_]{0,29}$`, **tetap** setelah dibuat), `name`, `description`, `sort_order`, `active`. Tidak bisa dinonaktifkan selama dipakai tier rule aktif (`OVERTIME_COMPONENT_IN_USE`) |
| Detail / Tier (milik day type) | `component_code` (harus kode OT Component tenant; kode baru harus aktif, kode yang sudah dimiliki rule boleh nonaktif; `component_name` diisi dari master), rentang `(minute_from, minute_to]` dari lembur eligible hari itu (kosong = tak terbatas; UI mengisinya dalam jam × 60), `multiplier` |
| Break (milik day type) | `min_overtime_minutes` (ambang, 1–1440, unik per day type) dan `break_minutes` (> 0, < ambang). Lihat §2.1 |

Aturan validasi tier untuk setiap day type:
- dimulai dari 0, dan setiap tier mulai di `minute_to` tier sebelumnya;
- tidak boleh ada celah atau tumpang tindih;
- hanya tier terakhir yang boleh terbuka.

Tier terakhir yang tertutup berarti lembur di atasnya tidak dihitung.

Contoh pembagian, `WORKING_DAY`: OT1 0–60 ×1.5, OT2 60+ ×2 dengan 180 menit eligible menghasilkan **OT1 = 60, OT2 = 120**.

**Kebijakan eligibility** (konstanta sistem, dipilih per rule):

| Nilai | Arti |
|---|---|
| `not_eligible` | Menit dicatat, tidak pernah eligible |
| `needs_review` | Transaksi menunggu HR menentukan menit eligible |
| `auto_approved` | Eligible otomatis s.d. kuota day type (`unauthorized_auto_minutes` / `excess_auto_minutes`); di atas kuota tidak eligible |

**Rule per Working Pattern** — Rule tidak lagi "satu aktif per tenant". Saat processing, rule di-resolve dari career path karyawan di tanggal itu: assignment → `pattern_id` → `schedule_patterns.overtime_rule_id` → rule.
- create / activate rule tidak menyentuh rule lain;
- karyawan tanpa pattern, pattern tanpa rule, atau rule nonaktif → *skipped* (dengan alasan);
- migration `20261126000003_overtime_rule_per_pattern` mengisi `overtime_rule_id` semua pattern dengan rule yang aktif sebelumnya.

### 2.1 Break (potongan istirahat)

Per day type, daftar tier `{min_overtime_minutes, break_minutes}`. Saat processing, setelah day type ter-resolve: `break = break_minutes` dari tier **tertinggi** yang `aktual ≥ min_overtime_minutes` (0 bila tidak ada), lalu `aktual = aktual − break` **sebelum** realisasi (perbandingan dengan approved / kuota) dan breakdown tier. Nilai break disimpan di `facts_snapshot.break_minutes`, tier break di `rule_snapshot.day_type.breaks` (keduanya `omitempty` → input hash transaksi lama tidak berubah).

Contoh `WORKING_DAY` break ≥240 → 30, ≥480 → 60; request 180, aktual 180 → break 0; aktual 300 → 270 (`EXCEEDS_APPROVAL`).

---

## 3. Klasifikasi Hari

Overtime tidak menentukan sendiri jenis harinya. Modul sumber memberikan klasifikasi lewat kontrak *classification provider*. Kode klasifikasi adalah konstanta aplikasi, bukan tabel.

| Sumber | Kode | Kapan |
|---|---|---|
| Schedule | `WORKING_DAY` | Jadwal karyawan punya shift di tanggal itu (fixed pattern, atau baris jadwal rotasi/manual) |
| Schedule | `REST_DAY` | Jadwal libur di tanggal itu |
| Holiday Calendar | `HOLIDAY` | Ada holiday yang *observed* untuk cabang/tenant |

Catatan perilaku:
- Karyawan **rotasi** tanpa jadwal ter-generate tidak mendapat klasifikasi schedule. Processing akan menolak tanggal itu ("no schedule"), bukan menebak.
- **Pencocokan** dilakukan langsung antara kode klasifikasi dan `code` day type. Bila satu tanggal punya beberapa klasifikasi (mis. `REST_DAY` + `HOLIDAY`), day type dengan `sequence` **terkecil** yang dipakai.
- Klasifikasi tanpa pasangan day type menghasilkan error eksplisit `OVERTIME_DAY_TYPE_NOT_MATCHED`.

---

## 4. Pengukuran OT (Attendance Rule)

| Field | Arti |
|---|---|
| `ot_threshold_min` | **OT mulai setelah**: menit sebelum `jam pulang + threshold` tidak dihitung. Contoh: pulang 17:00, threshold 30, clock out 17:45 → 15 menit. |
| `ot_rounding_min` | **Satuan pembulatan** (0 = tanpa pembulatan) |
| `ot_tolerance_min` | **Toleransi**: sisa ≥ `rounding − tolerance` disubsidi menjadi satu unit penuh (0 = selalu dibulatkan ke bawah) |

Contoh dengan unit 30 dan toleransi 5: 24 → 0, 25 → 30, 54 → 30, 55 → 60.

Validasi: `0 ≤ tolerance < rounding`.

**Lembur aktual:**
- **Hari kerja**: `overtime_minutes` dari attendance record, yaitu waktu setelah jam pulang yang sudah melewati threshold, pembulatan, dan toleransi.
- **Hari libur / rest day**: seluruh durasi clock in–out, dengan pembulatan dan toleransi tanpa threshold.

---

## 5. Otorisasi Lembur

Otorisasi menentukan **berapa menit yang disetujui** (approved). Otorisasi **bukan** sumber durasi aktual — durasi aktual selalu dari attendance (§4).

Ada dua sumber, dengan urutan prioritas:

| Prioritas | Sumber | `approval_source` |
|---|---|---|
| 1 | **Overtime Request** approved, diajukan sendiri (§5.1) atau dari SPL (§5.2) — paling banyak satu per karyawan per tanggal (§5.4) | `request` |
| 2 | **Kuota auto-approve** day type (§5.3), hanya bila tidak ada dokumen dan `unauthorized_policy = auto_approved` | `quota` |
| — | Tidak ada keduanya → lembur *unauthorized* | (kosong) |

Dokumen **menggantikan** kuota, bukan menambah: hari dengan SPL 3 jam dan kuota 2 jam → approved 3 jam; request approved 1 jam dan kuota 2 jam → approved 1 jam.

### 5.1 Overtime Request

Pengajuan per karyawan per tanggal (bottom-up), dari ESS atau HR atas nama karyawan.

| Field | Keterangan |
|---|---|
| `date` | Tanggal kerja lembur |
| `planned_start_at` / `planned_end_at` | Window rencana; boleh melewati tengah malam |
| `requested_minutes` | Diturunkan dari window |
| `approved_end_at` / `approved_minutes` | Approval boleh **mempersingkat** window, tidak boleh memperpanjang |
| `reason`, `task_description`, `review_note` | |

Status: `pending` → `approved` / `rejected`; `cancelled` bisa dari pending, atau dari approved sebelum waktu mulai.

Aturan:
- Maksimal satu request *pending/approved* per karyawan per tanggal, dan termasuk request dari SPL (§5.4).
- Reviewer tidak boleh menyetujui request miliknya sendiri.
- Bila `ot_requires_approval = false`, request langsung approved untuk seluruh window.

### 5.2 SPL (Surat Perintah Lembur) — bulk Overtime Request

Instruksi lembur dari HR/atasan untuk **satu tanggal kerja dan banyak karyawan**. SPL adalah **header** (`overtime_batches`) di atas OT request: tiap karyawan mendapat **satu Overtime Request miliknya sendiri**, langsung `approved` tanpa approval berjenjang. Request yang diajukan sendiri tidak punya header (`batch_id` kosong).

| Bagian | Isi |
|---|---|
| Header | `number`, `work_date`, `branch_id?`, `title?`, `task_description` (wajib), `reason?`, `issuer_employee_id?` (penanda tangan), `issued_by`, `issued_at` |
| Request (per karyawan) | Overtime Request biasa (§5.1) dengan `batch_id`; `task_description` kosong mengikuti header |

Aturan:
- **Tanpa draft.** Menerbitkan (`attendance:approve`) dalam satu transaksi: mengunci hari semua karyawan (§5.4), mengambil nomor `SPL/{YYYY}/{MM}/{NNNN}` (urut per tenant per bulan `work_date`, tabel `document_sequences`), menyimpan header dan semua request. Satu karyawan bentrok → semuanya batal (`OVERTIME_BATCH_CONFLICT`, menyebut karyawannya).
- Penerbit tidak boleh mencantumkan dirinya sendiri (`OVERTIME_SELF_APPROVAL`).
- Header tidak bisa diedit; salah isi → batalkan lalu terbitkan ulang.
- Status **diturunkan** dari request: `issued` selama ada request approved, `cancelled` bila tidak ada.
- Membatalkan SPL (`attendance:approve`): hanya **sebelum jam mulai** request aktif paling awal, semua request ikut batal.
- Membatalkan satu karyawan: `POST /attendance/overtime/{id}/cancel`, sebelum jam mulainya. Untuk request SPL butuh `attendance:approve`.
- Karyawan **tidak bisa** membatalkan request SPL miliknya (`OVERTIME_REQUEST_NOT_CANCELLABLE`). Ia bebas merealisasi atau tidak: tanpa kehadiran lembur tidak ada transaksi.

**Dokumen PDF** (hanya SPL, bukan request tunggal): `GET …/overtime-batches/{id}/pdf`. Isi: kop tenant/cabang, judul & nomor, tanggal lembur, uraian tugas, tabel karyawan (No, NIK, Nama, Jam, Durasi, Uraian Tugas, Paraf), blok tanda tangan Pemberi Perintah & Mengetahui HRD. SPL `cancelled` diberi watermark **DIBATALKAN**. Jam ditampilkan dalam zona waktu cabang (fallback tenant).

> Menggantikan Overtime Order (aggregate terpisah dengan draft dan baris) sejak migration `20261129000001`. Data Overtime Order lama tidak dimigrasikan. Catatan perubahan: [plans/2026-11-29](../../plans/2026-11-29-spl-bulk-overtime-request.md).

### 5.3 Policy `auto_approved` & Kuota per Day Type

Kedua policy (`unauthorized_policy`, `excess_policy`) boleh `auto_approved`. Masing-masing punya kuota sendiri per day type, **wajib** untuk setiap day type aktif bila policy-nya `auto_approved`, dan **tidak boleh** diisi bila policy lain (`INVALID_OVERTIME_RULE_ARGUMENT`).

| Kuota | Berlaku bila | Arti |
|---|---|---|
| `unauthorized_auto_minutes` (U) | `unauthorized_policy = auto_approved` | Hari **tanpa dokumen**: lembur s.d. U dihitung approved (`approval_source = quota`) |
| `excess_auto_minutes` (E) | `excess_policy = auto_approved` | Kelebihan dari approved (dokumen **atau** U) tetap eligible s.d. E |

Di atas kuota → tidak eligible (hangus), tanpa review.

Contoh `WORKING_DAY`, U = 120, E = 60, kedua policy `auto_approved`:

| Kasus | Aktual | Eligible |
|---|---|---|
| Tanpa dokumen | 0 | tidak ada transaksi (karyawan tidak merealisasi) |
| Tanpa dokumen | 90 | 90 (`PARTIALLY_REALIZED`) |
| Tanpa dokumen | 240 | 120 + 60 = 180 (`EXCEEDS_APPROVAL`, 60 hangus) |
| Request / SPL 180 | 270 | 180 + 60 = 240 (30 hangus) |

Bila hanya `unauthorized_policy = auto_approved`, kelebihan dari U mengikuti `excess_policy` (`not_eligible` → hangus, `needs_review` → HR memilih U…aktual). Request yang di-reject/cancel membuat kuota U berlaku lagi untuk hari itu.

### 5.4 Kunci satu dokumen per hari (approval claim)

Tabel `overtime_approval_claims`, unik per `(tenant_id, employee_id, work_date)`, mencatat dokumen mana yang memegang hari karyawan (`source` = `request`, `source_id` = id request). Unique index menjamin tidak ada dua dokumen, termasuk saat race.

| Dokumen | Mengambil claim | Melepas claim (status negatif) |
|---|---|---|
| Overtime Request | submit (pending/approved) | rejected, cancelled |
| Request SPL | SPL diterbitkan | request atau SPL-nya cancelled |

Dokumen kedua untuk hari yang sama ditolak (`OVERTIME_DAY_ALREADY_CLAIMED` untuk request, `OVERTIME_BATCH_CONFLICT` untuk SPL) sampai dokumen pertama dalam status negatif. Karena pembatalan hanya bisa sebelum jam mulai, setelah lembur terjadi sumber approval transaksi stabil.

### 5.5 Clock in di day off & hari libur

Day off (tanpa shift) dan hari libur (`holiday`, termasuk yang punya shift terjadwal) adalah hari lembur. Clock in lewat aplikasi di hari itu **hanya** boleh dengan dokumen:

| Kondisi | Clock in |
|---|---|
| Request **approved** (sendiri atau dari SPL) untuk tanggal itu | Boleh, mulai `start − ot_clock_in_lead_min` (attendance rule, default 60 menit) |
| Request **pending**, Auto quota saja, atau tanpa dokumen | Ditolak `OVERTIME_NOT_APPROVED` |
| Terlalu awal | Ditolak `OUTSIDE_OVERTIME_WINDOW` (pesan berisi jam buka) |
| Cuti | Perilaku lama (tanpa cek dokumen) |

- Window dokumen **menggantikan** clock window shift. Clock out bebas setelah clock in.
- Auto clock-out menutup sesi di **jam selesai dokumen**. *Sweep auto clock-out saat ini dimatikan di backend*, jadi sesi yang lupa ditutup tetap `incomplete` sampai dikoreksi.
- `GET /attendance/me/today` menambahkan `day_kind`, `overtime_required`, dan `overtime_access {source, label, start, end}` (`source` selalu `request`; `label` = nomor SPL bila request dari SPL). ESS menonaktifkan tombol Clock In bila `overtime_required` tanpa `overtime_access`.
- **Mesin absensi dan input manual HR tidak diblokir.** Data mesin di hari libur tanpa dokumen tetap tercatat; lemburnya mengikuti `unauthorized_policy` (atau Auto quota bila day type punya).
- Menit lembur tercatat juga di attendance record (`overtime_minutes`, lihat `03` §4).

---

## 6. Realisasi & Transaksi

| Kondisi | `realization_status` | Eligible default |
|---|---|---|
| Tanpa dokumen dan tanpa kuota, ada lembur | `UNAUTHORIZED` | 0 (needs_review: HR memilih 0…aktual) |
| Approved, tidak ada lembur | tidak ada transaksi (`NOT_REALIZED` hanya pada data lama; di-*void* saat diproses ulang) | — |
| Aktual < approved | `PARTIALLY_REALIZED` | aktual |
| Aktual = approved | `AUTHORIZED` | aktual |
| Aktual > approved | `EXCEEDS_APPROVAL` | approved (needs_review: HR memilih approved…aktual) |

Kondisi yang tidak menghasilkan transaksi (dilaporkan sebagai *skipped*):
- request masih pending;
- tidak ada dokumen, tidak ada lembur (termasuk hari dengan kuota yang tidak direalisasi);
- karyawan belum clock out;
- hari cuti approved;
- karyawan tidak punya working pattern, pattern tanpa overtime rule, atau rule-nya nonaktif;
- day type tidak cocok.

**Transaksi** menyimpan hasil final per karyawan per tanggal beserta snapshot:
- assignment (career path), pattern, schedule, shift;
- attendance rule, overtime rule;
- klasifikasi sumber, day type, tier;
- fakta attendance dan otorisasi (`approval_source`, request, approved window & menit).

Status: `pending_review`, `validated`, `void`.

**Breakdown** menyimpan menit per komponen OT (snapshot tier dan multiplier), **tanpa** rate atau nominal. Menghitung nominal adalah tugas Payroll.

---

### 6.1 Lembur di Daily Records

Transaksi adalah mesin hitung dan sumber payroll; user melihat hasilnya di Daily Records. Transaksi regular hanya dibuat bila ada menit lembur, jadi selalu berasal dari satu daily record. Sebaliknya satu record punya 0 atau 1 transaksi regular aktif, ditambah adjustment bila ada.

Field `overtime` di `GET /attendance/records`, `GET /attendance/me`, `GET /attendance/me/today`, dan response clock-out (`null` bila plan tanpa lembur), filter `overtime_status` di daftar record:

| `status` | Arti |
|---|---|
| `none` | Tidak ada lembur |
| `paid` / `partly_paid` / `not_paid` | Semua / sebagian / tidak ada menit yang dihitung |
| `needs_review` | Menunggu keputusan HR |
| `waiting_approval` | Overtime request hari itu masih pending (didahulukan) |
| `not_calculated` | Ada menit lembur tetapi belum ada hasil (mis. tanpa overtime rule) |

`worked_minutes` (setelah break), `approved_minutes`, `paid_minutes` (menit `validated` termasuk adjustment), `transaction_id`, `approval_source`, `approval_number` (nomor SPL), `components[]`.

## 7. Perubahan & Periode Terkunci

- **Input berubah** (koreksi clock, request, rule, jadwal) lalu diproses ulang: transaksi lama di-*void* dan diganti yang baru. Snapshot lama tetap tersimpan.
- **Periode payroll sudah terkunci** (run *closed*):
  - transaksi lama **tidak** diubah;
  - selisih per komponen dibukukan sebagai transaksi **adjustment** di periode berjalan (boleh negatif), dengan `adjusts_transaction_id`;
  - lembur yang belum pernah tercatat dibukukan langsung di periode berjalan;
  - transaksi yang butuh review di periode terkunci tidak diproses otomatis.
- Review transaksi ditolak bila periodenya terkunci.

---

## 8. Rekap untuk Payroll

`GET /attendance/summary?period=YYYY-MM` dan `attendance.Contract.GetSummary` menambahkan blok `overtime` per karyawan:

```json
"overtime": {
  "total_eligible_minutes": 300,
  "total_weighted_minutes": 510,
  "components": [
    { "component_code": "OT1", "component_name": "Overtime 1", "minutes": 120, "weighted_minutes": 180 },
    { "component_code": "OT2", "component_name": "Overtime 2", "minutes": 180, "weighted_minutes": 330 }
  ],
  "pending_review_count": 0
}
```

Rincian blok ini:
- Isinya hanya transaksi `validated` dengan `effective_date` di dalam rentang `date_from..date_to`, termasuk adjustment. `effective_date` = tanggal kerja untuk transaksi biasa; tanggal booking untuk transaksi/adjustment yang dibukukan ke periode terbuka karena periode asalnya sudah terkunci. (`payroll_period` tetap disimpan untuk listing, tapi tidak lagi dipakai rekap.)
- `weighted_minutes` = Σ durasi × multiplier tier.
- Kode komponen dinamis, mengikuti konfigurasi rule.
- `pending_review_count > 0` berarti rentang belum final — payroll menolak calculate run selama masih ada (lihat payroll `07` §1.3).

`overtime_hours` sekarang = `total_eligible_minutes / 60` dari transaksi ini (bukan lagi menit approved request), dan `overtime_weighted_hours` = `total_weighted_minutes / 60`. Payroll mengonsumsi variabel per komponen sebagai `ot_min_<KODE>` / `ot_wmin_<KODE>` (payroll `08` §2); daftar kodenya diambil dari master `overtime_components` (termasuk yang nonaktif), bukan dari tier rule.

---

## 9. API

| Method | Path | Izin |
|---|---|---|
| GET/POST | `/attendance/overtime-rules` | read·config / config |
| GET/PUT/DELETE | `/attendance/overtime-rules/{id}` | read·config / config |
| POST | `/attendance/overtime-rules/{id}/activate` | config |
| POST | `/attendance/overtime-rules/{id}/simulate` | config |
| GET | `/attendance/overtime-rules/classifications` | read·config |
| GET/POST | `/attendance/overtime-components` (`active`, `search`, `page`, `per_page`; tanpa `per_page` = semua) | read·config / config |
| GET/PUT/DELETE | `/attendance/overtime-components/{id}` (PUT tidak mengubah `code`) | read·config / config |
| POST | `/attendance/overtime-components/{id}/activate` | config |

- Body rule: tiap `day_types[]` menerima `breaks: [{id?, min_overtime_minutes, break_minutes}]`; response mengembalikan `breaks` (urut ambang, `sequence` 1..n).
- `simulate`: `minutes` = lembur aktual; response menambah `break_minutes` dan `net_minutes` (= minutes − break), breakdown dihitung dari `net_minutes`.
- Schedule pattern (`POST`/`PATCH /attendance/schedule-patterns`) menerima `overtime_rule_id` (PATCH: `""` = kosongkan, tidak dikirim = tetap); rule harus ada dan aktif. Response menambah `overtime_rule_id`, `overtime_rule_name`, `overtime_rule_active`. `GET /attendance/schedule-patterns?overtime_rule_id=<id>` menyaring pattern yang memakai rule tersebut.
| POST | `/attendance/overtime` | self / write |
| POST | `/attendance/overtime/{id}/approve` · `/reject` | approver step aktif atau approve ([05 §3c](./05-api-contract.md#3c-approval-berjenjang-lembur--koreksi)) |
| GET | `/attendance/overtime/{id}/approval` | read (scope), pemilik, atau approver |
| POST | `/attendance/overtime/{id}/cancel` `{note?}` | write; approve untuk request SPL |
| POST | `/attendance/me/overtime/{id}/cancel` | self (bukan request SPL) |
| GET | `/attendance/overtime` (`status`, `employee_id`, `branch_id`, `date_from`, `date_to`, `source=batch\|single`, `batch_id`) | read |
| GET | `/attendance/me/records/{id}/overtime` — sama, record sendiri | self |
| GET | `/attendance/records/{id}/overtime` — transaksi hari itu beserta adjustment | read |
| GET | `/attendance/overtime/transactions` *(deprecated, pakai Daily Records)* (`period`, `status`, `realization_status`, `employee_id`) | read |
| GET | `/attendance/overtime/transactions/{id}` | read |
| GET | `/attendance/overtime/transactions/summary?period=` | read |
| POST | `/attendance/overtime/transactions/process` *(deprecated, pakai Evaluate)* `{date_from, date_to, employee_ids?}` | write |
| POST | `/attendance/overtime/transactions/{id}/review` `{eligible_minutes, note}` | approve |
| GET | `/attendance/me/overtime/transactions` | self |
| GET | `/attendance/overtime-batches` (`status`, `branch_id`, `employee_id`, `date_from`, `date_to`), `/attendance/overtime-batches/{id}` | read |
| POST | `/attendance/overtime-batches` (terbitkan SPL) | approve |
| POST | `/attendance/overtime-batches/{id}/cancel` `{note?}` | approve |
| GET | `/attendance/overtime-batches/{id}/pdf` | read |
| GET | `/attendance/me/overtime-batches/{id}/pdf` | self (hanya SPL yang memuat dirinya) |

Seluruh route di atas berada di balik entitlement `attendance.overtime`.

---

## 10. Data Model

| Tabel | Isi |
|---|---|
| `overtime_rules` | Header rule + kebijakan |
| `overtime_rule_day_types` | Day type milik rule (`code`, `sequence` unik per rule), `unauthorized_auto_minutes`, `excess_auto_minutes` |
| `overtime_rule_details` | Tier per day type |
| `overtime_components` | Master kode OT per tenant (sumber variabel payroll `ot_min_/ot_wmin_<KODE>`) |
| `overtime_rule_day_type_breaks` | Tier break per day type (`min_overtime_minutes`, `break_minutes`) |
| `schedule_patterns.overtime_rule_id` | Rule yang dipakai pattern (nullable; null = lembur tidak diproses) |
| `overtime_requests` | + window rencana/approved, menit, `reason`, `review_note`, `cancelled_at`, `cancel_note`, `batch_id` (SPL, nullable); status + `cancelled` |
| `overtime_approval_claims` | Kunci satu dokumen (request) per karyawan per tanggal (§5.4) |
| `overtime_batches` | Header SPL; barisnya adalah `overtime_requests.batch_id` |
| `document_sequences` | Nomor urut dokumen per tenant, jenis (`SPL`), dan periode (`YYYY-MM`) |
| `overtime_transactions` | Hasil final + snapshot (`source_classifications`, `rule_snapshot`, `facts_snapshot`, `input_hash`), `approval_source` (`request` / `quota`) |
| `overtime_breakdowns` | Menit per komponen (snapshot tier) |

Kolom yang dihapus atau dihentikan:
- `holidays.overtime_multiplier` dihapus; multiplier kini milik day type rule.
- Index `idx_overtime_rules_tenant_single_active` dihapus (banyak rule boleh aktif).
- `overtime_requests.requested_hours/approved_hours/multiplier/is_holiday` tidak lagi ditulis dan akan dihapus oleh migration pembersihan.
