# 05 · API Contract

Prefix `/api/v1/payroll`. Envelope standar HRMS. Semua endpoint dijaga **Entitlement** (fitur `payroll`) + **RBAC**. Aksi kritikal (approve, pay, close) mendukung `Idempotency-Key`.

---

## Ringkasan Endpoint

### Komponen Gaji (katalog & assignment)
| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| GET | `/payroll/components` | Katalog komponen tenant | `payroll:read` |
| GET | `/payroll/components/variables` | Variabel formula selain kode komponen: konstanta sistem, variabel Attendance/Leave, dan variabel per kode tenant (`ot_min_/ot_wmin_<KODE>`, `leave_days_<KODE>`, `shift_days_<KODE>`) — `[{name, group, code?}]` | `payroll:read` |
| POST | `/payroll/components` | Buat komponen. Body menerima `sequence` (P1) dan `type` `earning` / `deduction` / `rate` (`rate`: tidak dibayar, dipakai formula; wajib `fixed`, tidak taxable/BPJS/one-time); PATCH menerima `sequence` dan `is_active` (komponen sistem tidak bisa dinonaktifkan). List menerima filter `is_active` | `payroll:config` |
| PATCH | `/payroll/components/{id}` | Ubah komponen | `payroll:config` |
| GET | `/payroll/employees/{id}/components` | Komponen milik karyawan | `payroll:read` |
| PUT | `/payroll/employees/{id}/components` | Set komponen & nilai karyawan | `payroll:config` |

### Salary Structure (P1)
| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| GET | `/payroll/structures` | Daftar structure (`?is_active=&search=`), dengan `job_grade_name` dan `component_count` | `payroll:read` |
| POST | `/payroll/structures` | Buat structure (`code`, `name`, `salary_type`, `job_grade_id`, `description`). Siklus bayar tidak di structure — ikut schedule (P4). Code dobel → `409 CONFLICT` | `payroll:config` |
| GET | `/payroll/structures/{id}` | Detail + komponen + override cabang | `payroll:read` |
| PATCH | `/payroll/structures/{id}` | Ubah field (kirim `""` untuk mengosongkan `job_grade_id` / `description`), termasuk `is_active` | `payroll:config` |
| PUT | `/payroll/structures/{id}/components` | `{ components: [{ component_id, default_amount, is_locked, sequence }] }` — ganti seluruh set; override cabang komponen yang tetap ada dipertahankan | `payroll:config` |
| PUT | `/payroll/structures/{id}/branch-overrides` | `{ overrides: [{ component_id, branch_id, default_amount }] }` — ganti seluruh override; hanya komponen `fixed` di structure, cabang harus ada | `payroll:config` |
| GET | `/payroll/structures/{id}/preview?branch_id=` | Nilai default efektif per komponen (`source`: `branch` / `structure` / `formula` / `employee`) + total earning/deduction tetap | `payroll:read` |

Validasi gagal → `422 INVALID_SALARY_STRUCTURE_ARGUMENT`. Assign komponen tidak aktif ke karyawan → `422 INVALID_EMPLOYEE_COMPONENT_ARGUMENT`.

