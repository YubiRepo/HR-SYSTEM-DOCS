# 01 · Skenario Demo Core HR (Ringkas)

Panduan demo **±10 menit** untuk menunjukkan alur inti HR System kepada audiens
yang tidak mau menunggu proses setting. Semua master data dan konfigurasi
disiapkan **sebelum presentasi** (Bagian A). Saat presentasi (Bagian B), yang
ditunjukkan hanya alur inti:

> **HR Admin mendaftarkan karyawan → karyawan absen, cuti, dan lembur dari
> ESS → HR Admin menyetujui → HR Admin menjalankan & menyetujui payroll run →
> karyawan menerima payslip.**

Label UI dikutip persis sesuai tampilan aplikasi berbahasa Inggris.

---

## Gambaran Singkat

| Tahap | Kapan | Durasi |
|---|---|---|
| A. Persiapan lingkungan, konfigurasi & data | H-1 / sebelum audiens datang | ±30 menit |
| A7. Gladi bersih (sangat disarankan) | H-1 | ±10 menit |
| B. Demo inti (6 langkah) | Saat presentasi | ±10 menit |

**Dua jendela browser, dua peran:**

| Jendela | Akun | Peran di demo |
|---|---|---|
| Browser normal | **HR Admin** | Mendaftarkan karyawan, menyetujui cuti & lembur, membuat **dan** menyetujui payroll run |
| Incognito / HP | **Karyawan** (akun dibuat saat B1) | Absen, mengajukan cuti & lembur, melihat payslip lewat **ESS** |

---

## A. Persiapan Sebelum Presentasi

### A1. Lingkungan (`.env` API)

| Variabel | Nilai | Alasan |
|---|---|---|
| `APP_ENV` | `development` | Memunculkan panel **Manual date & time (testing)** di **ESS → My Attendance**, sehingga karyawan bisa absen pada tanggal/jam yang ditentukan (tanpa menunggu jam kerja sungguhan) |
| `PAYROLL_ALLOW_SELF_APPROVAL` | `true` | Secara default pembuat payroll run **tidak boleh** menyetujuinya sendiri (*maker-checker*). Variabel ini membuka pengecualian tersebut agar HR Admin bisa membuat sekaligus menyetujui run |

Restart API setelah mengubah `.env`. Pastikan juga plan tenant menyertakan
fitur `attendance.overtime` (menu lembur hanya tampil bila fitur ini aktif).

> **Penting:** Kedua pengaturan di atas hanya untuk lingkungan demo/testing —
> jangan dipakai di produksi.

### A2. Tenant & akun HR Admin

1. Buat tenant demo baru (data bersih). Saat tenant diprovisi, master data
   bawaan berikut **sudah otomatis dibuat** — tidak perlu disetting lagi:

   | Modul | Data bawaan yang dipakai demo |
   |---|---|
   | Core HR | Org unit *Head Office*; posisi *Staff*, *Supervisor*, *Manager* |
   | Attendance | Shift **Regular** 08:00–17:00 (istirahat 1 jam, toleransi telat 15 menit); Working Pattern **Regular (Mon–Fri)** (Fixed) yang terhubung ke Overtime Rule **STANDARD** (PP 35/2021); aturan absensi default tanpa geofence |
   | Leave | 8 jenis cuti, termasuk **Cuti Duka Cita** (2 hari, tanpa dokumen, tanpa syarat masa kerja) |
   | Payroll | Tarif BPJS, PTKP, TER PPh 21, komponen **BASIC_SALARY**, struktur gaji **Standard Monthly**, jadwal payroll **MONTHLY** (periode tgl 25–24, cutoff absensi tgl 20) |
   | Approval | Kebijakan default 1 langkah untuk cuti, lembur, koreksi absen, dan payroll run: *direct manager*, bila tidak ada → **siapa pun yang punya izin approve, kecuali pengaju** |

2. Pastikan akun **HR Admin** punya role tenant-wide dengan izin tulis &
   approve untuk karyawan, absensi, cuti, lembur, dan payroll.

> **Penting:** Akun HR Admin **jangan** terhubung ke karyawan yang akan
> didemokan. Sistem menolak approval oleh pengaju maupun oleh karyawan yang
> bersangkutan. Karena cuti dan lembur diajukan oleh karyawan dari ESS, HR
> Admin otomatis berhak menyetujuinya — **tidak perlu setting tambahan untuk
> cuti dan lembur**.

