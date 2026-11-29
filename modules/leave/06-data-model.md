# 06 · Data Model

Entitas milik modul Leave. `employees` dirujuk dari Core HR.

---

## 1. Diagram Relasi

```
  leave_types ──< leave_balances >── employees (Core HR)
  leave_requests >── employees
      └──< leave_request_approvals
  leave_ledger (riwayat perubahan saldo)
```

---

## 2. Entitas

### 2.1 `leave_types`
| Field | Tipe | Keterangan |
|---|---|---|
| `id` | string (PK) | `ltype_...` |
| `tenant_id` | string (FK) | |
| `code` | string | `annual`, `sick`, `maternity`, ... |
| `name` | string | Nama tampil |
| `paid` | boolean | Berbayar / tidak |
| `quota_days` | int (nullable) | Jatah; null = tanpa jatah tetap |
| `accrual` | enum | `upfront` / `monthly` / `none` |
| `period_basis` | enum | `anniversary` / `calendar` / `hybrid` (default calendar); terkunci begitu jenis cuti punya saldo |
| `carry_over` | enum | `none` / `full` / `limited` |
| `carry_over_max` | int (nullable) | Batas carry-over |
| `carry_over_expiry` | string (nullable) | Hari carry-over tidak bisa dipakai setelah tanggal ini (mis. `03-31`) |
| `requires_document` | boolean | Wajib lampiran |
| `gender` | enum | `all` / `female` / `male` |
| `min_tenure_months` | int | Syarat masa kerja |
| `carry_over_expiry_months` | int (nullable) | Khusus anniversary/hybrid: carry-over berlaku N bulan (1–12) sejak periode mulai |
| `prorate_first_period` | boolean | Periode pertama karyawan eligible hanya mendapat bagian sisa tahun |
| `advance_month`, `advance_period`, `advance_before_tenure` | boolean | Sumber hutang cuti yang diizinkan |
| `max_advance_days` | int | Batas hutang; wajib > 0 bila salah satu sumber aktif |
| `prorate_on_exit` | boolean | Saat keluar, jatah `upfront` dihitung per bulan kerja |
| `encashable` | boolean | Sisa dilaporkan ke payroll saat karyawan keluar |
| `is_preset` | boolean | Preset bawaan / custom |
| `is_active` | boolean | |

### 2.2 `leave_balances`
| Field | Tipe | Keterangan |
|---|---|---|
| `id` | string (PK) | |
| `employee_id` | string (FK) | |
| `type_id` | string (FK) | |
| `period` | string | mis. `2026` — tahun dari **tanggal mulai cuti**, bukan tanggal pengajuan |
| `quota` | number (5,1) | Jatah satu periode penuh, snapshot `quota_days` jenis cuti saat saldo dibuka |
| `adjusted` | number (5,1) | Total penyesuaian HR (bisa negatif); dihitung penuh, tidak ikut di-pro-rata |
| `accrual` | enum | Snapshot mode akrual: `upfront` / `monthly` / `none` |
| `accrual_start` | date | Mulai akrual = max(1 Jan periode, tanggal masuk) |
| `used` | number (5,1) | Terpakai |
| `pending` | number (5,1) | Diajukan belum disetujui (reservasi) |
| `carried_in` | number (5,1) | Dari carry-over periode lalu |
| `carried_used` | number (5,1) | Bagian used+pending yang diambil dari `carried_in` |
| `carried_expires_on` | date (nullable) | Tanggal terakhir `carried_in` bisa dipakai |
| `period_start`, `period_end` | date | Batas periode; key: `2026`, `annv:2026-03-01`, atau `stub:2027` |
| `eligible_on` | date (nullable) | Tanggal memenuhi masa kerja; sebelum itu tidak ada jatah. Null = saldo lama |
| `debt_in` | number (5,1) | Hutang dari periode sebelumnya, dilunasi dari jatah periode ini |
| `debt_out`, `carried_out` | number (5,1) | Hutang / sisa yang diteruskan saat periode ditutup |
| `rolled_over_at` | timestamp (nullable) | Diisi saat periode ini ditutup oleh rollover; rollover kedua kali di-skip (idempotent) |

**Indeks:** `(tenant_id, employee_id, type_id, period)` unik. `balance` = accrued + carried_in − used − pending (dihitung), dengan accrued = bagian `quota` yang sudah terkumpul (penuh untuk upfront/none, `quota/12` per bulan untuk monthly) + `adjusted`. Baris saldo hanya ada untuk jenis cuti yang punya kuota.