### Kompensasi Karyawan (P2)
| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| GET | `/payroll/compensations` | Semua karyawan aktif (nama/nomor/cabang dari Core HR) + versi yang berlaku hari ini + `has_draft`, `has_tax_profile`, `bpjs_incomplete`, `employment_type` (kontrak aktif Core HR, P15). Filter `search`, `branch_id`, `structure_id`, `missing=compensation\|tax_profile\|bpjs` | `payroll:read` |
| POST | `/payroll/compensations/bulk` | `{ employee_ids, structure_id, effective_from, reason, activate }` — satu versi per karyawan; hasil per karyawan (`compensation_id` / `error`) | `payroll:config` |
| GET | `/payroll/employees/{id}/compensations` | Semua versi (terbaru dulu) dengan nilai komponennya | `payroll:read` |
| POST | `/payroll/employees/{id}/compensations` | `{ structure_id, branch_id?, effective_from, reason, notes?, overrides: [{ component_id, amount }], activate }`. Komponen terkunci tidak bisa di-override; satu draft per karyawan; harus mulai setelah versi aktif | `payroll:config` |
| POST | `/payroll/employees/{id}/compensations/{compId}/activate` | Draft → active; versi aktif sebelumnya `superseded` | `payroll:config` |
| DELETE | `/payroll/employees/{id}/compensations/{compId}` | Hapus draft | `payroll:config` |
| GET | `/payroll/employees/{id}/payslips` | Semua slip karyawan (semua status run) dengan periode & status run | `payroll:read` |
| POST | `/payroll/bpjs-enrollments/bulk` | `{ employee_ids, program, effective_from, is_enrolled?, risk_class? }` — baris program yang berlaku dipotong sehari sebelumnya, baris baru mulai `effective_from` (nomor kepesertaan ikut); hasil per karyawan | `payroll:config` |

Error: `422 INVALID_COMPENSATION_ARGUMENT`, `409 INVALID_COMPENSATION_STATE` (mis. aktivasi bukan draft). Revoke komponen yang berasal dari kompensasi ditolak (`422 INVALID_EMPLOYEE_COMPONENT_ARGUMENT`).

### Formula Berversi (P3)
| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| GET | `/payroll/formulas` | Daftar formula + `current` (berlaku hari ini), `latest`, `has_draft`, `used_by` | `payroll:read` |
| POST | `/payroll/formulas` | `{ code, name, description?, expression, effective_from? (default 2000-01-01), publish? (default true) }`. Code dobel → `409 CONFLICT` | `payroll:config` |
| GET | `/payroll/formulas/{id}` | Detail + semua versi + variabel | `payroll:read` |
| PATCH | `/payroll/formulas/{id}` | `name`, `description`, `is_active` (code tetap) | `payroll:config` |
| POST | `/payroll/formulas/{id}/versions` | `{ expression, effective_from, notes?, publish }` — wajib setelah versi published terakhir; satu draft | `payroll:config` |
| POST | `/payroll/formulas/{id}/versions/{vid}/publish` | Draft → published (validasi + cek siklus) | `payroll:config` |
| DELETE | `/payroll/formulas/{id}/versions/{vid}` | Hapus draft | `payroll:config` |
| POST | `/payroll/formulas/validate` | `{ expression, formula_id?, component_code? }` → `{ valid, error, variables[] }` (tidak pernah error HTTP untuk ekspresi salah) | `payroll:read` |
| POST | `/payroll/formulas/evaluate` | `{ expression, variables: {nama: nilai} }` → `{ result, rounded }` | `payroll:read` |

`PATCH /payroll/components/{id}` menerima `formula_effective_from`: teks formula yang berubah menjadi versi baru mulai tanggal itu. `PUT /payroll/structures/{id}/components` menerima `formula_id` per komponen formula. Error: `422 INVALID_FORMULA_ARGUMENT`, `409 INVALID_FORMULA_STATE`, `422 CIRCULAR_REFERENCE_DETECTED`.