### A3. Arahkan approval payroll run ke HR Admin (wajib)

Kebijakan default payroll run memakai langkah "siapa pun yang punya izin
approve, **kecuali pengaju**". Karena HR Admin sendiri yang men-submit run,
langkah ini harus diarahkan langsung ke HR Admin:

1. **HR Setting → Approval Policies** → pilih dokumen **Payroll run**.
2. Buka kebijakan **All — default policy** → **Edit policy**.
3. Pada langkah approval, ubah approver menjadi **Specific user** → pilih akun
   **HR Admin**.
4. Simpan.

> Kombinasi **Specific user = HR Admin** + `PAYROLL_ALLOW_SELF_APPROVAL=true`
> membuat tombol **Approve** muncul untuk HR Admin pada run buatannya sendiri.

### A4. Generate periode payroll (wajib)

Jadwal **MONTHLY** bawaan belum punya periode.

1. **HR Setting → Payroll Schedules** → buka jadwal **MONTHLY**.
2. Klik **Generate Periods**, isi tahun berjalan → **Generate**.
3. Buka **Payroll → Payroll Periods** dan **catat periode yang akan dipakai
   demo** beserta *attendance cutoff window*-nya (± tgl 21 bulan lalu s/d tgl
   20 bulan ini).

> **Penting:** Semua tanggal absen, cuti, dan lembur di demo **harus berada di
> dalam attendance window periode tersebut** dan jatuh di hari kerja
> (Senin–Jumat).

### A5. Siapkan "kartu contekan" data demo

Tulis di catatan agar tidak berpikir saat demo. Contoh (sesuaikan dengan window
periode di A4):

| Data | Contoh nilai |
|---|---|
| Nama / email / NIK | Rina Lestari · `rina.lestari@demo.co.id` · `3174015203950001` |
| Org Unit / Position | Head Office / Staff |
| Hire Date | **tanggal awal attendance window** (mis. 2026-11-21) |
| Schedule Type / Pattern | Fixed / Regular (Mon–Fri) |
| Starting Status | Active |
| Gaji pokok / PTKP | Rp 8.000.000 · TK/0 |
| Hari absen normal (Hari 1) | Senin 2026-11-23 · Clock In 07:55 · Clock Out 17:05 |
| Hari cuti | 2026-11-25 s/d 2026-11-26 · Cuti Duka Cita |
| Hari lembur (Hari 3) | Jumat 2026-11-27 · Clock In 07:58 · lembur 17:00–19:00 · Clock Out **19:00** |

Siapkan juga **karyawan cadangan (Plan B)**: satu karyawan lengkap (pattern,
kompensasi, profil pajak, akun login) dengan data mirip di atas. Bila ada
kendala saat demo, lanjutkan langkah B2–B6 dengan karyawan ini.

### A6. Checklist sebelum audiens masuk

- [ ] Jendela 1 login **HR Admin**, terbuka di **Employees → Employees Info**.
- [ ] Jendela 2 (incognito/HP) terbuka di halaman login, siap untuk akun karyawan.
- [ ] Approval policy **Payroll run** → **Specific user = HR Admin** (A3).
- [ ] Periode payroll demo sudah ada; tanggal di kartu contekan masuk window-nya.
- [ ] Tidak ada payroll run lain di periode yang sama.

### A7. Gladi bersih (disarankan)

Jalankan Bagian B sekali penuh dengan karyawan dummy, pastikan payslip terbit
dan terlihat di ESS, lalu **hapus/batalkan run gladi** (atau pakai tenant
terpisah) agar run demo sungguhan tidak bentrok.

---

## B. Alur Demo Saat Presentasi

### B1. HR Admin mendaftarkan karyawan (±2 menit) — Jendela HR Admin

1. **Employees → Employees Info** → klik **Add Employee**.
2. Isi **Full Name**, **Work Email**, **NIK**.
3. Pilih **Org Unit** `Head Office`, **Position** `Staff`, isi **Hire Date**
   sesuai kartu contekan.