### 2.3 `leave_requests`
| Field | Tipe | Keterangan |
|---|---|---|
| `id` | string (PK) | `lreq_...` |
| `employee_id` | string (FK) | |
| `type_id` | string (FK) | |
| `branch_id` | string (FK) | |
| `date_from` / `date_to` | date | |
| `days` | number (5,1) | Jumlah hari kerja (Sen–Jum); 0,5 untuk cuti setengah hari |
| `reason` | string | |
| `document_ref` | string (nullable) | Lampiran |
| `advance_days` | number (5,1) | Bagian `days` yang dipinjam dari jatah mendatang |
| `days_estimated` | boolean | Dihitung sebelum jadwal rotasi dibuat |
| `days_review` | enum (nullable) | Alasan gagal dihitung ulang, menunggu keputusan HR |
| `cancel_note`, `cancelled_by` | | Alasan dan pelaku pembatalan |
| `paid` | boolean | Snapshot `leave_types.paid` saat submit; dipakai payroll/attendance |
| `status` | enum | `pending`, `approved`, `rejected`, `cancelled` (`draft` belum dipakai) |
| `current_step` | int | Step approval berjalan |
| `requested_by` | string | User id pengaju (karyawan sendiri, atau HR yang mengajukan atas nama karyawan) |

#### `leave_request_allocations`
Saldo yang direservasi saat submit. Cuti yang melewati batas periode punya lebih dari satu baris; approve/reject/cancel menyelesaikan tiap baris.

| Field | Tipe | Keterangan |
|---|---|---|
| `request_id`, `balance_id` | string (PK, FK) | |
| `days` | number (5,1) | Hari dari saldo ini |
| `carried_days` | number (5,1) | Bagian `days` yang diambil dari carry-over |

#### `leave_type_rule_history`
| Field | Tipe | Keterangan |
|---|---|---|
| `type_id`, `valid_before` | PK | Periode yang mulai sebelum tanggal ini memakai aturan di baris ini |
| `min_tenure_months`, `prorate_first_period` | | Aturan lama |

#### `leave_request_days`
| Field | Tipe | Keterangan |
|---|---|---|
| `request_id`, `date` | PK | Hari kerja cuti, tetap sejak submit |
| `days` | number | 1 atau 0,5 |

#### `leave_settings`
| Field | Tipe | Keterangan |
|---|---|---|
| `tenant_id` | string (PK) | |
| `auto_rollover_enabled` | boolean | Rollover otomatis harian untuk anniversary/hybrid (default mati) |

### 2.4 Alur approval

Dikelola modul [approval](../approval/02-data-model.md). Tabel lama `approval_flows`/`approval_steps` dan kolom `leave_types.approval_flow_id` dihapus oleh migrasi `20261129000002`.

### 2.5 `leave_request_approvals`

> Arsip saja: tidak ditulis atau dibaca aplikasi sejak 2026-11-29. Tabel dipertahankan karena berisi keputusan sebelum modul approval ada; sumber kebenaran sekarang `approval_actions`.
Jejak tiap keputusan approval (audit).
| Field | Tipe | Keterangan |
|---|---|---|
| `id` | string (PK) | |
| `request_id` | string (FK) | |
| `step_order` | int | |
| `approver_id` | string | Aktor |
| `decision` | enum | `approved` / `rejected` |
| `note` | string | |
| `decided_at` | timestamp | |

### 2.6 `leave_ledger`
Riwayat perubahan saldo (auditable).
| Field | Tipe | Keterangan |
|---|---|---|
| `id` | string (PK) | |
| `employee_id` | string (FK) | |
| `type_id` | string (FK) | |
| `change` | number (5,1) | Bertanda dari sisi karyawan: `used`/`expired` negatif, `carry_over` positif, `adjustment` sesuai tanda penyesuaian |
| `reason` | enum | `accrual`, `used`, `carry_over`, `expired`, `adjustment`, `encashment`, `debt_carried`, `cancelled` |
| `ref_id` | string (nullable) | Rujuk request/proses |
| `created_at` | timestamp | |

---

## 3. Catatan Desain

- **Ledger sebagai sumber kebenaran saldo** — `leave_balances` bisa dihitung ulang dari ledger (auditable, tak ada saldo "hilang misterius").
- **Perhitungan `days`** memperhitungkan hari kerja & libur (dari Attendance) — cuti 3 hari kalender yang mengandung Minggu bisa dihitung berbeda sesuai kebijakan.
- **Approval flow reusable** — banyak jenis cuti bisa memakai flow yang sama.
- **Config versioned bila perlu** — perubahan quota/aturan tak mengubah periode berjalan secara surut.
- Semua keputusan approval & perubahan saldo tercatat (audit).