### Konfigurasi Pajak & BPJS
| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| GET / PUT | `/payroll/config` | Konfigurasi umum: cap potongan, `default_bpjs_programs` (null = semua), `default_jkk_risk_class`. PUT mengganti seluruh baris — kirim ulang field yang tidak diubah | `payroll:read` / `payroll:config` |
| GET / POST | `/payroll/config/bpjs` | Tarif & plafon BPJS (POST = baris versi baru). JKK boleh satu baris per `risk_class`; duplikat dicek per (program, risk_class, effective_from). Body menerima `employer_contribution_taxable` dan `employee_contribution_deductible` (P12) | `payroll:read` / `payroll:config` |
| GET / POST | `/payroll/config/pph21-ter-rates` | Tabel TER A/B/C | `payroll:read` / `payroll:config` |
| GET / POST | `/payroll/config/pph21-brackets` | Tarif progresif Pasal 17 (rekonsiliasi Desember) | `payroll:read` / `payroll:config` |
| GET / POST | `/payroll/config/pph21-ptkp-rates` | Master PTKP: status, PTKP tahunan, kategori TER. `GET ?as_of=YYYY-MM-DD` = hanya versi yang berlaku pada tanggal itu (dipakai dropdown PTKP tax profile). POST duplikat `(ptkp_status, effective_from)` → `409 CONFLICT` | `payroll:read` / `payroll:config` |
| GET / POST | `/payroll/config/pph21-tax-parameters` | Biaya jabatan (`occupational_expense_pct`, `occupational_expense_annual_cap`) `daily_above_cap_bruto_pct` (TER harian di atas batas, default 50 — P14) `occupational_expense_monthly_cap` (batas biaya jabatan per bulan bekerja, default 500.000 — P16), `no_tax_identity_surcharge_enabled` (default false) dan `no_tax_identity_surcharge_pct` (default 20) — P18. POST duplikat `effective_from` → `409 CONFLICT` | `payroll:read` / `payroll:config` |

Semua tabel konfigurasi pajak/BPJS **append-only**: perubahan = baris baru dengan `effective_from` baru, tidak ada edit/hapus, sehingga run lama tetap bisa direproduksi.

**Tahun pajak & A1 karyawan (P16)** — `payroll:read` (GET) / `payroll:config` (tulis):

| Method | Path | Keterangan |
|---|---|---|
| GET / PUT / DELETE | `/payroll/employees/{id}/tax-years/{year}` | Body PUT: `start_month`, `end_month`, `termination_reason`, `annualize`, `notes`. GET tanpa koreksi → turunan Core HR (`saved: false`). DELETE = kembali ke turunan Core HR |
| GET / POST | `/payroll/employees/{id}/previous-employment-taxes` (`?tax_year=`) | A1 pemberi kerja sebelumnya: `tax_year`, `employer_name`, `employer_npwp`, `period_from`, `period_to`, `gross`, `occupational_expense`, `pension_contribution`, `net_income`, `pph21_withheld`, `document_number`, `notes` |
| PATCH / DELETE | `/payroll/employees/{id}/previous-employment-taxes/{taxId}` | PATCH = ganti seluruh field A1 |

`PUT /payroll/employees/{id}/tax-profile`: `ptkp_status` divalidasi terhadap master PTKP yang berlaku hari ini. `ter_category` (dari master hari ini) dan identitas pajak (dari Core HR) di response dihitung saat dibaca, tidak disimpan (P15). Status tidak ada di master → `INVALID_TAX_PROFILE_ARGUMENT`; tenant belum punya master → `CONFIG_NOT_FOUND`.
- `tax_treatment`: `subject` (default) / `dtp` / `exempt` (P11). `dtp_eligible` sudah dihapus dari request & response (P15).
- `pph21_method`: `gross` (default) / `nett` (P12). `gross_up` → `422 INVALID_TAX_PROFILE_ARGUMENT` (belum didukung).
- Identitas pajak bukan input: response berisi `tax_identity_type`, `tax_identity_number`, `tax_identity_status` (read-only, dari Core HR — P18; menggantikan `has_npwp` / `npwp`).
- Simpan pertama membuat kepesertaan BPJS awal dari default tenant bila karyawan belum punya.

### Kepesertaan BPJS (P11)
| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| GET | `/payroll/employees/{id}/bpjs-enrollments` | Semua baris kepesertaan karyawan. Kosong = masih dikenakan semua program | `payroll:read` |
| PUT | `/payroll/employees/{id}/bpjs-enrollments` | Body `{ "enrollments": [ { program, is_enrolled, membership_number, risk_class, wage_base_override, exclusion_reason, effective_from, effective_to } ] }` — mengganti seluruh baris dalam satu transaksi. Overlap per program / `risk_class` di luar JKK → `INVALID_BPJS_ENROLLMENT_ARGUMENT` (422) | `payroll:config` |