4. **Schedule Type** `Fixed` → **Pattern** `Regular (Mon–Fri)`.
   *(Narasi: "jadwal kerja langsung melekat, karyawan siap absen".)*
5. **Starting Status** `Active`. Biarkan **Create a login account** menyala.
6. Klik **Save Employee** → **salin password sementara** → **Close**.

Lanjut set gaji (bagian dari onboarding):

7. **Payroll → Compensations** → baris karyawan baru → **New version**.
8. **Structure:** Salary Structure `Standard Monthly`, Payroll Schedule
   `MONTHLY` → **Amounts:** isi `BASIC_SALARY` → **Effective Date & Review:**
   Effective From = Hire Date, biarkan **Activate now** tercentang →
   **Save & activate**.
9. Sub-tab **Tax & BPJS** → pilih status PTKP → **Save Tax Profile**.

> **Penting:** Tanpa kompensasi aktif karyawan tidak ikut payroll; tanpa profil
> pajak payslip-nya error (*employee has no tax profile*).

### B2. Karyawan absen dari ESS (±1,5 menit) — Jendela Karyawan

1. Login dengan **Work Email** + password sementara dari B1 (ganti password
   bila diminta).
2. Buka **My Attendance**.
3. Centang **Manual date & time (testing)** → atur tanggal **Hari 1**, jam
   `07:55` → klik **Clock In**.
4. Ubah jam ke `17:05` → klik **Clock Out**.

