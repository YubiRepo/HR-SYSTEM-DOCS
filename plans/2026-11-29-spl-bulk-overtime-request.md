<!-- 📁 plans/2026-11-29-spl-bulk-overtime-request.md -->
# Perubahan: Overtime Order dihapus, SPL menjadi bulk Overtime Request

| | |
|---|---|
| **Status** | **Kode & dokumen selesai** (2026-11-29). Belum: commit, jalankan migrasi `20261129000001_overtime_batches`, uji manual di browser, penyesuaian mobile ([ATT-11](../modules/mobile/issues/attendance.md#att-11)), rilis. |
| **Tanggal** | 2026-11-29 |
| **Pemicu** | Overtime Order dan Overtime Request sama-sama menghasilkan otorisasi lembur per karyawan per tanggal, tetapi punya entitas, klaim, dan sumber transaksi sendiri. |
| **Sifat** | **Breaking** untuk API dan mobile. Data Overtime Order lama **dihapus**, tidak dimigrasikan. |
| **Repo terdampak** | HR-SYSTEM-API, HR-SYSTEM-BACKOFFICE, HR-SYSTEM-DOCS. Aplikasi mobile perlu menyesuaikan. |
| **Spesifikasi** | [13-overtime-management §5](../modules/attendance/13-overtime-management.md) |

## 1. Ringkasan

SPL sekarang adalah **header** (`overtime_batches`) di atas Overtime Request: tiap karyawan di SPL mendapat satu request miliknya sendiri, langsung `approved`. Request yang diajukan sendiri tidak punya header dan alurnya tidak berubah.

## 2. Keputusan

| Topik | Keputusan |
|---|---|
| Approval | Request dari SPL langsung approved, tanpa approval berjenjang |
| Draft | Tidak ada. Submit = terbit; header tidak bisa diedit |
| Nomor & PDF | Hanya SPL. Nomor `SPL/YYYY/MM/NNNN` melanjutkan urutan lama |
| Status SPL | Diturunkan dari request: `issued` selama ada yang approved, selain itu `cancelled` |
| Data lama | Dibuang |
| Key notifikasi | `overtime_order.issued` / `.cancelled` dipertahankan agar preferensi dan riwayat tetap valid |

## 3. Perubahan perilaku

| | Sebelum | Sesudah |
|---|---|---|
| Terbitkan SPL | Draft (`write`), lalu issue (`approve`) | Langsung terbit (`approve`) |
| Penerbit ada di daftar | Boleh | Ditolak `OVERTIME_SELF_APPROVAL` |
| Batalkan satu karyawan | Cancel baris SPL | Cancel request (`approve` untuk request SPL) |
| Karyawan membatalkan lembur dari SPL | Tidak ada endpoint-nya | Ditolak `OVERTIME_REQUEST_NOT_CANCELLABLE` |
| Clock-in day off / hari libur | Request approved atau baris SPL | Request approved (sendiri atau dari SPL) |
| Sumber transaksi lembur | `request` / `order` / `quota` | `request` / `quota` |

Tidak berubah: satu otorisasi per karyawan per tanggal, aturan bayar, mesin absen, dan input manual HR.

## 4. Perubahan API

| Lama | Baru |
|---|---|
| `GET/POST /attendance/overtime-orders`, `GET /{id}` | `GET/POST /attendance/overtime-batches`, `GET /{id}` |
| `PUT`, `DELETE`, `POST /{id}/issue` | Dihapus |
| `POST /{id}/cancel`, `GET /{id}/pdf` | Sama, di bawah `/attendance/overtime-batches` |
| `POST /{id}/lines/{lineId}/cancel` | `POST /attendance/overtime/{requestId}/cancel` `{note?}` |
| `GET /attendance/me/overtime-orders` | Dihapus; SPL tampil di `GET /attendance/me/overtime` |
| `GET /attendance/me/overtime-orders/{id}/pdf` | `GET /attendance/me/overtime-batches/{id}/pdf` |

- Overtime request: field baru `batch` (null = diajukan sendiri) dan `cancel_note`; filter daftar `source=batch|single` dan `batch_id`.
- `overtime_access.source` di `/me/today` selalu `request`; `label` tetap nomor SPL bila dari SPL.
- Transaksi: `overtime_order_id` dan `overtime_order_line_id` dihapus.
- Notifikasi SPL: `ref_type` `overtime_request`, `ref_id` id request karyawan.
- Error code: `OVERTIME_BATCH_NOT_FOUND`, `INVALID_OVERTIME_BATCH_ARGUMENT`, `OVERTIME_BATCH_NOT_CANCELLABLE`, `OVERTIME_BATCH_CONFLICT` menggantikan `OVERTIME_ORDER_*` dan `INVALID_OVERTIME_ORDER_ARGUMENT`.

## 5. Perubahan database

Migrasi `20261129000001_overtime_batches`:
- tabel baru `overtime_batches`; kolom baru `overtime_requests.batch_id` dan `cancel_note`;
- klaim bersumber `order` dihapus; `approval_source = 'order'` pada transaksi dikosongkan;
- kolom `overtime_order_id` dan `overtime_order_line_id` di `overtime_transactions` dihapus;
- tabel `overtime_orders` dan `overtime_order_lines` dihapus. `document_sequences` dipertahankan.

## 6. Perubahan backoffice

- Menu **Overtime Order** dihapus. **Overtime Request** punya tab *Requests* dan *Overtime Orders (SPL)*; URL lama `/tenants/attendance/overtime-orders` dialihkan ke tab SPL.
- Daftar request: kolom dan filter *Source*.
- **My Overtime** (ESS): satu daftar. Item SPL menampilkan nomor SPL dan tombol unduh, tanpa tombol batal.
- **Overtime Transactions**: sumber *Order* dan tautannya dihapus.

## 7. Verifikasi

| Pemeriksaan | Hasil |
|---|---|
| API: vet dan seluruh test | Lulus, termasuk test baru untuk konflik, pembatalan, dan izin per cabang |
| Migrasi up → down → up | Berhasil di Postgres in-memory; belum dijalankan di database sungguhan |
| Backoffice: typecheck dan lint | Tidak ada error baru (typecheck tetap 115 error bawaan) |
| Uji manual UI dan end-to-end | **Belum** |

## 8. Langkah rilis

- [ ] Mobile selesai menyesuaikan (ATT-11). Tidak ada endpoint kompatibilitas: tab SPL di app lama mendapat `404`.
- [ ] Pastikan tidak ada transaksi dari Overtime Order. Bila ada, lemburnya menjadi *unauthorized* saat diproses ulang:
  ```sql
  SELECT tenant_id, count(*) FROM overtime_transactions
  WHERE approval_source = 'order' GROUP BY 1;
  ```
- [ ] Backup database. Migrasi down mengembalikan skema, **bukan** datanya.
- [ ] Jalankan migrasi bersamaan dengan deploy API dan backoffice. API baru gagal tanpa tabel baru; API lama gagal setelah tabel lama dihapus.
- [ ] Uji: terbitkan SPL untuk 2 karyawan → cek ESS dan PDF → clock-in di day off → batalkan satu karyawan.