Payslip (`GET /payroll/payslips/{id}`, `/runs/{id}/payslips`) menambah snapshot P11: `taxable_gross`, `pph21_dtp`, `tax_treatment`, `ptkp_status`, `ter_category`, `ter_rate`, `has_npwp`, `npwp`, `bpjs_details[]`; dan P12: `pph21_method`, `pph21_employer_borne`, `pph21_total` (terutang). `totals` run menambah `pph21_employer_borne` dan `pph21_dtp`. Komponen sistem `PPH21_DTP` (earning nett + DTP) tidak bisa di-assign ke karyawan.

### Schedule & Periode Payroll (P4)
| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| GET | `/payroll/schedules` | Daftar schedule + aturan yang berlaku hari ini | `payroll:read` |
| POST | `/payroll/schedules` | `{ code, name, pay_cycle, is_default, rule }` — schedule pertama tenant otomatis default | `payroll:config` |
| GET | `/payroll/schedules/{id}` | Detail + semua versi aturan | `payroll:read` |
| PATCH | `/payroll/schedules/{id}` | `{ code, name, is_default, is_active }` (pay cycle tetap; default tidak bisa dinonaktifkan) | `payroll:config` |
| PUT | `/payroll/schedules/{id}/rules` | Tambah/ganti satu versi aturan (per `effective_from`). Ditolak (422) bila simulasi aturan menghasilkan error yang sama dengan `errors` di preview | `payroll:config` |
| POST | `/payroll/schedules/{id}/rules/preview` | `{ rule?, count? }` → `{ from, periods[], errors[], warnings[] }`. Tanpa `rule` = periode aturan yang berlaku mulai hari ini; dengan `rule` = simulasi versi kandidat mulai `effective_from` (tidak disimpan). `count` default 6, maks 24. Tiap periode: `code, start_date, end_date, cutoff_from, cutoff_to, pay_date, tax_period, bpjs_period, status?` (status periode yang sudah di-generate). Issue: `{ kind, period?, message }` | `payroll:read` |
| POST | `/payroll/schedules/{id}/periods/generate` | `{ year }` → `{ created, updated, kept }`. Idempoten: periode baru dibuat; periode `open` tanpa run mengikuti aturan terbaru; lainnya dibiarkan | `payroll:config` |
| GET | `/payroll/periods` | Filter `schedule_id`, `year` (prefix kode), `status`; respons menambah `tax_period` | `payroll:read` |
| GET | `/payroll/periods/{id}` | Detail periode | `payroll:read` |
| POST | `/payroll/periods/{id}/lock` · `/reopen` · `/close` | `open`→`locked`, `locked`→`open`, `open/locked`→`closed` | `payroll:run` |

Field rule tambahan: `pay_month_offset` (monthly; 0 = `pay_day` di bulan periode, 1 = di bulan berikutnya, mis. kerja Maret dibayar 5 April) dan `tax_period_basis` (`pay_date` default = masa pajak bulan pay date; `period` = masa pajak bulan periode/`end_date`). Basis disalin ke tiap periode saat generate; `tax_period` periode & run reguler mengikuti basis itu (basis `period`: pay date run yang diubah tidak menggeser masa pajak; `tax_period` di request tetap menang). Respons rule & periode menambah field tersebut.

