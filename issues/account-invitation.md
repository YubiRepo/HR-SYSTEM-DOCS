<!-- 📁 issues/account-invitation.md -->
# Issues — Akun & Undangan

Celah pada alur tambah user, tambah/import employee, dan provisioning tenant setelah email aktivasi ditambahkan (API `bf23949`, Backoffice `e1d8627`). Kontrak terkait: [API auth](../modules/auth/03-api-contract.md). Arti status dan prioritas: [Issues](./README.md).

> **Dicatat 2026-12-01** dari pembacaan kode; belum direproduksi di lingkungan berjalan. Path kode relatif ke repo API kecuali disebut lain.

| ID | Judul | Prioritas | Status |
|---|---|---|---|
| [INV-1](#inv-1) | Undangan lintas tenant bisa diterima tanpa email terverifikasi | P1 | `Perlu keputusan` |
| [INV-2](#inv-2) | Kirim undangan employee tidak memeriksa cabang | P1 | `Open` |
| [INV-3](#inv-3) | Password sementara tidak wajib diganti | P2 | `Open` |
| [INV-4](#inv-4) | Ganti email tidak mereset status terverifikasi | P1 | `Open` |
| [INV-5](#inv-5) | Admin dari provisioning dianggap terverifikasi tanpa bukti | P1 | `Open` |
| [INV-6](#inv-6) | Provisioning dengan email akun platform membuat tenant tanpa admin | P2 | `Open` |
| [INV-7](#inv-7) | Gagal membuat akun saat tambah atau import employee tidak terlihat | P2 | `Open` |
| [INV-8](#inv-8) | Akun anggota tenant tidak otomatis terhubung ke employee | P2 | `Open` |
| [INV-9](#inv-9) | Import yang diulang worker kehilangan daftar employee yang sudah dibuat | P2 | `Open` |
| [INV-10](#inv-10) | Tombol "Kirim Undangan" hilang jika sebagian email gagal | P3 | `Open` |
| [INV-11](#inv-11) | Jumlah akun di hasil import memakai jumlah employee | P3 | `Open` |
| [INV-12](#inv-12) | Provisioning menyebut akun lama diundang walau email gagal | P3 | `Open` |

## Urutan pengerjaan yang diusulkan

| Tahap | Issue | Catatan |
|---|---|---|
| 1 | INV-1, INV-2, INV-4, INV-5, INV-6 | INV-1 hanya efektif jika status verifikasi dapat dipercaya (INV-4, INV-5). Perlu backfill akun lama. |
| 2 | INV-7, INV-8, INV-9, INV-11 | Hasil tambah dan import employee. |
| 3 | INV-3, INV-10, INV-12 | INV-3 perlu migration dan perubahan mobile. |

---

### INV-1
**Undangan lintas tenant bisa diterima tanpa email terverifikasi** · P1 · `Perlu keputusan`

- **Area:** API · auth
- **Kondisi saat ini:** Memilih tenant saat login langsung menerima undangan (`enterTenant`), tanpa memeriksa `email_verified`.
- **Dampak:** Admin tenant A membuat akun dengan email orang lain dan mengetahui password sementaranya. Jika tenant B mengundang email itu, admin A dapat masuk ke tenant B sebagai orang tersebut selama password belum diganti.
- **Usulan perbaikan:** Wajibkan email terverifikasi sebelum `Accept`. **Keputusan terbuka:** (a) minta orang tersebut memverifikasi email dulu, atau (b) tolak pembuatan undangan. Usulan: (a), agar admin tenant B tidak terhambat. Akun lama yang otomatis ditandai terverifikasi perlu backfill.
- **Kode:** `internal/modules/auth/application/user/command/session.go` (`enterTenant`)
- **Kriteria selesai:**
  - [ ] Akun belum terverifikasi tidak dapat menerima undangan, lewat login, pilih tenant, maupun pindah tenant.
  - [ ] Setelah verifikasi, undangan dapat diterima.
  - [ ] Tenant yang sudah aktif tetap dapat dimasuki.

### INV-2
**Kirim undangan employee tidak memeriksa cabang** · P1 · `Open`

- **Area:** API · core-hr
- **Kondisi saat ini:** `POST /employees/invitations/send` hanya membatasi cabang jika `employee_ids` kosong. ID yang dikirim langsung hanya dicek tenant-nya.
- **Dampak:** Admin cabang dapat memicu email ke karyawan cabang lain di tenant yang sama.
- **Usulan perbaikan:** Saring `employee_ids` sesuai cabang pemanggil sebelum mengirim.
- **Kode:** `internal/modules/core-hr/interfaces/http/bulk/handler.go` (`SendInvitations`)
- **Kriteria selesai:**
  - [ ] ID di luar cabang pemanggil tidak dikirimi email.
  - [ ] Admin dengan scope tenant tetap dapat mengirim ke semua cabang.

### INV-3
**Password sementara tidak wajib diganti** · P2 · `Open`

- **Area:** API · Backoffice · Mobile
- **Kondisi saat ini:** Tidak ada mekanisme paksa ganti password saat login pertama.
- **Dampak:** Admin yang membuat akun tetap mengetahui password karyawan.
- **Usulan perbaikan:** Tandai akun dengan password sementara dan wajibkan ganti password sebelum fitur lain dapat dipakai. Perlu migration serta perubahan Backoffice dan mobile.
- **Kode:** `internal/modules/auth/application/user/command/login.go`, `register.go`, `admin_reset_password.go`
- **Kriteria selesai:**
  - [ ] Login dengan password sementara hanya membuka proses ganti password.
  - [ ] Password yang dibuat lewat link tidak diminta ganti lagi.

### INV-4
**Ganti email tidak mereset status terverifikasi** · P1 · `Open`

- **Area:** API · auth
- **Kondisi saat ini:** `UpdateIdentifiers` membiarkan `email_verified` apa adanya. Link ke alamat lama sudah dimatikan sejak `bf23949`, tetapi statusnya belum direset.
- **Dampak:** Email baru dianggap terverifikasi tanpa bukti kepemilikan.
- **Usulan perbaikan:** Set `email_verified = false` jika email berubah, dan sediakan kirim ulang verifikasi. Akun `active` tetap dapat login; akun `pending` tetap harus verifikasi.
- **Kode:** `internal/modules/auth/domain/user/entity/user.go` (`UpdateIdentifiers`)
- **Kriteria selesai:**
  - [ ] Setelah email diganti oleh admin atau pemilik akun, statusnya belum terverifikasi.
  - [ ] Email yang sama dengan beda huruf besar/kecil tidak mereset status.
  - [ ] Verifikasi dapat dikirim ke alamat baru.

### INV-5
**Admin dari provisioning dianggap terverifikasi tanpa bukti** · P1 · `Open`

- **Area:** API · auth, platform
- **Kondisi saat ini:** Admin baru dari provisioning platform dibuat dengan `emailVerified` dan tidak menerima email aktivasi.
- **Dampak:** Status verifikasi tidak dapat dipercaya sehingga melemahkan perbaikan INV-1.
- **Usulan perbaikan:** Samakan dengan tambah user: aktif, email belum terverifikasi, dan dikirimi email aktivasi. Pendaftaran mandiri tidak berubah karena emailnya sudah dibuktikan.
- **Kode:** `internal/modules/auth/application/user/command/register.go` (`ExecuteAdmin`)
- **Kriteria selesai:**
  - [ ] Admin baru menerima email aktivasi dan berstatus belum terverifikasi.
  - [ ] Admin tetap dapat login dengan password sementara.

### INV-6
**Provisioning dengan email akun platform membuat tenant tanpa admin** · P2 · `Open`

- **Area:** API · platform
- **Kondisi saat ini:** Penolakan email akun platform baru terjadi saat membuat admin, setelah tenant tersimpan, dan hanya dicatat di log.
- **Dampak:** Tenant terbuat tanpa admin.
- **Usulan perbaikan:** Periksa kelayakan email admin sebelum tenant disimpan.
- **Kode:** `internal/modules/platform/application/tenant/command/provision_tenant.go`
- **Kriteria selesai:**
  - [ ] Email akun platform ditolak dengan error yang jelas.
  - [ ] Tidak ada tenant, cabang, atau subscription yang tersimpan.

### INV-7
**Gagal membuat akun saat tambah atau import employee tidak terlihat** · P2 · `Open`

- **Area:** API · core-hr, Backoffice
- **Kondisi saat ini:** Pembuatan akun bersifat best-effort; kegagalannya hanya dicatat di log.
- **Dampak:** Employee tersimpan tanpa akun dan admin tidak mengetahuinya.
- **Usulan perbaikan:** Kembalikan alasan gagal di respons tambah employee dan tambahkan catatan per baris di hasil import.
- **Kode:** `internal/modules/core-hr/application/employee/command/create_employee.go`, `internal/modules/core-hr/application/bulk/command/import_commands.go`
- **Kriteria selesai:**
  - [ ] Form menampilkan bahwa employee tersimpan tetapi akun gagal dibuat, beserta alasannya.
  - [ ] Hasil import menampilkan alasan per baris.
  - [ ] Employee tetap tersimpan.

### INV-8
**Akun anggota tenant tidak otomatis terhubung ke employee** · P2 · `Open`

- **Area:** API · core-hr, Backoffice
- **Kondisi saat ini:** Jika email sudah menjadi anggota tenant ini, pembuatan akun gagal dengan `MEMBER_ALREADY_EXISTS` dan employee tidak dihubungkan.
- **Dampak:** Employee tanpa akun padahal akunnya sudah ada.
- **Usulan perbaikan:** Tawarkan "hubungkan ke akun yang ada" di form dan laporkan di hasil import.
- **Kode:** `internal/modules/core-hr/application/employee/command/create_employee.go`
- **Kriteria selesai:**
  - [ ] Form menawarkan untuk menghubungkan akun.
  - [ ] Hasil import menyebut baris yang akunnya sudah ada.
  - [ ] Akun yang sudah terhubung ke employee lain tetap ditolak.

### INV-9
**Import yang diulang worker kehilangan daftar employee yang sudah dibuat** · P2 · `Open`

- **Area:** API · core-hr
- **Kondisi saat ini:** `Reset()` mengosongkan `CreatedEmployeeIDs` setiap kali job yang belum selesai dijalankan ulang.
- **Dampak:** Baris yang sudah masuk dianggap duplikat pada proses ulang. Employee tersebut tidak tercatat sebagai hasil import dan tidak ikut dikirimi email.
- **Usulan perbaikan:** Simpan progres per baris dan lanjutkan dari baris terakhir, tanpa mengosongkan daftar yang sudah dibuat.
- **Kode:** `internal/modules/core-hr/application/bulk/command/import_commands.go` (`RunImportJobUseCase`), `internal/modules/core-hr/domain/bulkjob/entity/bulk_operation.go` (`Reset`)
- **Kriteria selesai:**
  - [ ] Proses ulang tidak melaporkan baris yang sudah masuk sebagai duplikat.
  - [ ] Semua employee dari kedua proses ikut dikirimi email.
  - [ ] Employee yang sudah dikirimi email tidak dikirimi lagi.

### INV-10
**Tombol "Kirim Undangan" hilang jika sebagian email gagal** · P3 · `Open`

- **Area:** API · core-hr, Backoffice
- **Kondisi saat ini:** Tombol hanya tampil jika `invitationsSent === 0`.
- **Dampak:** Email yang gagal harus dikirim ulang satu per satu dari detail employee atau halaman Users.
- **Usulan perbaikan:** Simpan status kirim per employee dan sediakan "kirim yang gagal".
- **Kode:** Backoffice `app/pages/tenants/employee/import.vue` (`canSendInvites`)
- **Kriteria selesai:**
  - [ ] Jika sebagian gagal, admin dapat mengirim ulang hanya yang gagal.
  - [ ] Yang sudah terkirim tidak dikirimi lagi.

### INV-11
**Jumlah akun di hasil import memakai jumlah employee** · P3 · `Open`

- **Area:** API · core-hr, Backoffice
- **Kondisi saat ini:** Kartu akun menampilkan `createdCount`, yaitu jumlah employee.
- **Dampak:** Angkanya terlalu besar jika ada akun yang gagal dibuat.
- **Usulan perbaikan:** Hitung akun yang benar-benar dibuat atau diundang dan kembalikan di respons job.
- **Kode:** Backoffice `app/pages/tenants/employee/import.vue`
- **Kriteria selesai:**
  - [ ] Angka akun sama dengan jumlah akun yang dibuat atau diundang.

### INV-12
**Provisioning menyebut akun lama diundang walau email gagal** · P3 · `Open`

- **Area:** API · platform, Backoffice
- **Kondisi saat ini:** Pesan ditentukan dari `admin_existing_account`, bukan hasil kirim email.
- **Dampak:** Admin platform mengira undangan terkirim.
- **Usulan perbaikan:** Teruskan `InvitationSent` ke respons provisioning dan sesuaikan pesannya.
- **Kode:** `internal/modules/platform/application/tenant/command/provision_tenant.go`, Backoffice `app/components/tenants/TenantProvisionModal.vue`
- **Kriteria selesai:**
  - [ ] Jika email gagal atau SMTP belum dikonfigurasi, pesan menyebut email tidak terkirim.
