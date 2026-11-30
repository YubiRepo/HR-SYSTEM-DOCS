<!-- 📁 modules/mobile/api/leave.md -->
# Mobile API · Leave

> **Berubah 29 Nov 2026:** saldo per periode, hari cuti mengikuti jadwal kerja, hutang cuti, dan pembatalan oleh HR. Yang harus disesuaikan app: [LEAVE-1 dan LEAVE-2](../issues/leave.md).

Endpoint Leave (cuti) untuk aplikasi mobile. Prefix `/api/v1/leave`, envelope standar, Bearer token. Dijaga entitlement `leave` dan RBAC.

> Referensi lengkap: [`../../leave/05-api-contract.md`](../../leave/05-api-contract.md).

---

## 1. Jenis Cuti — `GET /leave/me/types`
**Permission:** `leave:self`. *(Sebelumnya `GET /leave/types` — sekarang khusus HR, `leave:read`.)* Isi dropdown jenis cuti. `approval_flow_id` sudah dihapus (29 Nov 2026). Field aturan (`advance_*`, `prorate_*`, `encashable`, dll) boleh diabaikan: hasilnya sudah dihitung di preview (§2a). Field `requires_document` menandai jenis cuti yang wajib lampiran.

## 2. Saldo Saya — `GET /leave/me/balance`
**Permission:** `leave:self`. Tanpa `?period=`, hanya periode yang masih terbuka.
```json
{
  "success": true,
  "data": [
    {
      "employee_id": "…", "type_id": "…", "type_code": "annual", "period": "2026", "accrual": "upfront",
      "quota": 12, "accrued": 12, "used": 4, "pending": 3, "carried_in": 2, "carried_expires_on": "2026-12-31",
      "debt": 0, "debt_in": 0, "eligible_on": "2026-03-01", "closed": false, "today": "2026-11-30", "balance": 7
    }
  ]
}
```
| Field | Arti |
|---|---|
| `period` | `2026` (kalender), `annv:YYYY-MM-DD` (ulang tahun kerja), atau `stub:YYYY` (periode peralihan). Jangan di-parse sebagai tahun |
| `accrual` | `upfront` / `monthly` |
| `quota`, `accrued`, `balance` | `null` untuk jenis tanpa kuota. `balance` bisa **negatif** (hutang cuti) |
| `carried_in`, `carried_expires_on` | Sisa dari periode lalu dan tanggal terakhir bisa dipakai |
| `debt`, `debt_in` | Hutang hari per `today`, dan bagian yang dibawa dari periode lalu |
| `eligible_on` | Tanggal masa kerja minimum terpenuhi; sebelum itu belum ada jatah |
| `closed` | Periode sudah ditutup dan tidak bisa dipakai lagi |
| `today` | Tanggal lokal karyawan (cabang → tenant) |

Satu jenis cuti bisa punya **lebih dari satu baris** (mis. periode berjalan dan berikutnya). Key barisnya `type_id` + `period`.

### 2a. Preview — `GET /leave/me/balance/preview`
**Permission:** `leave:self`. Query: `type_code` dan `date` wajib; `date_to` (bawaan = `date`) dan `half_day=true` opsional. Mengembalikan satu objek saldo (§2) per tanggal `date`, ditambah:

| Field | Arti |
|---|---|
| `request_days` | Hari kerja dalam rentang, menurut jadwal dan hari libur |
| `request_days_in_period` | Bagian `request_days` di periode ini; sisanya memakai periode berikutnya. Tidak dikirim untuk jenis tanpa kuota |
| `request_days_estimated` | `true` bila sebagian jadwal rotasi belum dibuat. Tidak dikirim bila `false` |
| `eligible` | Karyawan boleh mengajukan cuti ini |
| `max_days` | Maksimum hari di periode ini, **termasuk** pinjaman. `0` bila tidak eligible; tidak dikirim untuk jenis tanpa kuota |
| `advance_available` | Bagian `max_days` yang berupa pinjaman (hutang). Tidak dikirim untuk jenis tanpa kuota |

Cukup atau tidaknya kuota = `request_days_in_period` dibanding `max_days`, bukan `balance`. Keputusan akhir tetap saat submit.

### 2b. Hari ini — `GET /leave/me/today`
**Permission:** `leave:self`. Tanggal lokal karyawan: `{ "today": "2026-11-30" }`. Pakai ini, bukan jam HP.

## 3. Upload Lampiran — `POST /leave/me/attachments/presign`
**Permission:** `leave:self`. Alurnya tiga langkah:
1. Minta URL upload:
   ```json
   { "content_type": "application/pdf" }
   ```
   Response:
   ```json
   { "success": true, "data": { "presign_url": "https://…", "key": "pending/leave-attachments/<tenant>/<employee>/<uuid>.pdf", "expires_in": 900 } }
   ```
2. `PUT` file langsung ke `presign_url` dengan header `Content-Type` yang sama.
3. Kirim `key` sebagai `document_ref` di §4.

