<!-- 📁 modules/mobile/api/core-hr.md -->
# Mobile API · Core HR

Endpoint Core HR untuk mobile: profil diri, update kontak, CV saya & export PDF, dokumen, wilayah, direktori, serta riwayat/work policy/kontrak diri. Prefix `/api/v1/core-hr`. Pengelolaan karyawan, katalog, dan master data tetap di web.

> Referensi lengkap: [`../../core-hr/04-api-contract.md`](../../core-hr/04-api-contract.md).

---

## 1. Profil Saya — `GET /core-hr/me/employee`
**Permission:** `employees:self`. Mengembalikan record karyawan lengkap milik user login, antara lain:
- identitas: `id`, `employee_number`, `full_name`, `email`, `phone`, `address`, `emergency_contact`
- penempatan: `position_name`, `org_unit_name`, `branch_name`, `status`
- CV: `profile_summary` ("Tentang saya"), `skill_records` (lihat §7)
- lainnya: `custom_fields`, `avatar_url`

`id` di sini adalah **employee id** karyawan.

## 2. Perbarui Data Diri — `PATCH /core-hr/me/employee`
**Permission:** `employees:self`. Body sama dengan `PATCH /core-hr/employees/{id}` (semua field opsional, hanya yang dikirim yang diubah), **kecuali** field yang dikelola HR:

| Ditolak | Alasan |
|---|---|
| `branch_id`, `org_unit_id`, `position_id` | Penempatan, hanya lewat mutasi |
| `manager_id` | Atasan diatur HR |
| `custom_fields` | Field tambahan tenant. Label/tipe/opsinya dari `GET /core-hr/me/employee-fields` (`employees:self`) |
| `appraisal_records`, `reward_warning_records` | Catatan penilaian / penghargaan & SP milik HR |

Field di luar body admin (`employee_number`, status, job grade, dll) juga ditolak. Field yang ditolak membuat **seluruh** request gagal dengan `422 VALIDATION_ERROR` (pesan menyebut nama field), bukan diabaikan diam-diam.

Yang boleh, antara lain: `full_name`, `short_name`, `email`, `phone`, `address`, `emergency_contact`, `national_id`, `birth_date`, `birth_place`, `gender`, `marital_status`, `religion`, `nationality`, `number_of_children`, `is_pregnant`, `id_card_address`, `family_card_number`, `height_cm`, `weight_kg`, `tax_identity_type` / `tax_identity_number` (atau `npwp`), `bank_accounts`, `profile_summary`, serta daftar riwayat `skill_records`, `academic_records`, `prior_employment_records`, `certificates`, `family_records`, `training_records`, `medical_records`, `insurance_records` (tiap daftar diganti utuh). Validasi sama dengan admin, mis. format & keunikan NIK.

Mengosongkan nilai: kirim `""` untuk `short_name`, `birth_place`, `nationality`, `id_card_address`, `religion`, `family_card_number`. Field angka tidak punya nilai kosong (`null` = tidak diubah), jadi sebutkan namanya di `clear_fields`, mis. `{ "clear_fields": ["height_cm"] }`. Yang diterima: `number_of_children`, `height_cm`, `weight_kg`; nama lain ditolak `VALIDATION_ERROR`. Respons profil juga memuat `manager_name` dan `pattern_name`.

