# 04 · API Contract

Mengikuti envelope standar HRMS (`success` + `data`/`error` + `meta`), prefix `/api/v1`. Semua endpoint memerlukan token & izin RBAC yang sesuai. Operasi menulis kritikal mendukung `Idempotency-Key`.

---

## Ringkasan Endpoint

### Employees
| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| GET | `/employees` | Daftar karyawan (filter/sort/search) | `employees:read` |
| POST | `/employees` | Tambah karyawan | `employees:write` |
| GET | `/employees/{id}` | Detail karyawan | `employees:read` |
| PATCH | `/employees/{id}` | Ubah sebagian data | `employees:write` |
| DELETE | `/employees/{id}` | Soft-delete / arsip | `employees:delete` |
| POST | `/employees/{id}/transition` | Ubah status lifecycle | `employees:write` |
| PUT | `/employees/{id}/tax-identity/status` | Verifikasi manual identitas pajak (payroll P18): `{status: valid / unverified, note}` | `employees:write` |
| POST | `/employees/{id}/assignments` | Mutasi/promosi (assignment baru) | `employees:write` |
| GET | `/employees/{id}/assignments` | Daftar assignment (aktif+historis) | `employees:read` |
| POST | `/employees/{id}/offboarding` | Mulai proses keluar | `employees:write` |
| GET | `/employees/{id}/history` | Riwayat kepegawaian | `employees:read` |
| GET | `/employees/{id}/export/{kind}` | Unduh PDF profil: `kind=cv` (CV profesional) / `biodata` (biodata lengkap); `?lang=id\|en` | `employees:read` |
| GET | `/me/employee/export/{kind}` | Sama, untuk profil karyawan sendiri (ESS) | `employees:self` |
| GET | `/me/directory?search=` | Direktori rekan kerja (nama, jabatan, unit, email kerja; aktif saja, satu tenant penuh) | `directory:self` |
| GET | `/employees/{id}/subordinates` | Daftar bawahan langsung | `employees:read` |
| GET | `/employees/{id}/reporting-line` | Atasan efektif (manager_id → fallback kepala unit) | `employees:read` |
| GET | `/employees/{id}/documents` | Daftar dokumen | `employees:read` |
| POST | `/employees/{id}/documents/presign` | Minta presigned upload URL (object storage) | `employees:write` |
| POST | `/employees/{id}/documents` | Konfirmasi dokumen ter-upload | `employees:write` |
| GET | `/documents/{doc_id}` | Detail/unduh dokumen | `employees:read` |
| DELETE | `/documents/{doc_id}` | Hapus dokumen | `employees:write` |

### Mutation Requests
Lapisan approval opsional di atas transition/assignments/offboarding di atas — lihat `03-employee-lifecycle.md` §4.1.

| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| POST | `/employees/{id}/mutation-requests` | Ajukan mutasi/promosi/demosi, transisi status, atau offboarding untuk disetujui | `mutation_request:submit` |
| GET | `/mutation-requests` | Daftar pengajuan tenant (filter `status`/`kind`/`employee_id`) | `mutation_request:submit` atau `mutation_request:approve` |
| GET | `/mutation-requests/{id}` | Detail satu pengajuan | `mutation_request:submit` atau `mutation_request:approve` |
| POST | `/mutation-requests/{id}/approve` | Setujui — mengeksekusi use case aslinya | `mutation_request:approve` |
| POST | `/mutation-requests/{id}/reject` | Tolak — tidak ada eksekusi | `mutation_request:approve` |

### Employee Contracts
Kontrak kerja sebagai entity mandiri — berdampingan dengan `employees.contract_terms` (array JSONB lama, tetap ada). Lihat `05-data-model.md` §2.5b/§2.5c.

| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| POST | `/employees/{id}/contracts` | Buat kontrak baru (isi `previous_contract_id` untuk perpanjangan — otomatis menandai kontrak lama `superseded`; kontrak lama harus `active` atau `expired`) | `contracts:write` |
| GET | `/employees/{id}/contracts` | Daftar kontrak karyawan (filter `status`/`type`) | `contracts:read` |
| GET | `/contracts` | Daftar kontrak seluruh karyawan di tenant (branch-scoped untuk caller level branch). Query: `filter[status]`, `filter[type]`, `filter[employee_id]`, `filter[expiring_within_days]` (kontrak `active` dengan `end_date` ≤ hari ini + N), `branch_id`, `search` (nama/nomor karyawan), `page`/`per_page` (`-1` = semua), `sort` (`employee_name`, `employee_number`, `type`, `status`, `start_date`, `end_date`, `created_at`)/`order`. Default urut `end_date ASC NULLS LAST`. Tiap baris menyertakan `employee_name`, `employee_number`, `branch_id`, `branch_name` | `contracts:read` |
| GET | `/contracts/{id}` | Detail satu kontrak | `contracts:read` |
| PATCH | `/contracts/{id}` | Ubah `remark`, atau set `status="terminated"` (penutupan dini manual — `active`/`expired`/`superseded` diatur sistem) | `contracts:write` |
| GET | `/contracts/{id}/documents` | Daftar dokumen kontrak | `contracts:read` |
| POST | `/contracts/{id}/documents/presign` | Minta presigned upload URL (object storage) | `contracts:write` |
| POST | `/contracts/{id}/documents` | Konfirmasi dokumen ter-upload | `contracts:write` |
| GET | `/contract-documents/{doc_id}` | Detail/unduh dokumen kontrak | `contracts:read` |
| DELETE | `/contract-documents/{doc_id}` | Hapus dokumen kontrak | `contracts:write` |