Validasi aturan schedule:
- **Per field** — monthly: `effective_from` harus tanggal 1; `attendance_cutoff_day` ≤ `pay_day` (hanya bila `pay_month_offset` 0); `pay_month_offset` 0–1. Day-based: `cutoff_offset_days` ≤ `pay_offset_days` dan > −`period_length_days` (jendela absensi tertinggal maksimal satu periode).
- **Simulasi** (tahun `effective_from` −1 s/d +2, hanya periode yang berakhir ≥ `effective_from`) — error: `period_gap` / `period_overlap` dan `attendance_gap` / `attendance_overlap` antar periode berurutan (hari tidak terbayar / terbayar dua kali), `frozen_period_changed` (periode `locked`/`closed`/dipakai run akan berubah tanggal), `invalid_rule` (kode periode dobel dsb.). Warning (tidak memblokir): `cutoff_after_pay_date` (absensi belum final saat gajian), `attendance_beyond_period` (jendela absensi melewati akhir periode), dan khusus monthly saat ganti versi: `double_payday` / `month_without_payday` (urutan bulan gajian) serta `double_tax_month` / `tax_month_without_period` (urutan masa pajak).

Kompensasi (`POST /payroll/employees/{id}/compensations` dan `/compensations/bulk`) menerima `schedule_id` (null = default); respons versi & daftar menambah `schedule_id` / `schedule_name`. Error: `INVALID_PAYROLL_SCHEDULE_ARGUMENT` (422), `INVALID_PAYROLL_PERIOD_STATE` (409).

### Payroll Run
| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| GET | `/payroll/runs` | Daftar run | `payroll:read` |
| POST | `/payroll/runs` | Buat run (draft) | `payroll:run` |
| POST | `/payroll/runs/preview` | Body sama dengan buat run → `{ period, pay_date, count, employee_ids }` (P5a) | `payroll:run` |
| PUT | `/payroll/runs/{id}` | Ubah run **draft** (P5a). Run **calculated** hanya boleh ubah peserta (branch, `target_filter`, rekonsiliasi pajak) — periode, tanggal bayar, dan jenis harus sama; lalu hitung ulang | `payroll:run` |
| DELETE | `/payroll/runs/{id}` | Hapus run draft / calculated beserta payslip (P5a) | `payroll:run` |
| POST | `/payroll/runs/{id}/reject` | `{ reason }` (atau `{ note }` dari inbox) — in review → calculated, alasan di `review_note` (P5a); dengan policy approval = keputusan step berjalan (P7) | approver step / `payroll:approve` |
| GET | `/payroll/runs/{id}/approval` | Timeline approval (null bila tidak lewat engine) — P7 | `payroll:read` / peserta approval |
| GET | `/payroll/runs/{id}` | Detail run + total | `payroll:read` |
| POST | `/payroll/runs/{id}/calculate` | Hitung run | `payroll:run` |
| POST | `/payroll/runs/{id}/submit` | Kirim ke review | `payroll:run` |
| POST | `/payroll/runs/{id}/approve` | `{ note? }` — setujui run; dengan policy approval = setujui step berjalan, run `approved` setelah step terakhir (P7). `GET /runs/{id}` menambah `approval` (progres) dan `can_decide` | approver step / `payroll:approve` |
| POST | `/payroll/runs/{id}/pay` | Eksekusi pembayaran | `payroll:approve` |
| POST | `/payroll/runs/{id}/close` | Kunci run | `payroll:approve` |
| GET | `/payroll/runs/{id}/payslips` | Daftar slip dalam run | `payroll:read` |
| GET | `/payroll/runs/{id}/bank-file` | Unduh file transfer bank | `payroll:approve` |
| POST | `/payroll/runs/{id}/payslips/{payslipId}/exclude` · `/include` | Exclude / include karyawan (run `calculated`); respons = run dengan total baru (P5) | `payroll:run` |
| PUT | `/payroll/runs/{id}/payslips/{payslipId}/tax-reconciliation` | `{value: inherit / none / year_end / termination}` — rekonsiliasi karyawan ini di run (run `calculated`, berlaku di hitung ulang) (P17) | `payroll:run` |
| GET | `/payroll/reports/pph21/unreconciled?year=` | Karyawan tetap yang dibayar di tahun pajak tanpa slip rekonsiliasi (P17) | `payroll:read` |
| GET | `/payroll/runs/{id}/payslips/{payslipId}/inputs` | Input periode karyawan: `rows` (snapshot `attendance`/`leave` + `manual`) dan `effective` | `payroll:read` |
| PUT | `/payroll/runs/{id}/payslips/{payslipId}/inputs` | `{ inputs: [{ variable_name, value, note }] }` — ganti seluruh input manual (kosong = hapus); berlaku di calculate berikutnya | `payroll:run` |