Format yang didukung: jpg, png, webp, pdf. Saat ajuan dikirim, server mengecek bahwa upload benar ada dan milik karyawan tersebut, lalu memindahkannya ke lokasi permanen.

## 4. Ajukan Cuti — `POST /leave/me/requests`
**Permission:** `leave:self`. Tidak perlu `employee_id`: server mengisinya dari login (nilai di body diabaikan). *(Sebelumnya `POST /leave/requests` — sekarang khusus HR on-behalf, `leave:config`.)*
```json
{
  "type_code": "annual",
  "date_from": "2026-09-10",
  "date_to": "2026-09-12",
  "half_day": false,
  "reason": "keperluan keluarga",
  "document_ref": null
}
```
Response `201`:
```json
{
  "success": true,
  "data": {
    "id": "…", "type_code": "annual", "date_from": "2026-09-10", "date_to": "2026-09-12",
    "days": 3, "advance_days": 0, "days_estimated": false, "paid": true, "status": "pending"
  }
}
```
- `status` bisa langsung `approved` bila tidak ada yang perlu menyetujui.
- `days` mengikuti jadwal kerja dan hari libur. Jangan dihitung di app; pakai preview (§2a).
- `advance_days`: bagian `days` yang dipinjam dari kuota mendatang.
- `days_estimated: true`: jadwal rotasi belum lengkap. `days` dihitung ulang setelah jadwalnya dibuat.
- `half_day` hanya untuk satu tanggal.
- `current_step` tidak lagi diisi. Progres approval: `GET /leave/requests/{id}/approval`.

| Error | Kapan |
|---|---|
| `422 INSUFFICIENT_BALANCE` | Melebihi saldo ditambah batas pinjam |
| `422 NOT_ELIGIBLE` | Masa kerja/gender tidak sesuai, atau cuti melewati tanggal keluar karyawan |
| `422 DOCUMENT_REQUIRED` | Jenis ini wajib lampiran |
| `422 LEAVE_TYPE_INACTIVE` | Jenis cuti nonaktif |
| `422 INVALID_LEAVE_REQUEST_ARGUMENT` | Tidak ada hari kerja dalam rentang, atau `half_day` lebih dari satu tanggal |
| `409 DATE_CONFLICT` | Bertabrakan dengan cuti pending/approved |
| `409 LEAVE_PERIOD_CLOSED` | Tanggal jatuh di periode saldo yang sudah ditutup |
| `409 PAYROLL_PERIOD_LOCKED` | Tanggal jatuh di periode payroll yang terkunci |
| `422 VALIDATION_ERROR` | `document_ref` milik orang lain atau file belum di-upload |

## 5. Riwayat Saya — `GET /leave/me/requests?status=pending&date_from=&date_to=`
**Permission:** `leave:self`. Semua filter opsional. `date_from` / `date_to` (`YYYY-MM-DD`) menyaring ajuan yang rentangnya **overlap** dengan jendela itu (sama dengan `GET /leave/requests`), mis. cek cuti hari ini: `?status=approved&date_from=2026-11-26&date_to=2026-11-26`. Format salah → `VALIDATION_ERROR`. Bila ajuan punya lampiran hasil upload, response menyertakan `document_url`: link unduh sementara yang berlaku 15 menit.

Tiap ajuan juga membawa `advance_days`, `days_estimated`, `paid`, dan (bila ada) `days_review` (alasan hitung ulang gagal, menunggu HR) serta `cancel_note`. `days` bisa berubah selama `days_estimated: true`.

## 6. Batalkan — `POST /leave/me/requests/{id}/cancel`
**Permission:** `leave:self` (hanya ajuan sendiri; ajuan orang lain → `403`). *(Sebelumnya `POST /leave/requests/{id}/cancel`.)* Hanya untuk ajuan `pending`. Status menjadi `cancelled` dan saldo dikembalikan.

Cuti `approved` hanya bisa dibatalkan HR, dengan alasan. Status yang dilihat karyawan berubah dari `approved` menjadi `cancelled`, alasannya di `cancel_note`, dan notifikasi `leave.cancelled_by_hr` dikirim.

## 7. Approve / Reject — `POST /leave/requests/{id}/approve` · `/reject`
**Permission:** `leave:approve`. Body `{ "note": "…" }`.
- Approval berjalan multi-step sesuai approval policy di modul approval. Hanya approver step aktif yang bisa memutuskan.
- Bila masih ada step berikutnya, status tetap `pending`. Setelah step terakhir, status menjadi `approved`.

## 8. Kalender Cuti — `GET /leave/calendar?month=2026-09`
**Permission:** `leave:read`. Saat ini mengembalikan seluruh cuti tenant pada bulan itu; parameter `team` belum didukung.

> Inbox "menunggu persetujuan saya": [approval.md](./approval.md).
>
> **Menyusul:** filter kalender per tim.
