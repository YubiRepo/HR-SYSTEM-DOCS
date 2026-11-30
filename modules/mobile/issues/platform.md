<!-- 📁 modules/mobile/issues/platform.md -->
# Issues Backend — Platform & Langganan

Temuan modul **Platform / Entitlement** saat integrasi aplikasi mobile. Dicek ke server (`192.168.1.29:8111`) dan kode `HR-SYSTEM-API` (`a51daf4`, 26 Nov 2026). Keterangan status & prioritas: [Issues Backend](./README.md).

| ID | Judul | Prioritas | Status |
|---|---|---|---|
| [PLAT-1](#plat-1) | Trial habis diam-diam → semua tulis ditolak `SUBSCRIPTION_READ_ONLY` | P2 | `Perlu keputusan` |
| [PLAT-2](#plat-2) | Tidak ada cara perpanjang trial tanpa mengubah status jadi `active` | P3 | `Perlu keputusan` |
| [PLAT-3](#plat-3) | **Perilaku berubah:** bahasa pesan dan status 24 error code | P2 | `Done` (BE) — mobile perlu menyesuaikan |

---

### PLAT-1
**Trial habis diam-diam → semua tulis ditolak `SUBSCRIPTION_READ_ONLY`** · P2 · `Perlu keputusan`

- **Temuan (25 Nov 2026):** trial **PT Nurdiansyah** berakhir 18 Nov dan **PT Yubi Techno Craft** 25 Nov (siang). Setelah itu `access_mode: read_only`: clock-in, koreksi, pengajuan cuti/lembur, SPL ditolak `402 SUBSCRIPTION_READ_ONLY` dengan pesan bahasa Inggris. Tidak ada peringatan sebelumnya ke admin maupun karyawan.
- **Dampak:** di tenant demo/testing, tim mengira app error (*"absen di akun Nurdi error"*). Di tenant nyata, karyawan tiba-tiba tidak bisa absen.
- **Di app (25 Nov 2026):** pesan error diterjemahkan; Dashboard menampilkan banner *"Langganan perusahaan berakhir"* dari `GET /entitlement/me` (`access_mode`).
- **Pertanyaan / usulan:**
  1. Absen (clock-in/out) dikecualikan dari read-only selama masa grace (`grace_ends_at`), agar data kehadiran tidak bolong?
  2. Notifikasi ke tenant admin H-7 / H-1 sebelum trial / periode habis.
  3. Tenant demo/testing diberi trial panjang atau plan khusus yang tidak kedaluwarsa.
- **Keputusan:** (26 Nov 2026) **belum diputuskan.** Opsi yang diusulkan: notifikasi H-7/H-1, absen tetap jalan selama grace, endpoint *extend trial*, plan demo tanpa kedaluwarsa.
- **Catatan BE:** —

### PLAT-2
**Tidak ada cara perpanjang trial tanpa mengubah status jadi `active`** · P3 · `Perlu keputusan`

- **Endpoint:** `POST /platform/tenants/{id}/subscription` (Change Tenant Subscription), satu-satunya cara memperpanjang.
- **Temuan (kode `subscription_management.go` → `Subscription.ChangePlan`):** bila status `trialing`, otomatis menjadi `active` dan `trial_ends_at` dihapus. Tidak ada endpoint *extend trial*.
- **Kejadian (25 Nov 2026):** untuk melanjutkan testing, langganan **PT Nurdiansyah** dan **PT Yubi Techno Craft** diperpanjang s/d **31 Des 2026** lewat endpoint ini (akun platform admin), sehingga statusnya kini `active` (tanpa invoice / tagihan; tercatat di audit log platform).
- **Usulan:** endpoint / opsi *extend trial* (mis. `trial_ends_at` baru) yang mempertahankan status `trialing`.
- **Keputusan:** (26 Nov 2026) **belum diputuskan.** Opsi yang diusulkan: notifikasi H-7/H-1, absen tetap jalan selama grace, endpoint *extend trial*, plan demo tanpa kedaluwarsa.
- **Catatan BE:** —

### PLAT-3
**Perilaku berubah: bahasa pesan dan status 24 error code** · P2 · `Done` (BE) — mobile perlu menyesuaikan

- **Bahasa (29–30 Nov 2026):** pesan error dan label inbox approval mengikuti header `Accept-Language` (`id` / `en`, tag seperti `id-ID` diterima). **Tanpa header = Inggris.** Bahasa notifikasi tetap dari `locale` device.
- **Status (30 Nov 2026, API `fd6782c`):** 24 error code yang dulu dibalas `500` kini punya status yang benar:

| Status | Error code |
|---|---|
| 400 | `INVALID_INVITATION` |
| 401 | `INVALID_SELECTION_TOKEN` |
| 403 | `MEMBERSHIP_INACTIVE`, `NO_ACTIVE_MEMBERSHIP` |
| 404 | `AUTH_USER_NOT_FOUND`, `AUTH_MEMBER_NOT_FOUND`, `REGION_NOT_FOUND`, `SCHEDULE_GROUP_NOT_FOUND` |
| 409 | `EMAIL_NOT_AVAILABLE`, `MEMBER_ALREADY_EXISTS`, `SHARED_ACCOUNT`, `WORK_POLICY_ALREADY_CLOSED`, `MUTATION_REQUEST_NOT_REVISABLE`, `INVALID_IMPORT_JOB` |
| 422 | `INVALID_ASSIGNMENT_ARGUMENT`, `INVALID_CAREER_PATH_TYPE`, `INVALID_CAREER_PLACEMENT`, `INVALID_TAX_IDENTITY`, `INVALID_WORK_POLICY_ARGUMENT`, `COMPENSATION_CHANGE_UNAVAILABLE`, `INVALID_IMPORT_FILE`, `INVALID_SCHEDULE_GROUP_ARGUMENT`, `MISSING_BIRTH_DATE` |
| 503 | `FILE_STORAGE_NOT_CONFIGURED` |

- **Yang perlu dikerjakan di app:**
  - [ ] Kirim `Accept-Language` sesuai bahasa app di setiap request.
  - [ ] Pakai `error.code` untuk logika, jangan mencocokkan `error.message`.
  - [ ] Di inbox approval cocokkan `document_type`, bukan label.
  - [ ] `401 INVALID_SELECTION_TOKEN` (pilih tenant) → kembali ke login, jangan memicu refresh token.
  - [ ] Cek logika retry yang bergantung pada `500`.
- **Mobile (30 Nov 2026, hr_app `364b2e3`):** `Accept-Language` sudah dikirim di setiap request (`id-ID` / `en-US` sesuai bahasa app); logika memakai `error.code`; inbox approval dicocokkan lewat `document_type`; `401` dari `/auth/select-tenant` kini kembali ke login tanpa refresh token; tidak ada retry yang bergantung pada `500`.