*(Narasi: "di produksi karyawan cukup tap dari HP — lokasi diverifikasi
geofence — atau absen di mesin; panel tanggal/jam ini hanya untuk demo".)*

**Jendela HR Admin:** buka **Attendance → Daily Records** → tunjukkan record
Hari 1 masuk otomatis (status hadir, jam kerja).

### B3. Karyawan mengajukan cuti, HR Admin menyetujui (±1,5 menit)

**Jendela Karyawan:**

1. **My Leave** → **New Leave Request**.
2. **Leave Type** `Cuti Duka Cita`, **Start Date**/**End Date** sesuai kartu
   contekan, isi **Reason for Leave** → tunjukkan saldo & jumlah hari kerja →
   **Submit Request**.

**Jendela HR Admin:**

3. **Leave → Leave Request** → refresh → buka pengajuan → (opsional) isi
   **Approver / Reviewer Note** → **Approve**.

**Jendela Karyawan:** refresh **My Leave** → status berubah menjadi
*Approved*.

> **Tip:** Jangan pakai **Cuti Tahunan** untuk karyawan baru — butuh masa
> kerja 12 bulan.

### B4. Karyawan lembur, HR Admin menyetujui (±2 menit)

**Jendela Karyawan:**

1. **My Attendance** → **Manual date & time (testing)** tanggal **Hari 3**,
   jam `07:58` → **Clock In**.
2. **My Overtime** → **Request Overtime** → **Overtime date** = Hari 3,
   **Start** `17:00`, **End** `19:00`, isi alasan & **Task** → **Submit
   Overtime**.

**Jendela HR Admin:**

3. **Attendance → Overtime Request** → menu baris pengajuan → **Approve
   Overtime**.

**Jendela Karyawan:**

4. **My Attendance** → jam `19:00` (tanggal tetap Hari 3) → **Clock Out**.

**Jendela HR Admin:** **Attendance → Daily Records** → record Hari 3
menampilkan lembur 2 jam.

> **Penting:** Urutannya **lembur disetujui dulu, baru Clock Out**, dan jam
> Clock Out **tepat** di jam selesai lembur (`19:00`). Bila Clock Out melewati
> jam yang disetujui, atau lembur terjadi tanpa pengajuan, lembur berstatus
> *pending review* dan **payslip karyawan terblokir** sampai ditinjau
> (Daily Records → **View Overtime** → **Save Review**).

### B5. HR Admin menjalankan & menyetujui payroll (±2 menit) — Jendela HR Admin

1. **Payroll → Payroll Runs** → **New Run** → tipe *Regular*, jadwal
   `MONTHLY`, periode demo → **Create & Calculate**.
2. Tunjukkan hasil hitung (gaji pokok, lembur, BPJS, PPh 21, take home pay).
   *(Narasi: "absensi, cuti, dan lembur dari ESS tadi otomatis terbaca payroll
   — tanpa rekap manual".)*
3. **Submit for Review** → **Approve**.
4. (Opsional, bila waktu ada) **Mark Paid Manually** → **Close Run**.

### B6. Karyawan menerima payslip (±1 menit)

**Jendela HR Admin:** **Payroll → Payslips** → pilih run → baris karyawan →
**View Payslip**.

**Jendela Karyawan:** **My Payslips** → payslip periode demo muncul (setelah
run *approved*) → tunjukkan rincian → **Download PDF**.

---

## Troubleshooting Cepat Saat Demo

| Gejala | Penyebab | Solusi cepat |
|---|---|---|
| Panel **Manual date & time (testing)** tidak muncul di ESS | API bukan `APP_ENV=development` | Lanjut dengan karyawan Plan B yang absennya sudah disiapkan |
| Clock In ditolak *no shift scheduled* | Karyawan tanpa Working Pattern atau tanggal jatuh di akhir pekan | Pilih hari kerja; bila pattern kosong, pakai karyawan Plan B |
| Clock In ditolak di luar jendela clock-in | Jam simulasi terlalu jauh dari jam shift | Pakai jam dekat 08:00 (mis. 07:55) |
| Clock In ditolak *on approved full-day leave* | Tanggal absen bentrok dengan tanggal cuti | Pakai tanggal lain sesuai kartu contekan |
| Tombol **Approve** cuti/lembur tidak muncul | Akun HR Admin terhubung ke karyawan yang bersangkutan / tidak punya izin approve | Periksa akun HR Admin (A2) |
| Tombol **Approve** payroll run tidak muncul | Policy Payroll run belum **Specific user = HR Admin** atau `PAYROLL_ALLOW_SELF_APPROVAL` bukan `true` | Lihat A1 & A3 |
| Karyawan tidak muncul di payroll run | Kompensasi masih draft / Effective From setelah akhir periode | Aktifkan kompensasi, lalu **Recalculate** |
| Payslip error *no tax profile* | Profil pajak belum disimpan | **Save Tax Profile**, lalu **Recalculate** |
| Payslip terblokir karena lembur | Lembur *pending review* | Daily Records → **View Overtime** → **Save Review**, lalu **Recalculate with fresh attendance data** |
| Absen/cuti/lembur tidak terbaca payroll | Tanggal di luar attendance window periode | Pilih tanggal di dalam window (lihat A4) |
| Payslip belum ada di **My Payslips** | Run belum *approved* | Selesaikan **Approve** di B5 |

---

## Sumber

| Jenis | Path |
|---|---|
| Halaman | `HR-SYSTEM-BACKOFFICE/app/pages/tenants/employee/create.vue` |
| Halaman | `HR-SYSTEM-BACKOFFICE/app/pages/ess/attendance.vue`, `ess/leave.vue`, `ess/overtime.vue`, `ess/payslip.vue` |
| Halaman | `HR-SYSTEM-BACKOFFICE/app/pages/tenants/attendance/records.vue`, `attendance/overtime-request.vue`, `app/components/attendance/OvertimeRequestList.vue` |
| Halaman | `HR-SYSTEM-BACKOFFICE/app/pages/tenants/leave/requests.vue` |
| Halaman | `HR-SYSTEM-BACKOFFICE/app/pages/tenants/hr-setting/approval-policies.vue`, `hr-setting/payroll-schedules/[id].vue` |
| Halaman | `HR-SYSTEM-BACKOFFICE/app/pages/tenants/payroll/compensations/**`, `payroll/runs/**`, `payroll/payslips.vue` |
| Composable | `HR-SYSTEM-BACKOFFICE/app/composables/useAppEnv.ts` |
| Seed default | `HR-SYSTEM-API/internal/modules/{core-hr,attendance,leave,payroll}/seed_*.go` |
| Approval | `HR-SYSTEM-API/internal/modules/approval/application/engine/access.go`, `engine.go`, `domain/entity/request.go` |
| Payroll | `HR-SYSTEM-API/internal/modules/payroll/application/payrollrun/command/approve_run.go`, `interfaces/http/payrollrun/handler.go` |
| Config | `HR-SYSTEM-API/internal/shared/config/config.go` (`PAYROLL_ALLOW_SELF_APPROVAL`) |
