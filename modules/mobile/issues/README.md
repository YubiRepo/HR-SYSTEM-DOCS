<!-- 📁 modules/mobile/issues/README.md -->
# Issues Backend dari Mobile

Kekurangan / ketidaksesuaian API yang ditemukan saat integrasi aplikasi mobile, dipisah per modul.

> **Untuk tim backend:** setelah issue dikerjakan, ubah kolom **Status** dan isi **Catatan BE** (endpoint / PR / keputusan). Mobile akan menyesuaikan setelah status `Done`.

**Status:** `Open` belum dikerjakan · `Perlu dicek` belum pasti bug atau memang desain · `Perlu keputusan` butuh keputusan produk · `In progress` · `Done` · `Won't fix`

**Prioritas:** `P1` memblokir fitur mobile · `P2` fitur jalan tapi kurang / ada workaround · `P3` perbaikan kecil

| Modul | Jumlah | Issue |
|---|---|---|
| [Attendance](./attendance.md) | 12 | ATT-1 … ATT-12 |
| [Leave](./leave.md) | 2 | LEAVE-1 … LEAVE-2 |
| [Core HR](./core-hr.md) | 5 | CORE-1 … CORE-5 |
| [Auth](./auth.md) | 3 | AUTH-1 … AUTH-3 |
| [Approval](./approval.md) | 4 | APR-1 … APR-4 |
| [Payroll](./payroll.md) | 2 | PAY-1 … PAY-2 |
| [Platform](./platform.md) | 3 | PLAT-1 … PLAT-3 |
| [Notification](./notification.md) | 4 | NOTIF-1 … NOTIF-4 |

> **Urutan pengerjaan bertahap:** lihat [Plan Pengerjaan](./plan.md).

> Cakupan: hanya endpoint yang ada di dokumentasi API. Fitur app yang memakai endpoint di luar dokumentasi diperbaiki di sisi app, bukan dicatat sebagai issue backend.