Job terjadwal harian (`core_hr.contract.expiry_check`) menandai kontrak yang lewat `end_date` sebagai `expired`, dan mengirim notifikasi untuk kontrak yang akan berakhir dalam 30 hari (saat ini hanya dicatat ke log — belum ada pengiriman email sungguhan).

### Org Units
| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| GET | `/org-units` | Daftar unit | `org:read` |
| POST | `/org-units` | Buat unit | `org:write` |
| GET | `/org-units/{id}` | Detail unit + anak | `org:read` |
| PATCH | `/org-units/{id}` | Ubah unit | `org:write` |
| DELETE | `/org-units/{id}` | Hapus/nonaktifkan unit | `org:write` |
| PUT | `/org-units/order` | Atur urutan unit di antara saudara (satu induk) | `org:write` |
| GET | `/org-units/{id}/employees` | Karyawan dalam unit | `employees:read` |
| GET | `/org-chart` | Struktur organisasi utuh | `org:read` |

### Positions
| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| GET | `/positions` | Daftar posisi | `org:read` |
| POST | `/positions` | Buat posisi | `org:write` |
| GET | `/positions/{id}` | Detail posisi | `org:read` |
| PATCH | `/positions/{id}` | Ubah posisi | `org:write` |
| DELETE | `/positions/{id}` | Hapus/nonaktifkan posisi | `org:write` |

### Job Grades
| Method | Path | Deskripsi | Permission |
|---|---|---|---|
| GET | `/job-grades` | Daftar grade (urut `rank`); `?filter[is_active]=true\|false`, `?search=` | `org:read` |
| POST | `/job-grades` | Buat grade | `org:write` |
| GET | `/job-grades/{id}` | Detail grade | `org:read` |
| PATCH | `/job-grades/{id}` | Ubah code/name/rank/is_active | `org:write` |
| DELETE | `/job-grades/{id}` | Nonaktifkan grade | `org:write` |

> **Konteks cabang:** `/org-units*`, `/positions*`, dan `/org-chart` semuanya tenant-wide — org structure milik tenant secara langsung, tidak ada `?branch_id=` untuk endpoint-endpoint ini (lihat `02-org-structure.md` §0). Hanya endpoint **karyawan** yang discope ke cabang aktif dari konteks aktor: branch admin (cakupan `branch`) hanya melihat/mengubah karyawan cabangnya; tenant admin (cakupan `tenant`) dapat memilih cabang via `?branch_id=` atau melihat semua.

### Wilayah Indonesia (referensi alamat)
| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| GET | `/regions/provinces` | Daftar provinsi | auth |
| GET | `/regions/cities?province=31` | Kota/kabupaten dalam provinsi | auth |
| GET | `/regions/districts?city=31.71` | Kecamatan dalam kota | auth |
| GET | `/regions/villages?district=31.71.01` | Kelurahan/desa dalam kecamatan | auth |