### Pembayaran (P8)
| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| GET | `/payroll/runs/{id}/payments` | Batch run + payment per karyawan, total direncanakan / dibayar, jumlah payslip yang belum masuk batch | `payroll:read` |
| POST | `/payroll/runs/{id}/payment-batches` | `{ method: bank_transfer\|cash\|other, bank_code?, note? }` — run `approved`; satu payment per payslip ok ke rekening utama | `payroll:approve` |
| GET | `/payroll/payment-batches/{batchId}/file` | File transfer (CSV); unduhan pertama → batch `exported`; ditolak bila ada payment tanpa rekening | `payroll:approve` |
| PUT | `/payroll/payment-batches/{batchId}/payslips/{payslipId}/split` | `{ items: [{ amount, account_number }] }` — batch draft; Σ = net; rekening milik karyawan | `payroll:approve` |
| DELETE | `/payroll/payment-batches/{batchId}/payslips/{payslipId}` | Keluarkan payslip dari batch draft | `payroll:approve` |
| POST | `/payroll/payment-batches/{batchId}/refresh-accounts` · `/mark-paid` · `/cancel` | Baca ulang rekening utama · tandai semua paid (`external_ref?`, `note?`) · batalkan (belum ada yang paid) | `payroll:approve` |
| POST | `/payroll/payments/{paymentId}/transactions` | `{ status: paid\|failed, external_ref?, note? }` — run otomatis `paid` saat semua net terbayar | `payroll:approve` |

### Laporan Setoran (P13)
Semua `payroll:read`, query `period=YYYY-MM` (wajib), `branch_id` (opsional), `format=csv` (opsional, unduhan CSV). Hanya run `approved`/`paid`/`closed` dihitung; run lain di `pending` / `runs[].final = false`. Period salah → `422 INVALID_PAYROLL_REPORT_ARGUMENT`. Endpoint PPh 21 termasuk benefit `payroll` (tidak ada benefit terpisah).
| Method | Endpoint | Deskripsi |
|---|---|---|
| GET | `/payroll/reports/bpjs` | Rekap per lembaga & program: `institutions[].programs[]` (participants, base, employee, employer, total), total, `without_breakdown`, `pending`, `runs` |
| GET | `/payroll/reports/bpjs/participants` | Per karyawan per program; `institution=kesehatan\|ketenagakerjaan` (opsional); `missing_membership_number` |
| GET | `/payroll/reports/pph21` | `final` (withheld, employer_borne, dtp, due, payable), `by_treatment`, `pending`, `runs` |
| GET | `/payroll/reports/pph21/withholdings` | Per karyawan: NIK, NPWP, PTKP, TER, metode, perlakuan, bruto, PPh |

