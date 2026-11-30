<!-- 📁 modules/mobile/issues/leave.md -->
# Issues Backend — Leave

Perubahan modul **Leave** dari backend yang perlu disesuaikan aplikasi mobile. Kontrak terbaru: [api/leave.md](../api/leave.md). Keterangan status & prioritas: [Issues Backend](./README.md).

| ID | Judul | Prioritas | Status |
|---|---|---|---|
| [LEAVE-1](#leave-1) | **Perilaku berubah:** saldo per periode, hari kerja sebenarnya, dan hutang cuti | P1 | `Done` (BE) — mobile perlu menyesuaikan |
| [LEAVE-2](#leave-2) | **Perilaku berubah:** cuti approved bisa dibatalkan HR dan `days` bisa dihitung ulang | P2 | `Done` (BE) — mobile perlu menyesuaikan |

---

### LEAVE-1
**Perilaku berubah: saldo per periode, hari kerja sebenarnya, dan hutang cuti** · P1 · `Done` (BE) — mobile perlu menyesuaikan

- **Dari backend (29 Nov 2026, API `4e9426e` dan `e82ed47`):** tidak ada path `/leave/me/*` yang dihapus atau berganti, dan body pengajuan tetap. Yang berubah isi dan arti responsnya.

| Bagian | Dulu | Sekarang |
|---|---|---|
| `GET /leave/me/balance` tanpa `period` | Semua periode, termasuk yang sudah ditutup | Hanya periode terbuka; satu jenis bisa lebih dari satu baris |
| `period` | Tahun (`2026`) | `2026`, `annv:YYYY-MM-DD`, atau `stub:YYYY` |
| `balance` | Tidak negatif dalam pemakaian normal | Bisa negatif (hutang cuti) |
| Hari cuti | Senin–Jumat | Jadwal kerja dan hari libur karyawan |
| Batas pengajuan | Saldo | Saldo ditambah batas pinjam (`max_days` di preview) |
| Masa kerja minimum | Selalu menolak | Bisa dilewati bila jenis cuti mengizinkan pinjam sebelum masa kerja terpenuhi |
| `approval_flow_id` di `GET /leave/me/types` | Ada | Dihapus |

- **Baru:** `GET /leave/me/today`; query `date_to` dan `half_day` di preview; field saldo dan preview di [api/leave.md §2](../api/leave.md).
- **Error baru:** `409 LEAVE_PERIOD_CLOSED`. `NOT_ELIGIBLE` kini juga untuk cuti yang melewati tanggal keluar, dan `INVALID_LEAVE_REQUEST_ARGUMENT` juga untuk rentang yang seluruhnya libur.
- **Yang perlu dikerjakan di app:**
  - [ ] Pakai `type_id` + `period` sebagai key baris saldo; jangan mem-parse `period` sebagai tahun.
  - [ ] Tampilkan saldo negatif apa adanya, jangan dijadikan 0.
  - [ ] Ambil jumlah hari dari preview (`date`, `date_to`, `half_day`); hapus hitungan hari di app.
  - [ ] Beri label "perkiraan" bila `request_days_estimated: true`.
  - [ ] Validasi kuota dengan `request_days_in_period` ≤ `max_days`, bukan `balance`. Jenis tanpa kuota tidak punya field ini.
  - [ ] Bila `advance_available` > 0, tampilkan bahwa sebagian hari berupa pinjaman.
  - [ ] Pakai `eligible`, bukan `min_tenure_months`, untuk mengizinkan pengajuan.
  - [ ] Pakai `GET /leave/me/today` untuk tanggal hari ini.
  - [ ] Buang `approval_flow_id` dari model jenis cuti.
  - [ ] Tangani `409 LEAVE_PERIOD_CLOSED`.
- **Mobile (30 Nov 2026, hr_app `34b581b`):** semua checklist dikerjakan — key saldo `type_id` + `period` (label tidak di-parse sebagai tahun), saldo negatif tampil sebagai hutang cuti, sisa periode lalu + batas tanggalnya; jumlah hari, kecukupan (`request_days_in_period` ≤ `max_days`), pinjaman, perkiraan, dan `eligible` diambil dari preview (`date`, `date_to`, `half_day`); hitungan Senin–Jumat & cek masa kerja di app dihapus; `GET /leave/me/today`; `approval_flow_id` tidak dipakai; `LEAVE_PERIOD_CLOSED` ditangani. **Siap dirilis bersama API.**

### LEAVE-2
**Perilaku berubah: cuti approved bisa dibatalkan HR dan `days` bisa dihitung ulang** · P2 · `Done` (BE) — mobile perlu menyesuaikan

- **Dari backend (29 Nov 2026, API `e82ed47`):**
  - HR bisa membatalkan cuti `approved` dengan alasan. Status menjadi `cancelled`, alasannya di `cancel_note`. Karyawan tetap hanya bisa membatalkan yang `pending`.
  - Cuti yang diajukan sebelum jadwal rotasi dibuat bertanda `days_estimated: true`. Server menghitung ulang `days` setelah jadwalnya ada. Bila gagal, `days_review` terisi dan HR yang memutuskan.
- **Field baru di ajuan:** `advance_days`, `days_estimated`, `days_review`, `cancel_note`, `paid`.
- **Notifikasi (in-app & push), `ref_type` `leave_request`:**

| Event key | Penerima | Aksi app |
|---|---|---|
| `leave.days_recounted` | Pengaju dan HR (`leave:config`) | Pengaju: buka detail ajuan. Penerima yang bukan pemilik ajuan: cukup inbox |
| `leave.days_review` | HR (`leave:config`) | Cukup inbox, tindak lanjut di web |
| `leave.cancelled_by_hr` (sudah ada) | Pengaju | Kini juga untuk cuti yang sudah approved; buka detail ajuan |

- **Yang perlu dikerjakan di app:**
  - [ ] Tangani `approved` → `cancelled` dan tampilkan `cancel_note`.
  - [ ] Jangan menyimpan `days` permanen di cache; muat ulang setelah `leave.days_recounted`.
  - [ ] Tampilkan `advance_days` dan tanda perkiraan di detail ajuan.
  - [ ] Tambahkan routing kedua notifikasi baru.
- **Mobile (30 Nov 2026, hr_app `34b581b`):** detail ajuan menampilkan `cancel_note` ("Dibatalkan HR", juga setelah approved), tanda perkiraan, `advance_days`, tidak dibayar, dan `days_review`; data ajuan selalu dimuat ulang dari server; `leave.days_recounted` / `leave.cancelled_by_hr` membuka detail, `leave.days_review` cukup inbox.