> Pass-through tipis ke API publik [wilayah.id](https://wilayah.id/api/), dipanggil live — tidak ada data wilayah tersimpan lokal, sehingga tidak ada endpoint sync.

### Custom Fields Karyawan (per tenant)
| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| GET | `/employee-fields` | Daftar definisi field custom | `employees:read` |
| GET | `/me/employee-fields` | Definisi field custom untuk profil sendiri (ESS/mobile; isi sama dengan `/employee-fields`) | `employees:self` |
| POST | `/employee-fields` | Buat field custom | `settings:write` |
| PATCH | `/employee-fields/{id}` | Ubah field custom | `settings:write` |
| DELETE | `/employee-fields/{id}` | Hapus/nonaktifkan field | `settings:write` |

> Nilai custom field diisi bersama data karyawan (di `POST/PATCH /employees`, dalam objek `custom_fields`).

> **Master data:** field definitions & regions (di atas) masing-masing punya endpoint list (`GET`) yang dapat difilter & di-paginate, memudahkan UI menampilkan master di tiap modul.

### Bulk & Export
| Method | Endpoint | Deskripsi | Izin |
|---|---|---|---|
| GET | `/employees/import/template` | Unduh template impor `.xlsx` (dinamis per tenant) | `employees:write` |
| POST | `/employees/import/presign` | URL upload file impor ke storage | `employees:write` |
| POST | `/employees/import` | Cek file impor (dry-run, sinkron) | `employees:write` |
| POST | `/bulk/jobs/{id}/commit` | Jalankan impor dari hasil cek (async, worker) | `employees:write` |
| GET | `/bulk/jobs` | Riwayat impor (`?kind=import`) | `employees:read` |
| GET | `/bulk/jobs/{id}` | Status/hasil satu job | `employees:read` |
| GET | `/bulk/jobs/{id}/problems` | Unduh baris bermasalah (`.xlsx`) | `employees:read` |
| GET | `/bulk/jobs/{id}/file` | Link unduh file asli | `employees:read` |
| POST | `/bulk/jobs/{id}/invitations` | Kirim undangan ke karyawan hasil impor | `employees:write` |
| POST | `/employees/invitations/send` | Kirim undangan aktivasi (batch) | `employees:write` |
| GET | `/employees/export` | Ekspor daftar karyawan | `employees:read` |

---

## 1. POST /employees

**Request**
```json
{
  "full_name": "Budi Santoso",
  "national_id": "3175xxxxxxxxxxxx",
  "email": "budi@example.com",
  "hire_date": "2026-09-01",
  "org_unit_id": "org_01H8...",
  "position_id": "pos_01H8...",
  "job_grade_id": "jg_01H8...",
  "manager_id": "emp_01H8...",
  "create_account": true,
  "link_user_id": null,
  "schedule_assignment": {
    "mode": "department_default",
    "shift_pattern_id": null
  },
  "custom_fields": { "koperasi_no": "K-00123", "ukuran_seragam": "L" }
}
```

**Perilaku akun (Pola A):**
- `create_account: true` (default) → buat akun user di Auth, tautkan, kirim undangan aktivasi.
- `create_account: false` → hanya buat record karyawan tanpa akun (mis. pekerja harian).
- `link_user_id: "usr_..."` → tautkan ke akun yang sudah ada (mis. konversi kandidat), tidak membuat akun baru.

**Penetapan jadwal saat register (#schedule):**
- `schedule_assignment.mode: "department_default"` (default) → karyawan otomatis mengikuti **pattern shift departemennya** (Attendance), jadwal langsung ter-generate.
- `mode: "specific"` + `shift_pattern_id` → HR memilih pattern tertentu (override default).
- `mode: "none"` → belum dijadwalkan (atur nanti).

> Penetapan jadwal ditangani modul **Attendance** (schedule_patterns); Core HR hanya memicu saat register. Lihat `attendance/02-shift-schedule.md`.

**Custom fields:** `custom_fields` diisi sesuai definisi tenant (`employee-fields`); field tak dikenal ditolak.

**Employment type:** tidak ada field `employment_type` di request ini — "jenis kepegawaian" karyawan diturunkan dari kontrak aktifnya (§2.5b `05-data-model.md`), dibuat terpisah lewat endpoint Contracts setelah karyawan ada. `employment_type` pada response `GET/POST/PATCH /employees*` bersifat opsional/nullable (kosong sampai ada kontrak aktif).

**Response `201 Created`**
```json
{
  "success": true,
  "data": {
    "id": "emp_01H8...",
    "full_name": "Budi Santoso",
    "status": "probation",
    "hire_date": "2026-09-01",
    "org_unit_id": "org_01H8...",
    "position_id": "pos_01H8...",
    "manager_id": "emp_01H8...",
    "user_id": "usr_01H8...",
    "account": { "created": true, "status": "pending", "invite_sent": true },
    "schedule": { "assigned": true, "pattern": "produksi_rotasi_3shift" },
    "created_at": "2026-08-09T08:30:00Z"
  }
}
```
**Error:** `409 EMPLOYEE_ALREADY_EXISTS`, `422 INVALID_ORG_UNIT`, `409 EMAIL_ALREADY_HAS_ACCOUNT`.

---

## 2. GET /employees (list)

Parameter standar HRMS: `page`, `per_page`, `sort`, `search`, `filter[status]`, `filter[org_unit_id]`.

**Contoh:** `GET /employees?filter[status]=active&filter[org_unit_id]=org_01H8...&sort=full_name`

Respons memakai envelope koleksi + `pagination`.

---

## 3. PATCH /employees/{id}

**Request** — hanya field yang diubah.
```json
{ "email": "budi.s@example.com", "manager_id": "emp_09H8..." }
```
**Response `200 OK`** — data terbaru. Perubahan pada field ber-riwayat (unit/posisi) dilakukan lewat `/assignments`, bukan di sini.

`manager_id` divalidasi (`MANAGER_INVALID`, `MANAGER_SELF`, `MANAGER_CYCLE` — lihat `02-org-structure.md` §4.1); `""` menghapus atasan.

---

## 4. DELETE /employees/{id}

Soft-delete: menandai karyawan sebagai diarsipkan (tidak menghapus fisik, demi kepatuhan & riwayat).

**Response `204 No Content`.**
**Error:** `409 EMPLOYEE_ACTIVE` bila masih berstatus aktif (harus offboarding dulu).

---

## 5. POST /employees/{id}/transition

Mengubah status lifecycle (lihat `03-employee-lifecycle.md`).

**Request**
```json
{ "to_status": "active", "effective_date": "2026-12-01", "reason": "Lulus masa percobaan" }
```
**Response `200 OK`** — dijalankan lewat career path (sama seperti mutasi status): entri career path aktif ditutup sehari sebelum `effective_date` dan entri baru bertipe `status_change` dengan status baru dibuat mulai `effective_date`.
**Error:** `422 INVALID_TRANSITION` (hanya satu langkah yang diizinkan state machine), `422 VALIDATION_ERROR` bila `effective_date` sebelum tanggal mulai entri career path aktif.

---

## 6. POST /employees/{id}/assignments

Mutasi/promosi — membuat assignment baru & menutup yang lama.

**Request**
```json
{
  "org_unit_id": "org_02H8...",
  "position_id": "pos_02H8...",
  "job_grade_id": "jg_02H8...",
  "effective_date": "2027-01-01",
  "type": "promotion"
}
```
**Response `201 Created`** — assignment baru aktif; assignment lama ditutup (end_date = sehari sebelum efektif).

---

## 7. POST /employees/{id}/offboarding

Memulai proses keluar (resign/terminate → offboarded).

**Request**
```json
{
  "type": "resigned",
  "last_working_date": "2027-02-28",
  "reason": "Pindah perusahaan",
  "revoke_access": true
}
```
**Response `202 Accepted`** — dijalankan lewat career path dengan target `offboarded` per `exit_date` (melewati `resigned` bila karyawan masih bekerja): entri career path aktif ditutup sehari sebelumnya dan entri `status_change` berstatus `offboarded` dibuat, work policy aktif ditutup, akun dinonaktifkan bila `revoke_access`. Tanggal keluar (dipakai payroll untuk tahun pajak) dibaca dari entri career path non-aktif pertama di ujung riwayat.

---

## 8. GET /employees/{id}/history

**Response `200 OK`**
```json
{
  "success": true,
  "data": {
    "assignments": [
      { "org_unit": "Tim AP", "position": "Staff Finance", "from": "2026-09-01", "to": "2026-12-31" },
      { "org_unit": "Tim AR", "position": "Senior Staff", "from": "2027-01-01", "to": null }
    ]
  }
}
```
Setiap entri `assignments` adalah snapshot penempatan **dan** status lifecycle (`employee_status`), jadi riwayat status dibaca dari sini. Pergantian atasan (`manager_id`) dicatat di audit log (`employee.manager_changed`), bukan di riwayat ini. Pengajuan mutasi yang masih `pending`/`rejected`/`failed` **tidak** ikut di sini — lihat `GET /mutation-requests?employee_id=...` untuk itu.

---

## 8a. Mutation Requests

Lapisan approval opsional di atas endpoint #5–#7 di atas — lihat `03-employee-lifecycle.md` §4.1 untuk alurnya.

### POST /employees/{id}/mutation-requests

Ajukan satu baris mutasi untuk disetujui lebih dulu. Dalam praktiknya UI selalu mengirim lewat `POST /mutation-request-batches` (body `lines[]` dengan field yang sama + `employee_id`). Setiap baris punya `kind` dan `effective_date` sendiri — perubahan satu karyawan dipecah menjadi maksimal tiga baris (satu per kind), sehingga tiap bagian bisa berlaku di tanggal berbeda dan di-review terpisah.

| `kind` | Field wajib | Efek saat diterapkan |
|---|---|---|
| `career_path` (default) | `career_path_type` + minimal satu dari `branch_id`/`org_unit_id`/`position_id`/`job_grade_id`/`employee_status` | Entri career path baru (assignment) |
| `work_policy` | `schedule_type` + `pattern_id` | Entri work policy baru; career path tidak berubah |
| `compensation` | `compensation.structure_id` | Versi compensation payroll baru dibuat & diaktifkan (versi aktif sebelumnya berakhir sehari sebelum), di branch karyawan per tanggal itu |

Baris `compensation` butuh izin `payroll:config` untuk submit/revise/hapus/approve/reject; isinya hanya terlihat dengan `payroll:read` atau `payroll:config` (selain itu `compensation` dikosongkan dan `compensation_hidden: true`).

**Request** (`kind: "career_path"`)
```json
{
  "kind": "career_path",
  "career_path_type": "promotion",
  "effective_date": "2027-01-01",
  "position_id": "pos_02H8...",
  "reason": "Promosi kinerja tahunan"
}
```
**Request** (`kind: "work_policy"`)
```json
{ "kind": "work_policy", "effective_date": "2026-12-15", "schedule_type": "rotation", "pattern_id": "pat_02H8..." }
```
**Request** (`kind: "compensation"`)
```json
{
  "kind": "compensation",
  "effective_date": "2027-02-01",
  "compensation": {
    "structure_id": "sst_02H8...",
    "schedule_id": null,
    "reason": "promotion",
    "overrides": [{ "component_id": "pc_02H8...", "amount": 8500000 }]
  }
}
```
**Response `201 Created`** — status `pending`; karyawan belum berubah sama sekali. Satu karyawan hanya boleh punya satu baris terbuka (pending/scheduled) per kind per tanggal efektif.

### GET /mutation-requests

Daftar pengajuan tenant, terbaru dulu. Query: `status` (`pending`/`scheduled`/`approved`/`rejected`/`failed`), `employee_id`, `batch_id`, `page`, `per_page`.

### GET /mutation-requests/{id}

Detail satu pengajuan — termasuk `review_notes`/`failure_reason` bila sudah direview.

### POST /mutation-requests/{id}/approve / POST /mutation-requests/{id}/reject

**Request** (opsional)
```json
{ "notes": "Sudah dikonfirmasi manajer unit" }
```
**Response `200 OK`** — pengajuan dengan status terbaru. Approve dengan `effective_date` di masa depan menjadikan baris `scheduled`; job harian menerapkannya pada tanggalnya (baris yang jatuh di tanggal sama diterapkan berurutan: career path → work policy → compensation).
- **approve** mengeksekusi use case aslinya (transition/assignment/offboarding). Sukses → `approved`. Gagal (mis. status karyawan sudah berubah sejak diajukan) → `failed` dengan `failure_reason` terisi; **error dari use case aslinya tetap dikembalikan ke caller** (mis. `422 INVALID_TRANSITION`), karyawan tidak berubah.
- **reject** tidak pernah mengeksekusi apapun; langsung `rejected`.
- Meninjau pengajuan yang bukan `pending` (sudah direview sebelumnya) mengembalikan `422 MUTATION_REQUEST_NOT_PENDING`.

---

## 9. GET /employees/{id}/subordinates

Daftar bawahan langsung (berdasarkan `manager_id`). Tambahkan `?recursive=true` untuk seluruh sub-pohon.

**Response `200 OK`**
```json
{
  "success": true,
  "data": [
    { "id": "emp_0AH8...", "full_name": "Andi", "position": "Staff" },
    { "id": "emp_0BH8...", "full_name": "Sari", "position": "Staff" }
  ]
}
```

---

## 9a. GET /employees/{id}/reporting-line

Atasan **efektif** karyawan — sama dengan yang dipakai routing approval (`02-org-structure.md` §4.2). `?levels=N` (default 1, maks 10). List kosong = tidak ada atasan yang bisa di-resolve.

**Response `200 OK`**
```json
{
  "success": true,
  "data": [
    { "level": 1, "employee_id": "emp_09H8...", "full_name": "Sari", "user_id": "usr_...", "has_account": true, "source": "manager_id" },
    { "level": 2, "employee_id": "emp_01H8...", "full_name": "Budi", "has_account": false, "source": "org_unit_head" }
  ]
}
```

---

## 10. Dokumen Karyawan

File tersimpan di object storage (bucket privat) — alur upload dua langkah: minta presigned URL, upload langsung ke storage dari klien, lalu konfirmasi ke backend.

**Daftar — `GET /employees/{id}/documents`**
```json
{
  "success": true,
  "data": [
    { "id": "doc_01H8...", "type": "contract", "file_name": "kontrak-2026.pdf", "file_url": "https://.../presigned...", "uploaded_at": "2026-09-01T..." }
  ]
}
```
`file_url` adalah presigned download URL berumur pendek, dihasilkan ulang setiap request (tidak pernah ada URL publik permanen).

**Langkah 1 — `POST /employees/{id}/documents/presign`**
```json
{ "content_type": "application/pdf" }
```
**Response `200 OK`**
```json
{ "success": true, "data": { "presign_url": "https://storage.example/.../pending/...", "key": "pending/employee-documents/emp_.../uuid.pdf", "expires_in": 900 } }
```
Klien lalu `PUT` file langsung ke `presign_url`.

**Langkah 2 — `POST /employees/{id}/documents`** (konfirmasi)
```json
{ "type": "contract", "file_name": "kontrak-2026.pdf", "key": "pending/employee-documents/emp_.../uuid.pdf" }
```
**Response `201 Created`.** Backend mengonfirmasi upload benar terjadi, mempromosikan objek dari staging ke key final, lalu menyimpan record. Tipe: `contract`, `id_card`, `certificate`, `tax`, `other`.

**Hapus — `DELETE /documents/{doc_id}`** → `204 No Content`. Menghapus record sekaligus objek storage-nya.

> Dokumen berisi data pribadi/sensitif — akses dibatasi RBAC & disimpan di bucket privat (UU PDP).

---

## 11. Org Units

**Buat — `POST /org-units`**
```json
{ "name": "Departemen Akuntansi", "parent_id": "org_00H8...", "type": "department", "head_employee_id": "emp_01H8..." }
```

**Detail — `GET /org-units/{id}`** → unit + anak langsung.
```json
{
  "success": true,
  "data": {
    "id": "org_01H8...",
    "name": "Departemen Akuntansi",
    "parent_id": "org_00H8...",
    "children": [
      { "id": "org_0AH8...", "name": "Tim AP" },
      { "id": "org_0BH8...", "name": "Tim AR" }
    ]
  }
}
```

**Ubah — `PATCH /org-units/{id}`** → ubah nama/parent/head. `head_employee_id` harus karyawan aktif satu tenant (`422 INVALID_ORG_UNIT_HEAD`); `""` menghapus kepala unit.
**Hapus — `DELETE /org-units/{id}`** → `204`; **Error:** `409 ORG_UNIT_NOT_EMPTY` bila masih ada anak/karyawan.

**Karyawan di unit — `GET /org-units/{id}/employees`** → daftar (mendukung `?recursive=true`).

**Urutan unit — `PUT /org-units/order`** → menyimpan urutan anak-anak satu induk (dipakai UI drag & drop di halaman Organisasi).
```json
{ "parent_id": "org_00H8...", "ids": ["org_0BH8...", "org_0AH8..."] }
```
`parent_id` dikosongkan/dihilangkan untuk unit puncak. `ids` wajib memuat **semua** anak langsung induk itu, masing-masing tepat sekali (aktif maupun nonaktif) — bila tidak, `422 VALIDATION_ERROR` ("reload and try again"). Respons `200` `{ "ids": [...] }`; `sort_order` diberi nomor `1..n` sesuai urutan.

Setiap respons unit memuat `sort_order` (posisi di antara saudara, mulai 1). Unit baru dan unit yang dipindah ke induk lain ditaruh di urutan terakhir. Semua daftar unit, `/org-chart`, dan pohon org diurutkan `sort_order` lalu `name`. Laporan yang dikelompokkan per departemen (register payroll, rekap absensi `/attendance/summary/matrix`) menampilkan grup sesuai urutan pohon ini (pre-order: induk lalu anak-anaknya); grup "tanpa departemen" selalu paling akhir.

---

## 12. GET /org-chart

Struktur organisasi utuh (pohon) untuk visualisasi.

**Response `200 OK`**
```json
{
  "success": true,
  "data": {
    "id": "org_00H8...",
    "name": "Divisi Keuangan",
    "children": [
      {
        "id": "org_01H8...", "name": "Departemen Akuntansi",
        "children": [
          { "id": "org_0AH8...", "name": "Tim AP", "children": [] }
        ]
      }
    ]
  }
}
```
Parameter opsional: `?root=org_01H8...` (subtree), `?depth=2` (batasi kedalaman).

---

## 13. Positions

**Buat — `POST /positions`**
```json
{ "title": "Manager Akuntansi", "headcount": 1, "org_unit_id": "org_01H8..." }
```
`headcount` ≥ 1 (tidak diisi = 1; `422 INVALID_HEADCOUNT`).

**Ubah — `PATCH /positions/{id}`** (`headcount` tidak boleh < 1 atau < jumlah pemegang saat ini → `422 INVALID_HEADCOUNT`), **Hapus — `DELETE /positions/{id}`** (`204`; `409 POSITION_IN_USE` bila masih dipakai assignment aktif).

## 13a. Job Grades

**Buat — `POST /job-grades`**
```json
{ "code": "MGR", "name": "Manager", "rank": 30 }
```
`code` disimpan huruf besar dan unik per tenant (`409 JOB_GRADE_CODE_TAKEN`). `rank` ≥ 0.

**Ubah — `PATCH /job-grades/{id}`** → `code`/`name`/`rank`/`is_active`. **Hapus — `DELETE /job-grades/{id}`** → nonaktifkan (`204`).

---

## 14. Bulk Import (Async)

Untuk migrasi/onboarding tenant baru yang sudah punya banyak data karyawan. Satu file maksimal **1.000 baris / 5 MB** (`.xlsx` atau `.csv`). Semua route impor termasuk benefit paket `core_hr`. Mode yang tersedia saat ini: **tambah karyawan baru saja** — NIK yang sudah terdaftar menjadi baris bermasalah (mode *upsert* belum tersedia).

### 14.1 Template
**`GET /employees/import/template`** → `employees-import-template.xlsx` dengan tiga sheet:
- **Employees**: baris judul (kolom wajib bertanda `*`), sel tanggal/NIK/nomor berformat teks, drop-down untuk Org Unit, Position, Work Branch, Schedule Type, Pattern, Starting Status, Contract Type, Gender, Marital Status, Religion, Tax ID Type, Currently Pregnant, Bank, dan custom field bertipe select/boolean.
- **Reference**: Org Unit, Position (beserta unitnya), Branch, Contract Type (nama + kode), Schedule Pattern (nama + tipe, dari attendance), Religion & Bank (nama + kode common code), pilihan tetap (Gender, Marital Status, Schedule Type, Starting Status, Tax ID Type, Currently Pregnant), opsi custom field select — diambil dari data tenant saat template diunduh.
- **Guide**: petunjuk pengisian.

Kolom (mencakup semua field `POST /employees` dari form Add Employee + satu rekening utama): Employee No, Full Name\*, Short Name, NIK\*, Work Email\*, Phone / WhatsApp, Hire Date\*, Org Unit\*, Position\*, Work Branch, Direct Manager (Employee No), Schedule Type, Pattern, Starting Status, Contract Type, Contract Start, Contract End, Contract Remark, Date of Birth, Place of Birth, Gender, Marital Status, Religion, Nationality, Tax ID Type, Tax ID Number, NPWP (alias lama), Family Card Number (KK), Number of Children, Height (cm), Weight (kg), Currently Pregnant, ID Card Address, Address Line 1, Address Line 2, Province, City / Regency, District, Village, Region Code, Postal Code, Bank, Account Number, Account Holder, lalu satu kolom per **custom field aktif** (judul = label field). Org Unit/Position/Branch/Pattern/Contract Type/Religion/Bank ditulis dengan **nama** (Contract Type/Religion/Bank boleh juga kodenya); API menerjemahkannya ke ID/kode. Bila Contract Type diisi, kontrak pertama ikut dibuat (Contract Start kosong = Hire Date, Contract End kosong = tanpa batas). Schedule Type + Pattern diisi bersama (pattern harus bertipe sama) → Work Policy awal. Direct Manager = Employee No karyawan yang sudah ada atau baris di atasnya dalam file (baris diimpor berurutan). Bank + Account Number + Account Holder diisi bersama → `bank_accounts[0]` dengan `is_primary: true`. Alamat wilayah ditulis sebagai **nama** Province → City / Regency → District → Village (boleh berhenti di level mana pun, tidak boleh melompati level; dicocokkan per tingkat tanpa memedulikan huruf besar/kecil) atau sebagai `Region Code` — tidak keduanya. Sheet Reference memuat daftar Province dan City / Regency; drop-down City mengikuti Province di baris yang sama (named range `CITY_<kode provinsi>` + `INDIRECT`). District dan Village diketik. Bila wilayah.id tidak bisa dihubungi saat template diunduh, daftar wilayah dilewati; saat cek/impor, baris dengan kolom wilayah ditandai bermasalah. Tax ID Type kosong dengan Tax ID Number terisi = `npwp`; kolom `NPWP` lama dipakai hanya bila keduanya kosong. Judul kolom dicocokkan tanpa memedulikan huruf besar/kecil dan tanda `*`; nama key teknis (`full_name`, `national_id`, …) juga diterima; template lama (tanpa kolom baru) tetap valid. Cek (dry-run) menjalankan validasi yang sama dengan `POST /employees` sebelum menyimpan — termasuk tax ID, rekening, manager dan common code.

### 14.2 Alur
```
1) POST /employees/import/presign  {file_name, content_type}
        └─ { upload_url, file_ref }  → browser PUT file ke upload_url
2) POST /employees/import  (cek / dry-run, sinkron)
        └─ file dipindah ke imports/{tenant}/{job_id}/…, tiap baris divalidasi, TIDAK ada karyawan dibuat
        └─ balikan job cek (errors per baris) + pratinjau baris siap
3) POST /bulk/jobs/{check_job_id}/commit  → 202, job impor baru (pending)
        └─ worker memproses (one-off scheduler job → antrean core-hr)
        └─ baris gagal DILEWATI & dicatat (tidak rollback); progres diperbarui tiap 10 baris
4) GET /bulk/jobs/{id}  (polling) sampai status completed / failed
```
Commit dua kali atas cek yang sama mengembalikan job impor yang sama. Bila worker mengulang job yang terputus, baris yang sudah terbuat akan tercatat sebagai "NIK already exists" (tidak terduplikasi).

### 14.3 Request cek
```json
{
  "file_ref": "pending/imports/{tenant_id}/7b1c….xlsx",
  "file_name": "karyawan-november.xlsx",
  "options": { "create_account": true, "send_invitations": false }
}
```
| Field | Default | Fungsi |
|---|---|---|
| `options.create_account` | `true` | Buat akun login (Pola A) untuk tiap karyawan |
| `options.send_invitations` | `false` | `true` → undangan dikirim otomatis setelah impor selesai; `false` → ditahan (14.5) |

### 14.4 Response
**Cek — `200 OK`**
```json
{
  "success": true,
  "data": {
    "job": {
      "job_id": "…", "kind": "import", "dry_run": true, "status": "completed",
      "file_name": "karyawan-november.xlsx", "total": 52, "succeeded": 49, "failed": 3,
      "errors": [
        { "row": 12, "field": "NIK", "issue": "Duplicate NIK in row 7", "employee": "Citra Dewi" },
        { "row": 19, "field": "Position", "issue": "\"Sales Lead\" is not a position in \"Marketing\"", "employee": "Dani" }
      ]
    },
    "ready": [ { "row": 2, "full_name": "Budi Santoso", "national_id": "3175…", "email": "budi@…", "org_unit": "Engineering", "position": "Software Engineer", "branch": "Jakarta HQ", "manager": "EMP-0001", "schedule": "Office Hours" } ]
  }
}
```
`row` = nomor baris di Excel (judul = baris 1; `0` = masalah file secara keseluruhan). Pada job cek, `succeeded` = baris siap impor. Masalah pada file itu sendiri (tipe tidak didukung, kolom wajib hilang, > 1.000 baris) → `422`, dan job cek tercatat `failed`.

**Commit — `202 Accepted`**: job impor (`dry_run: false`, `status: pending`, `source_job_id` = job cek, `status_url`).

**Status job — `GET /bulk/jobs/{id}`**: `status` (`pending` | `processing` | `completed` | `failed`), `total`, `processed`, `succeeded`, `failed`, `errors`, `created_count`, `invitations_sent`, `created_by_label`. Pada job impor, `errors` juga bisa berisi catatan untuk baris yang tetap terimpor (mis. kontrak gagal dibuat).

**Baris bermasalah — `GET /bulk/jobs/{id}/problems`**: `.xlsx` berisi baris bermasalah dari file asli + kolom *Problem*, siap diperbaiki & diunggah ulang.

### 14.5 Kirim Undangan Setelah Import
- **`POST /bulk/jobs/{id}/invitations`** — undangan aktivasi untuk semua karyawan yang dibuat job impor ini dan akunnya masih `pending`. Response `{ "sent": 48 }`.
- **`POST /employees/invitations/send`** — undangan umum: `{ "scope": "all_pending" }` atau `{ "employee_ids": [...] }`.

---

## 15. Export

**`GET /employees/export`** — mendukung `format=csv|xlsx`, filter sama seperti list, dan `template_compatible=true` agar hasil ekspor bisa **diedit massal lalu diimpor ulang** (round-trip).

- Data kecil → unduh langsung.
- Data besar → `202 Accepted` + `job_id`, unduh via `result_url` saat selesai.

**Kegunaan:** backup, laporan, dan edit massal (export → ubah di Excel → import kembali dengan `mode: upsert`).

### 15.1 Export profil karyawan (PDF)

**`GET /employees/{id}/export/{kind}`** (`employees:read`, dibatasi cabang) dan **`GET /me/employee/export/{kind}`** (ESS, profil sendiri). Respons `application/pdf` dengan `Content-Disposition: attachment`.

| `kind` | Isi | Tujuan |
|---|---|---|
| `cv` | Header (foto, nama, jabatan, unit/cabang, email kerja, telepon, kota), ringkasan profil, keahlian, pengalaman kerja (karier internal + riwayat kerja sebelumnya), pendidikan, sertifikasi, pelatihan, penghargaan. Section kosong tidak dicetak. | Dokumen profesional untuk dibagikan — **tanpa** data sensitif (NIK, KK, NPWP, rekening, keluarga, medis, gaji, sanksi). |
| `biodata` | Seluruh data profil: data pribadi (+ pasfoto 3x4), alamat, kepegawaian, identitas pajak, rekening, kontak darurat, keluarga, pendidikan, riwayat kerja sebelumnya, karier internal, sertifikasi, pelatihan, kesehatan, penilaian, penghargaan & sanksi, asuransi, custom fields, blok tanda tangan. Section kosong tetap dicetak ("Tidak ada data"). | Arsip HR — bertanda **RAHASIA**. |

- **Ringkasan CV** memakai `profile_summary` karyawan ("Tentang saya", teks bebas maks. 2000 karakter, boleh diubah sendiri lewat `PATCH /me/employee` — `""` mengosongkan). Bila kosong, ringkasan dibuat otomatis dari jabatan, perusahaan, tanggal bergabung, dan penempatan. Field ini ikut di respons `GET /employees/{id}` dan `GET /me/employee`.
- **Keahlian (Skills)** adalah record list `skill_records`: `{skill_type, skill_name, skill_level, remark}`. `skill_type` dan `skill_level` adalah common code (kategori `skill_type`: technical, computer, language, soft_skill, managerial, license, other; kategori `skill_level`: beginner, intermediate, advanced, expert — tenant bisa mengubahnya). `skill_name` wajib. Respons menyertakan `skill_type_name`/`skill_level_name`. Diganti utuh (whole-array replace) seperti record lain, bisa diubah karyawan sendiri. Tampil di tab Others profil karyawan, di CV (dikelompokkan per jenis, dilewati bila kosong), dan di biodata (tabel).
- **Riwayat pekerjaan sebelumnya** (`prior_employment_records[]`) punya field tambahan agar di CV tampil seperti karier internal: `department`, `location`, `job_level` (teks bebas), `employment_type` (common code `contract_type`; respons menyertakan `employment_type_name`), `job_description`, dan `reason_for_leaving` (hanya dicetak di biodata). Di CV: "Jabatan — Perusahaan", lalu "Departemen · Lokasi · Level · Jenis kontrak", lalu deskripsi pekerjaan. Label UI: `last_position` = Position, `last_job` = Job Function (nama field API tidak berubah).
- **Link dokumen eksternal**: `certificates[].document_url` dan `training_records[].document_url` (opsional, URL `http/https` absolut, maks. 500 karakter; kosong = hapus; selain itu `400 VALIDATION_ERROR`). Di CV dicetak sebagai link "Lihat dokumen / View document" yang bisa diklik; di biodata ditulis di kolom keterangan.
- Halaman ESS **My CV** memakai `PATCH /me/employee` untuk `profile_summary`, `skill_records`, `prior_employment_records`, `academic_records`, `certificates`, `training_records`. Karier internal serta penghargaan/sanksi tetap dikelola HR.
- `lang=id` (default) atau `lang=en` — bahasa label dokumen.
- Nama file: `CV-<no_karyawan>-<nama>.pdf` / `Biodata-<no_karyawan>-<nama>.pdf`.
- Foto diambil dari avatar karyawan (JPG/PNG, maks 3 MB); bila gagal dimuat, dokumen tetap dibuat tanpa foto.
- Penghargaan di CV hanya entri reward/warning yang jenisnya terbaca sebagai penghargaan (mis. "Reward", "Penghargaan"); sanksi hanya muncul di biodata.
- `kind` lain → `400 VALIDATION_ERROR`.

---

## 16. Ringkasan Error Modul

| Code | HTTP | Arti |
|---|---|---|
| `EMPLOYEE_ALREADY_EXISTS` | 409 | national_id duplikat dalam tenant |
| `EMAIL_ALREADY_HAS_ACCOUNT` | 409 | Email sudah dipakai akun lain saat buat akun |
| `EMPLOYEE_ACTIVE` | 409 | Hapus/arsip ditolak; masih aktif |
| `INVALID_TRANSITION` | 422 | Transisi status tidak diizinkan |
| `INVALID_ORG_UNIT` | 422 | Unit tidak valid/aktif |
| `ORG_UNIT_NOT_EMPTY` | 409 | Unit masih punya anak/karyawan |
| `POSITION_IN_USE` | 409 | Posisi masih dipakai assignment aktif |
| `POSITION_FULL` | 409 | Position sudah penuh (terisi ≥ headcount) — create karyawan, bulk import, assignment, mutasi |
| `INVALID_HEADCOUNT` | 422 | Headcount < 1 atau di bawah jumlah pemegang saat ini |
| `JOB_GRADE_CODE_TAKEN` | 409 | Code grade sudah dipakai di tenant |
| `INVALID_JOB_GRADE` | 422 | `job_grade_id` bukan grade aktif milik tenant |
| `INVALID_JOB_GRADE_ARGUMENT` | 422 | Code/name kosong atau rank negatif |
| `MANAGER_INVALID` | 422 | Atasan tidak ada / beda tenant / tidak aktif |
| `MANAGER_SELF` | 422 | Karyawan dijadikan atasan dirinya sendiri |
| `MANAGER_CYCLE` | 422 | Perubahan atasan membentuk siklus |
| `INVALID_ORG_UNIT_HEAD` | 422 | Kepala unit bukan karyawan aktif satu tenant |
| `MUTATION_REQUEST_NOT_PENDING` | 422 | Approve/reject pada pengajuan yang sudah direview |
| `CONTRACT_NOT_ACTIVE` | 422 | Terminate/expire pada kontrak yang sudah tidak aktif, atau supersede (perpanjangan) kontrak `terminated`/`superseded` |
| `INVALID_CONTRACT_TYPE` | 422 | Tipe kontrak bukan pkwt/pkwtt/permanent/contract/intern/outsource |
| `PREVIOUS_CONTRACT_MISMATCH` | 422 | `previous_contract_id` bukan milik karyawan yang sama |
| `INVALID_CONTRACT_DOCUMENT_TYPE` | 422 | Tipe dokumen kontrak tidak valid |
| `VALIDATION_ERROR` | 400/422 | Input tidak lolos validasi |