`gender` hanya `male` / `female`. Sejak 29 Nov 2026 nilai kosong (`""`) ditolak `422 VALIDATION_ERROR`; jangan sertakan field-nya bila tidak diubah ([CORE-5](../issues/core-hr.md#core-5)).

Contoh (kontak):
```json
{
  "phone": "0813xxxx",
  "address": { "line1": "Jl. Merdeka No. 10", "line2": "RT 01/RW 02", "region_code": "31.71.01.1001", "postal_code": "10110" },
  "emergency_contact": { "name": "Sari", "relationship": "<kode family_relationship>", "phone": "0812yyyy" }
}
```
- `address.region_code` adalah kode wilayah terdalam yang dipilih (kelurahan/desa) dari §4. Objek `address` diganti utuh.
- Response `address` juga memuat `province_name`, `city_name`, `district_name`, `village_name` (diisi API dari `region_code`; tidak perlu dikirim).
- `emergency_contact.relationship` memakai common code `family_relationship`.
- Response `200` berisi profil terbaru. Perubahan langsung berlaku; belum ada approval HR, **termasuk untuk `bank_accounts`** (keputusan sementara, lihat [issue CORE-4](../issues/core-hr.md#core-4)).

## 3. Dokumen Saya — `GET /core-hr/me/documents` · `GET /core-hr/me/documents/{doc_id}`
**Permission:** `employees:self`.
```json
{ "success": true, "data": [ { "id": "…", "type": "contract", "type_name": "Contract", "file_name": "Kontrak_2024.pdf", "file_url": "https://…", "uploaded_at": "…" } ] }
```
`type` adalah common code `document_type`; tampilkan `type_name` sebagai label. `file_url` adalah link unduh sementara. Dokumen milik orang lain mengembalikan `404`.

### 3a. Upload Dokumen Saya — `POST /core-hr/me/documents/presign` → PUT file → `POST /core-hr/me/documents`
**Permission:** `employees:self`. Alur dan body sama dengan route admin `/employees/{id}/documents…`. Dokumen langsung tersimpan tanpa verifikasi HR.
1. `POST /core-hr/me/documents/presign` `{ "content_type": "application/pdf" }` (jpg/png/webp/pdf) → `{ presign_url, key, expires_in }`.
2. `PUT` file ke `presign_url`.
3. `POST /core-hr/me/documents` `{ "type": "<kode document_type>", "file_name": "KTP.pdf", "key": "<key dari presign>" }` → `201` dokumen (dengan `file_url`).
- `key` harus hasil presign untuk karyawan yang sama; key lain atau file yang belum ter-upload / kedaluwarsa → `422 VALIDATION_ERROR`.

## 4. Wilayah — `GET /core-hr/regions/*`
**Permission:** cukup login. Untuk dropdown berjenjang.
```
GET /core-hr/regions/provinces
GET /core-hr/regions/cities?province=31
GET /core-hr/regions/districts?city=31.71
GET /core-hr/regions/villages?district=31.71.01
```
```json
{ "success": true, "data": [ { "code": "31.71", "name": "Jakarta Pusat" } ] }
```

## 5. Direktori — `GET /core-hr/me/directory?search=sari&page=1&per_page=20`
**Permission:** `directory:self`. *(Sebelumnya `GET /core-hr/directory` dengan `employees:directory`.)* Role `employee` memilikinya secara default; tenant bisa mencabutnya per role.
```json
{
  "success": true,
  "data": [
    { "id": "…", "full_name": "Sari", "employee_number": "1044", "email": "sari@example.com", "position_name": "HR Officer", "org_unit_name": "HR", "branch_name": "Jakarta", "avatar_url": "…" }
  ],
  "pagination": { "page": 1, "per_page": 20, "total_items": 1, "total_pages": 1 }
}
```
Hanya karyawan aktif yang ditampilkan, dengan `per_page` maksimal 50. Data pribadi (NIK, alamat, kontak pribadi) tidak pernah muncul di sini.

## 6. Riwayat, Work Policy, Kontrak & Atasan Saya
**Permission:** `employees:self`. Read-only, selalu untuk karyawan milik user login (tanpa `{id}`).

- `GET /core-hr/me/history` — bentuk sama dengan `GET /employees/{id}/history` (`assignments`; riwayat status ada di `employee_status` tiap entri). Tiap assignment juga membawa `branch_name`, `org_unit_name`, `position_name` (opsional; kosong bila lookup gagal), karena karyawan tidak punya izin memanggil endpoint lookup branch/org unit/posisi.
- `GET /core-hr/me/work-policies` — bentuk sama dengan `GET /employees/{id}/work-policies`, plus `pattern_name` (opsional) untuk nama schedule pattern dari modul attendance.
- `GET /core-hr/me/contracts?status=&type=&page=1&per_page=20` — bentuk dan filter sama dengan `GET /employees/{id}/contracts` (paginated, `type_name` sebagai label).
- `GET /core-hr/me/reporting-line?levels=1` — atasan efektif sendiri, bentuk sama dengan `GET /employees/{id}/reporting-line` (`levels` 1–10, default 1). Tiap item: `level`, `employee_id`, `full_name`, `user_id`, `has_account`, `source` (`manager_id` / `org_unit_head`). Daftar kosong = atasan tidak ditemukan.

## 7. CV Saya & Export Profil (PDF) — *baru, November 2026*
**Permission:** `employees:self`. Web ESS sudah punya halaman **My CV**; mobile bisa menyajikan fitur yang sama. Tidak ada endpoint khusus CV untuk edit: semuanya lewat `GET`/`PATCH /core-hr/me/employee` (§1–§2).

### 7a. Export PDF — `GET /core-hr/me/employee/export/{kind}?lang=id|en`
| `kind` | Isi |
|---|---|
| `cv` | CV profesional: foto, nama, jabatan, unit/cabang, kontak kerja, ringkasan, keahlian, pengalaman kerja (karier internal + riwayat kerja sebelumnya), pendidikan, sertifikasi, pelatihan, penghargaan. **Tanpa** data sensitif (NIK, KK, NPWP, rekening, keluarga, medis, gaji, sanksi). Section kosong tidak dicetak. |
| `biodata` | Biodata lengkap (bertanda **RAHASIA**): semua data pribadi, kepegawaian, pajak, rekening, keluarga, riwayat, kesehatan, asuransi, dll. |

- `lang`: `id` (default) atau `en`, untuk bahasa label dokumen.
- Response **binary** `application/pdf` (bukan envelope JSON) dengan `Content-Disposition: attachment; filename="CV-<no_karyawan>-<nama>.pdf"`. Simpan/buka dengan viewer PDF atau share sheet. Error tetap envelope JSON (cek `Content-Type`).
- `kind` selain `cv`/`biodata` → `400 VALIDATION_ERROR`.
- Foto diambil dari avatar. Kalau gagal dimuat, PDF tetap dibuat tanpa foto.

### 7b. Edit CV — `PATCH /core-hr/me/employee`
Urutan layar mengikuti urutan CV. Field yang bisa diubah karyawan sendiri:

| Section CV | Field | Catatan |
|---|---|---|
| Tentang saya | `profile_summary` | Teks bebas, maks. 2000 karakter; `""` mengosongkan. Bila kosong, CV memakai ringkasan otomatis (jabatan, perusahaan, penempatan). |
| Keahlian | `skill_records[]` | `{ skill_type, skill_name, skill_level, remark }`. `skill_name` wajib. `skill_type` = common code `skill_type`, `skill_level` = common code `skill_level`. Respons menambah `skill_type_name`, `skill_level_name`. |
| Pengalaman kerja sebelumnya | `prior_employment_records[]` | Field baru: `department`, `location`, `job_level` (teks), `employment_type` (common code `contract_type`, respons `employment_type_name`), `job_description`, `reason_for_leaving` (hanya dicetak di biodata). Label UI: `last_position` = Jabatan/Position, `last_job` = Fungsi pekerjaan/Job function. |
| Pendidikan | `academic_records[]` | `grade_point` (IPK) desimal. Kirim sebagai angka (`3.75`); tampilkan dengan koma untuk bahasa Indonesia. |
| Sertifikasi | `certificates[]` | Field baru `document_url` (opsional). |
| Pelatihan | `training_records[]` | Field baru `document_url` (opsional). |
| Karier internal, Penghargaan | — | Read-only. Dikelola HR; ambil dari `GET /core-hr/me/history` (§6). |

- Tiap daftar **diganti utuh**: kirim seluruh array setelah add/edit/hapus satu item, bukan item itu saja.
- `document_url`: URL `http`/`https` absolut, maks. 500 karakter, kosong = hapus. Di CV dicetak sebagai link "Lihat dokumen / View document". Di mobile tampilkan sebagai tombol buka link eksternal.
- Opsi dropdown `skill_type`, `skill_level`, dan `contract_type` diambil dari common code tenant, sama seperti field common code lain di profil.

Contoh:
```json
{
  "profile_summary": "HR generalist dengan 5 tahun pengalaman di payroll dan rekrutmen.",
  "skill_records": [
    { "skill_type": "language", "skill_name": "English", "skill_level": "advanced", "remark": "TOEFL 560" }
  ],
  "certificates": [
    { "certificate_name": "Certified HR Professional", "certificate_date": "2025-03-10", "document_url": "https://drive.example.com/cert.pdf" }
  ]
}
```

---

## Catatan Mobile
- Semua route `/core-hr/me/*` hanya butuh `employees:self`; `employees:read` tidak lagi diterima di sini.
- Definisi field custom: `GET /core-hr/me/employee-fields` *(sebelumnya `GET /core-hr/employee-fields`, sekarang khusus HR)*.
- Registrasi karyawan, kelola org/katalog, dan master data tetap di web.
- Foto profil akun memakai `POST /auth/me/avatar/presign` → `/confirm`.