### Laporan Register (matriks karyawan × komponen)
Semua `payroll:read`. Query: `schedule_id` + `period_id` (periode payroll schedule tsb) **atau** `schedule_id=all` + `period=YYYY-MM` (bulan pajak, semua schedule); `group_by=department|schedule|none` (default `department`, departemen = org unit karyawan **saat ini**); `org_unit_id` (opsional: hanya karyawan di org unit itu **dan semua unit di bawahnya**; grup departemen lalu di-roll up ke anak langsung unit tsb — karyawan yang langsung di unit itu masuk grup unit itu sendiri; org unit tak dikenal → 422); `branch_id` (opsional); `format=xlsx` (unduhan Excel: judul, header beku, baris grup, subtotal per grup, grand total). Hanya run `approved`/`paid`/`closed`; slip run lain dihitung di `pending_payslips`. Argumen salah → `422 INVALID_PAYROLL_REPORT_ARGUMENT`.
| Method | Endpoint | Kolom |
|---|---|---|
| GET | `/payroll/reports/register` | Earning per komponen (urut `sequence`), Gross, deduction per komponen, BPJS (Employee), PPh 21, Net Pay, BPJS (Employer) |
| GET | `/payroll/reports/bpjs/matrix` | No. Kesehatan / Ketenagakerjaan, lalu Base / Employee / Employer per program yang muncul, Total Employee / Employer / Total |
| GET | `/payroll/reports/pph21/matrix` | NPWP/NIK, PTKP, TER category/rate, method, treatment, Taxable Gross, Withheld, Employer-borne, DTP, Refund, PPh 21 Due |

Respons: `{ kind, period{schedule_id, schedule_name, period_id, code, start_date, end_date, pay_date, tax_period}, org_unit?{id, name}, group_by, columns[{key, label, section, kind: amount|text}], groups[{key, label, rows[{employee_id, employee_number, full_name, department, schedule, payslips, values[]}], subtotal[]}], total[], employees, pending_payslips, runs[] }` — `values`/`subtotal`/`total` sejajar dengan `columns` (kolom `text` → string/null, tidak dijumlah). Beberapa run final di periode yang sama dijumlah per karyawan.

### Payslip (karyawan)
| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| GET | `/payroll/payslips/{id}` | Detail slip | `payslip:read` (self/scope) |
| GET | `/payroll/payslips/{id}/lines` | Baris komponen (snapshot). Baris `source=formula` membawa `formula{code, name, version_no, effective_from, expression, variables[{name, source, value, value_source}]}` — versi formula yang dipakai saat dihitung; `value` = nilai yang dipakai (`value_source`: `payslip` = baris komponen slip ini, `attendance`/`leave` = snapshot input run, `manual` = override HR, `system` = konstanta, `default` = tidak ada input → 0) (hanya view HR; tidak ada di `/me/payslips`) | `payslip:read` (scope) |
| GET | `/payroll/me/payslips` | Slip milik sendiri | `payslip:read` (self) |

---

## 1. POST /payroll/runs
Run regular (P4): `{ "period_id": "...", "type": "regular" }` — `pay_date` default ke tanggal bayar periode, masa pajak (`period`) default ke bulan `pay_date`, dan `bpjs_period` default ke bulan akhir periode. Tanpa `period_id` hanya untuk off-cycle (THR/bonus/final) dengan `period` + `pay_date`; `bpjs_period` default = `period`. Opsional `tax_period` / `bpjs_period` (`YYYY-MM`) menimpa default (juga di `PUT /payroll/runs/{id}` & preview). Periode `closed` → `409 INVALID_PAYROLL_PERIOD_STATE`. Respons run menambah `period_id`, `period_code`, `schedule_name`, `tax_period` (= `period`), `bpjs_period`.
```json
{
  "period": "2026-01",
  "type": "regular",
  "pay_date": "2026-01-25",
  "target": {
    "branch_id": null,
    "department_id": null,
    "grade_id": null,
    "salary_type": "monthly",
    "employment_type": null,
    "employee_ids": []
  }
}
```
`type`: `regular` | `thr` | `bonus` | `final`. `target` = filter peserta fleksibel (semua opsional; kosong = semua karyawan dengan kompensasi berlaku di akhir periode, P15). `pay_cycle` masih diterima tetapi tidak difilter (diganti schedule P4). Kombinasi filter menentukan siapa yang masuk run.
**Response `201 Created`** → run status `draft`.

---

