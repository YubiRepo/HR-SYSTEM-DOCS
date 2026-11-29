<!-- 📁 plans/2026-11-29-overtime-di-daily-records.md -->
# Perubahan: Overtime Transactions dilebur ke Daily Records

| | |
|---|---|
| **Status** | **Kode & dokumen selesai** (2026-11-29). Belum: commit, uji manual di browser, rilis. |
| **Tanggal** | 2026-11-29 |
| **Pemicu** | Halaman Overtime Transactions terlalu teknis, dan HR harus menjalankan Evaluate lalu Process Overtime di dua tempat. |
| **Sifat** | Tidak breaking, **tanpa migrasi**. Bergantung pada [SPL bulk overtime request](./2026-11-29-spl-bulk-overtime-request.md). |
| **Spesifikasi** | [13-overtime-management §6.1](../modules/attendance/13-overtime-management.md) |

## 1. Keputusan

| Topik | Keputusan |
|---|---|
| Cakupan | UI dan proses digabung. Tabel `overtime_transactions` tetap sebagai mesin hitung dan sumber payroll |
| Lembur approved yang tidak dijalankan | Tidak menghasilkan transaksi |
| Waktu hitung | Setiap data harinya berubah, saat Evaluate, dan job harian sebagai pengaman |

## 2. Perubahan perilaku

| | Sebelum | Sesudah |
|---|---|---|
| Menghitung lembur | Evaluate, lalu Process Overtime | Evaluate saja |
| Koreksi, input manual, clock-out | Menunggu job harian (3 hari terakhir) atau Process | Dihitung saat itu juga |
| SPL/request untuk tanggal depan | Langsung membuat transaksi `NOT_REALIZED` | Tidak ada transaksi |
| Evaluasi periode oleh payroll | Hanya kehadiran | Ikut menghitung lembur; kegagalannya menahan calculate |
| Hari terkunci yang sudah di-reversal lalu dikerjakan lagi | Dianggap tidak berubah, tidak terbayar | Dibukukan sebagai adjustment (perbaikan bug) |

Total menit yang dibayar **tidak berubah**, kecuali kasus perbaikan bug di atas.

## 3. Backoffice

- Menu **Overtime Transactions** dan tombol **Process Overtime** dihapus; URL lama dialihkan ke Daily Records beserta filternya.
- **Daily Records**: kolom dan filter Overtime, panel lembur per hari (worked, approved, paid, review). Detail hitungan dilipat.
- **Payroll Rekap**: tautan lembur menuju Daily Records. Adjustment dihitung di tanggal pembukuannya, sehingga totalnya bisa memuat record di luar rentang; panel lembur menampilkan tanggalnya.
- **Overtime Request**: request approved yang lewat tanpa lembur berlabel *Not worked*.

- **ESS My Attendance**: kolom Overtime, hasil lembur hari ini, dan panel detail (read-only). Karyawan melihat kata *Counted*, bukan *Paid*.

## 4. Yang perlu diketahui

- Sweep auto clock-out **sedang dimatikan** di backend. Sesi yang lupa ditutup tetap `incomplete` dan tidak menghasilkan lembur sampai dikoreksi.
- Transaksi `NOT_REALIZED` lama di-*void* saat harinya diproses ulang.

## 5. Verifikasi

| Pemeriksaan | Hasil |
|---|---|
| API: vet dan seluruh test | Lulus, termasuk test baru |
| Status lembur (SQL) | Diuji di Postgres in-memory pada 14 skenario, field dan filter konsisten |
| Backoffice: typecheck dan lint | Tidak ada error baru |
| Uji manual UI dan end-to-end | **Belum** |

## 6. Langkah rilis

- [ ] Catat total Payroll Rekap satu periode sebelum rilis, jalankan Evaluate sesudahnya, lalu bandingkan.
- [ ] Review satu hari `needs_review` dari Daily Records.
- [ ] Approve koreksi jam pulang, pastikan angka lembur berubah.