## 2. POST /payroll/runs/{id}/calculate
Body opsional `{ "refresh_inputs": true }` (atau `?refresh_inputs=true`): baca ulang absensi/cuti alih-alih snapshot input run (P5). Karyawan yang gagal dihitung tidak menggagalkan run: payslip-nya `status = error` + `error_message`, dan `totals.error_count` bertambah; submit ditolak selama `error_count > 0`. Payslip menambah `status`, `error_message`, `compensation_id`, `schedule_id`; baris slip menambah `component_id`, `source`, `sequence`.
Menghitung semua karyawan dalam scope (async untuk jumlah besar).
**Response `202 Accepted`**
```json
{ "success": true, "data": { "job_id": "job_...", "status_url": "/api/v1/jobs/job_..." } }
```
Selesai → run status `calculated`; webhook `payroll.run.calculated`.

Response juga membawa `warnings` (array string, tidak memblokir) — mis. karyawan yang belum punya kepesertaan BPJS dan masih dikenakan semua program (P11). JKK tanpa kelas risiko yang bisa ditentukan (beberapa tarif JKK, tanpa kelas di kepesertaan maupun `default_jkk_risk_class`) → `422 CONFIG_NOT_FOUND`.

---

## 3. POST /payroll/runs/{id}/approve
Butuh peran checker; ditolak bila aktor = pembuat run.
**Response `200 OK`** → status `approved`.
**Error:** `409 SELF_APPROVAL_FORBIDDEN`, `409 INVALID_RUN_STATE`.

---

## 4. POST /payroll/runs/{id}/pay
```json
{ "method": "bank_file", "bank": "bca" }
```
Menghasilkan instruksi/berkas transfer & memicu pengiriman slip (Notification).
**Response `200 OK`** → status `paid`.

---

## 5. GET /payroll/runs/{id}
```json
{
  "success": true,
  "data": {
    "id": "run_01H8...",
    "period": "2026-01",
    "type": "regular",
    "status": "calculated",
    "totals": {
      "gross": 0, "bpjs_employee": 0, "bpjs_employer": 0,
      "pph21": 0, "net": 0, "employee_count": 120
    }
  }
}
```

---

## 6. GET /payroll/payslips/{id}
```json
{
  "success": true,
  "data": {
    "employee_id": "emp_...",
    "period": "2026-01",
    "earnings": [
      { "code": "basic", "name": "Gaji Pokok", "amount": 8000000 },
      { "code": "trans", "name": "Tunjangan Transport", "amount": 500000 }
    ],
    "deductions": [
      { "code": "bpjs_jht_ee", "name": "BPJS JHT (2%)", "amount": 160000 },
      { "code": "pph21", "name": "PPh 21", "amount": 250000 }
    ],
    "gross": 8500000, "total_deduction": 410000, "net": 8090000
  }
}
```

> Akses slip discope: karyawan hanya slip sendiri (`self`); payroll officer sesuai `branch`/`tenant`.

---

## 7. Ringkasan Error

| Code | HTTP | Arti |
|---|---|---|
| `FEATURE_NOT_IN_PLAN` | 403 | Tenant tak berlangganan fitur payroll |
| `INVALID_RUN_STATE` | 409 | Transisi status run tidak valid |
| `SELF_APPROVAL_FORBIDDEN` | 409 | Pembuat run tak boleh menyetujui |
| `RUN_LOCKED` | 409 | Run sudah closed (read-only) |
| `MISSING_PTKP` | 422 | Status PTKP karyawan belum diisi |
| `ATTENDANCE_PENDING_ITEMS` | 409 | Masih ada OT `pending_review` / koreksi absensi `pending` di rentang periode (lihat `07` §1.3) |
| `ATTENDANCE_NOT_READY` | 422 | Evaluasi attendance gagal untuk sebagian hari, atau data Attendance/Leave gagal dibaca |
| `CONFIG_NOT_FOUND` | 422 | Tabel TER/BPJS untuk periode tak tersedia |
| `VALIDATION_ERROR` | 400/422 | Input tidak valid |
