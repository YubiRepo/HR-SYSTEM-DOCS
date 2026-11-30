# 12 · Agent Lokal & Kontrak Ingestion

Dokumen ini menetapkan **kontrak netral vendor** antara *attendance agent* yang di-install di jaringan lokal klien dan endpoint ingestion di HR-SYSTEM-API. Melengkapi [08-device-integration.md](08-device-integration.md) (prinsip adapter, push vs pull) dan [10-identity-enrollment.md](10-identity-enrollment.md) (mapping `employee_ref`).

> Menggantikan model pada `plans/2026-09-21-virtual-attendance-machine-device-integration.md` (push langsung dari mesin + tulis record sinkron). Rencana implementasi & progres (apa yang sudah/belum dikerjakan): [plans/2026-10-16-attendance-agent-machine-integration.md](../../plans/2026-10-16-attendance-agent-machine-integration.md).

---

## 1. Alur

```
[Mesin FP] ◀─LAN─ [attendance-agent]                              [HR-SYSTEM-API]
                   adapter vendor → AttendanceEventInput
                   → antrean lokal (SQLite) + checkpoint
                   → kirim batch (retry/backoff) ── X-Agent-Key ──▶ POST /attendance/agent/events/batch
                                                                     → attendance_raw_events (dedup)
                                                                     → proses async → attendance_records (source=machine)
```

- **Agent** hanya tahu vendor + kontrak. Tidak tahu employee_id, shift, atau aturan HR.
- **API** hanya tahu kontrak. Tidak ada format vendor di server.
- **Raw event = sumber kebenaran.** `attendance_records` adalah proyeksi yang dihitung ulang dari raw event per (karyawan, tanggal), sehingga event yang telat datang (agent offline) tetap benar.
- Menambah vendor = menulis adapter baru di agent. Server tidak berubah.

## 2. Kontrak `AttendanceEventInput` (v1)

Kode: `HR-SYSTEM-API/pkg/attendanceingest` (dipakai bersama oleh agent dan API).

| Field | Tipe | Wajib | Keterangan |
|---|---|---|---|
| `idempotency_key` | string(64, hex) | ✓ | SHA-256 deterministik, lihat §3 |
| `device_serial` | string | ✓ | Serial number mesin; harus terdaftar ke agent pengirim |
| `employee_ref` | string | ✓ | PIN/ID user di mesin → dipetakan ke karyawan (doc 10 §4a) |
| `occurred_at` | RFC3339 | ✓ | Waktu scan **dengan offset lokal mesin**; maks. 5 menit di masa depan |
| `direction` | enum | ✓ | `in` / `out` / `unknown` (default `unknown`; mesin sering tak andal) |
| `verification` | enum | ✓ | `fingerprint` / `face` / `card` / `pin` / `password` / `unknown` |
| `vendor_event_id` | string | – | Index log / trans_id mesin bila ada |
| `raw` | JSON | – | Record asli vendor untuk audit, maks. 4 KB |

**Batch request** (`POST /api/v1/attendance/agent/events/batch`, maks. 500 event):
```json
{
  "batch_id": "b-20261016-0001",
  "agent_version": "0.1.0",
  "events": [
    {
      "idempotency_key": "9f2c…(64 hex)",
      "device_serial": "FIO66208020150662",
      "employee_ref": "1023",
      "occurred_at": "2026-10-16T08:03:00+07:00",
      "direction": "unknown",
      "verification": "fingerprint",
      "vendor_event_id": "5521"
    }
  ]
}
```

**Response 200** — satu hasil per event, urutan sama dengan request:
```json
{
  "batch_id": "b-20261016-0001",
  "results": [
    { "idempotency_key": "9f2c…", "status": "accepted" }
  ]
}
```

| `status` | Arti untuk agent |
|---|---|
| `accepted` | Tersimpan. Tandai terkirim. |
| `duplicate` | Sudah pernah diterima. Tandai terkirim (sukses). |
| `rejected` | Permanen (dengan `code`). Pindah ke *dead letter*, jangan diulang. |

Header: `X-Agent-Key` (wajib), `X-Ingest-Contract: v1`.

## 3. Aturan Idempotency

```
idempotency_key = sha256( lower(vendor) | device_serial | employee_ref | occurred_at UTC (detik) | vendor_event_id )
```
- Scan yang sama yang ditarik dua kali (agent crash sebelum checkpoint, install ulang, pull ulang) **selalu** menghasilkan key yang sama.
- Server melakukan dedup per `(tenant_id, idempotency_key)` (`ON CONFLICT DO NOTHING`). Mengirim ulang batch yang sama **selalu aman** dan menghasilkan `duplicate`.
- `batch_id` hanya untuk korelasi log, bukan dedup.

## 4. Kode Error

**Per event** (`status: rejected`):

| Code | Sebab |
|---|---|
| `INVALID_IDEMPOTENCY_KEY` | Bukan 64 hex |
| `MISSING_DEVICE_SERIAL` / `MISSING_EMPLOYEE_REF` | Field wajib kosong |
| `INVALID_OCCURRED_AT` | Kosong atau > 5 menit di masa depan |
| `INVALID_DIRECTION` / `INVALID_VERIFICATION` | Di luar enum |
| `RAW_TOO_LARGE` | `raw` > 4 KB |
| `UNKNOWN_DEVICE` | Serial tidak terdaftar (aktif) ke agent ini. Agent **tidak** membuang event ini: event ditahan di antrean sampai serial didaftarkan (lihat "Punch dari mesin yang belum terdaftar" di §5) |

> `employee_ref` yang belum dikenal **tidak** ditolak saat ingest. Event disimpan dengan status `unmatched` dan diproses ulang setelah mapping ditambahkan.

**Level HTTP** (seluruh batch):

| Status | Perilaku agent |
|---|---|
| `401` | Key dicabut/salah → hentikan pengiriman, log keras |
| `413` | Batch terlalu besar → perkecil batch |
| `429` / `5xx` / jaringan | Retry dengan backoff eksponensial + jitter (5 s → 15 m), data tidak pernah dihapus |

## 5. Agent Lokal

Binary Go tunggal (`cmd/attendance-agent`, kode di `pkg/attendanceagent`), tanpa CGO. Bisa dijalankan di foreground, **detach ke background** (`run -d`), atau sebagai **Windows service** / **systemd** (via `kardianos/service`).

**Konfigurasi = UI browser + SQLite.** Semua setting operasional diatur dari **web UI agent** dan disimpan di `data/agent.db` (SQLite, bersama antrean dan checkpoint). Setting itu berlaku **langsung tanpa restart**:
- API base dan agent key;
- interval poll/kirim/heartbeat, timeout, batch, fetch limit, retensi;
- daftar mesin + opsi adapter.

`agent.yaml` **tidak dipakai lagi**. File **`.env`** (opsional, di folder exe atau lewat `-env`) hanya berisi bootstrap yang dibutuhkan sebelum database dibuka:

| Variabel | Default | Keterangan |
|---|---|---|
| `AGENT_LISTEN` | `0.0.0.0:8787` | Alamat/port web UI (bisa dari LAN, dilindungi password) |
| `AGENT_DATA_DIR` | `<folder exe>/data` | Database, pid file, token kontrol |
| `AGENT_LOG_FILE` | `<data>/logs/agent.log` | `""` = stdout saja |
| `AGENT_LOG_LEVEL` | `info` | `debug`/`info`/`warn`/`error` |
| `AGENT_API_BASE`, `ATTENDANCE_AGENT_KEY` | — | Opsional: menimpa nilai di UI (UI menampilkannya read-only) |

- Prioritas: flag (`-listen`, `-data`) > environment variable asli > `.env` > default.
- Contoh: `cmd/attendance-agent/.env.example`.
- Mengubah `.env` butuh restart.

**Keamanan web UI:**
- **Setup pertama** butuh **setup code** sekali pakai. Code dicetak di terminal/log dan ditampilkan oleh `status` (juga ada di `data/setup-code.txt` sampai password dibuat), lalu pengguna membuat password.
- Login (bcrypt) dengan cookie sesi `HttpOnly` + `SameSite=Strict`, idle 12 jam.
- Header `X-Agent-UI` wajib di setiap request yang mengubah data.
- Throttling login per IP.
- Agent key tidak pernah dikirim balik ke browser; yang tampil hanya `hra_xxxx…`.
- HTTP biasa di LAN = risiko yang diterima untuk saat ini.
- Lupa password: `attendance-agent reset-password`.

**Tab UI:**
- **Status**: state agent, mesin online/offline, antrean, kirim/heartbeat terakhir, mesin yang belum terdaftar di backoffice.
- **Connection**: API base + key, dengan tombol *Test connection*.
- **Machines**: tambah/edit/aktif-nonaktif/hapus. Form opsi digambar otomatis dari `OptionSpec` adapter; ada tombol *Test*.
- **Settings**: interval/limit; nilai `.env` efektif (read-only); ganti password.
- **Queue**: punch pending/dead/sent, *Retry all rejected*, *Send now*.
- **Logs**.

**Cara kerja:**
- **Poller** (satu per mesin): adapter `Fetch` dari checkpoint → event + checkpoint baru disimpan **dalam satu transaksi SQLite** → tidak ada punch hilang/ganda saat crash (punch yang di-fetch ulang punya `idempotency_key` sama). Halaman diambil terus sampai habis. Mesin gagal → backoff per mesin, mesin lain tetap jalan.
- **Sender:** ambil antrean yang jatuh tempo → kirim batch → terapkan tabel §4:
  - `accepted`/`duplicate` → terkirim; `rejected` → *dead*;
  - 5xx/429/jaringan → retry dengan backoff 5 dtk → 15 mnt + jitter (menghormati `Retry-After`);
  - 413 → ukuran batch dibagi dua;
  - 401 → jeda 5 mnt + log error. Punch **tidak pernah dihapus**.
- **Heartbeat** tiap 5 mnt: versi agent + status online/error per mesin.
- Saat start (dan setiap setting diterapkan), agent mencocokkan mesinnya dengan yang terdaftar di backoffice. Ketidakcocokan tampil di tab Status.
- Setiap setting yang berhasil diterapkan langsung membuat antrean pending jatuh tempo, jadi setelah key/URL diperbaiki punch langsung terkirim tanpa menunggu backoff.
- Event `sent` > 30 hari dihapus dari antrean lokal.
- **Mulai tanggal (per mesin, opsional):** field **Read punches from** di form mesin. Berlaku untuk semua tipe mesin.
  - Punch sebelum tanggal itu (pukul 00:00 di timezone mesin) **tidak pernah dikirim**: dibuang sebelum masuk antrean, tapi posisi baca (checkpoint) tetap maju.
  - Mesin `sqldb` juga memfilter di query (`waktu >= tanggal`) agar riwayat lama tidak ikut dibaca. Pengecualian: waktu bertipe teks atau tanggal/jam di kolom terpisah, yang hanya difilter oleh agent.
  - **Mengubah tanggal mereset checkpoint mesin itu**, sehingga mesin dibaca ulang dari awal. Memundurkan tanggal berarti punch lama ikut terkirim; duplikat aman (idempotency key).

**Instalasi Windows (disarankan):** jalankan `attendance-agent-setup.exe` (Windows 10 / Server 2016 ke atas).
- Wizard memasang service yang otomatis menyala, membuat shortcut, lalu menampilkan setup code.
- Program dan `.env` berada di `Program Files\HR Attendance Agent`; database dan log di `ProgramData\HR Attendance Agent\data` (hanya Administrator dan SYSTEM).
- Opsi **32-bit** dipakai untuk driver MS Access 32-bit. Web UI hanya bisa dibuka dari PC itu, kecuali **Izinkan akses dari LAN** dicentang saat instalasi pertama.
- Upgrade: jalankan setup versi baru; pengaturan dan antrean dipertahankan. Uninstall lewat Settings → Apps, data dipertahankan kecuali dipilih hapus. Instalasi senyap: `/S`.
- Build: `make agent-installer AGENT_VERSION=x.y.z` (butuh NSIS).

**Instalasi manual:**
1. Salin binary (+ opsional `.env` dari `.env.example`) ke sebuah folder di PC kantor.
2. `attendance-agent run -d` → mencetak URL web UI + setup code.
3. Buka UI dari browser (PC itu atau PC lain di LAN):
   - masukkan setup code dan buat password;
   - isi **Connection** (API base + key dari backoffice) lalu *Test connection*;
   - tambahkan mesin di **Machines**.
4. Untuk start otomatis saat boot, pakai service: `install` lalu `start` (Windows: PowerShell sebagai Administrator).

**Perintah:**

| Perintah | Fungsi |
|---|---|
| `run [-d]` | Jalankan agent + web UI (foreground, atau `-d` di background; output ke `data/agent.out`) |
| `shutdown` | Hentikan agent yang dijalankan dengan `run -d` (graceful lewat endpoint kontrol lokal, fallback kill) |
| `status` | Status service/proses, URL UI, setup code bila perlu, statistik antrean |
| `install` / `uninstall` / `start` / `stop` / `restart` | Service OS |
| `reset-password` | Hapus password UI; setup code baru langsung diterbitkan |
| `test-device [-serial SN]` | Ping mesin dari database + dry-run fetch |
| `version` | Versi + vendor yang tersedia |

- Flag umum: `-env PATH`, `-data DIR`, `-listen ADDR`.
- Satu data dir hanya bisa dipakai satu agent; instance kedua ditolak.
- Build: `make agent-build AGENT_VERSION=x.y.z` → `bin/`.

**Menambah vendor (blueprint):** buat paket `pkg/attendanceagent/machine/<vendor>` yang mengimplementasikan `machine.Adapter` (`Ping`, `Fetch(cursor, limit)`), memanggil `machine.RegisterVendor(machine.VendorInfo{Name, Label, NeedsEndpoint, Options: []OptionSpec{...}}, factory)` di `init()` (form mesin di UI dibangun otomatis dari `Options`), dan membangun event via `machine.NewEvent` (yang menghitung `idempotency_key`). Lalu tambahkan satu blank import di `cmd/attendance-agent/main.go`. Server tidak berubah. Contoh acuan: adapter `fake`.

**Vendor yang tersedia:**

| Vendor (`vendor:`) | Keterangan |
|---|---|
| `fake` | Mesin simulasi untuk dev/test (mode `grid` & `logs`) |
| `sqldb` | **Database (generik)**: membaca tabel/output yang ditulis software mesin ke database (MySQL/MariaDB, PostgreSQL, SQL Server, SQLite, MS Access). Lihat di bawah |

Adapter protokol mesin langsung (Fingerspot via EasyLink SDK, lalu Solution) **ditunda** sampai respons SDK/mesin asli tersedia.

### Mesin "Database" (`sqldb`)

Banyak mesin dikelola software bawaan vendor yang menyedot log mesin lalu menulisnya ke database. Agent cukup membaca tabel itu, tanpa adapter per vendor. Semua diatur dari form **Machines** di web UI (tipe "Database (machine software's table)").

**Koneksi:**

| DBMS | Isian | Catatan |
|---|---|---|
| MySQL / MariaDB | host, port (3306), database, username, password | |
| PostgreSQL | host, port (5432), database, username, password | `sslmode=prefer` default |
| SQL Server | host (boleh `SERVER\SQLEXPRESS`), port (1433), database, username, password | |
| SQLite | path file | Dibuka **read-only** |
| MS Access `.mdb/.accdb` | path file, password (opsional), nama driver ODBC | **Hanya build Windows.** Butuh *Microsoft Access Database Engine* dengan bitness sama dengan exe agent (Office/ACE 32-bit → `attendance-agent-windows-386.exe`). Dibuka read-only |

- Parameter driver tambahan lewat "Extra connection parameters" (`key=value&...`, mis. `tls=true`, `encrypt=disable`).
- **Password disimpan hanya di `agent.db` PC itu** dan tidak pernah dikirim balik ke browser. Field password yang dikosongkan saat mengedit berarti "tidak berubah".
- **Gunakan user database read-only.**

**Sumber data:**
- **Tabel/view:** tombol **Load tables** mengisi pilihan tabel.
- **Custom SELECT:** satu pernyataan `SELECT`/`WITH`, tanpa `ORDER BY` dan `;`. Kata kunci tulis (INSERT/UPDATE/DELETE/DROP/INTO/…) ditolak. Agent menambahkan filter, urutan, dan limit sendiri.
- Contoh ZKTeco Attendance Management (Access):
  ```sql
  SELECT u.BADGENUMBER AS badge, c.CHECKTIME AS checktime, c.CHECKTYPE AS checktype,
         c.VERIFYCODE AS verifycode, c.SENSORID AS sensorid
  FROM CHECKINOUT c INNER JOIN USERINFO u ON u.USERID = c.USERID
  ```
- **Mesin dalam sumber ini** (`machine_mode`):
  - **One machine** (`single`, default): satu sumber = satu mesin dengan serial dari form. Bila tabel berisi banyak mesin, boleh diberi filter kolom mesin + nilainya (mis. `sensorid = 1`).
  - **Several machines** (`multi`): satu sumber melayani semua mesin di tabel. **Machine column** wajib diisi (kolom SN). Setiap punch dikirim dengan serial dari kolom itu, dan baris dengan SN kosong dilewati. Serial pada form agent hanya menjadi **ID sumber** (mis. `DB-HQ`): dipakai untuk checkpoint dan log, dan tidak perlu didaftarkan di backoffice. Status koneksi sumber dilaporkan sebagai status setiap mesin yang dilayaninya.
  - Dengan mode `multi`, koneksi dan mapping kolom cukup diatur sekali untuk N mesin. Mesin baru muncul sendiri di backoffice sebagai **detected machines**.

**Mapping kolom** ditampilkan sebagai tabel 3 kolom: **field sistem HR** | **kolom database** | **tipe data / format**. Tombol **Load columns** mengisi pilihan kolom sekaligus menampilkan tipe data tiap kolom dari database (mis. `DB: datetime`). **Preview rows** menampilkan 5 baris mentah.

| Field sistem HR | Wajib | Tipe / format (kolom 3) |
|---|---|---|
| Employee ID | ✓ | — (PIN/badge di mesin → `employee_ref`) |
| Punch time | ✓ | **Type**: `Date-time (jam lokal mesin)` (default) / `Date-time with timezone` (mis. `timestamptz`) / `Text` + **Format** (layout Go atau `YYYY-MM-DD HH:mm:ss`; kosong = deteksi otomatis, tanggal bergaris miring dibaca hari-dulu). UI memperingatkan bila kolomnya bertipe teks tapi Type belum `Text` |
| Punch date | | Hanya bila tanggal & jam di kolom terpisah (butuh cursor ID) |
| Direction (in/out) | | **IN values** / **OUT values**, mis. `I` / `O`; nilai lain → `unknown` |
| Verification method | | **Value map**, mis. `1=fingerprint,15=face,4=card`; nilai lain → `unknown`; tanpa kolom → `fingerprint` |
| Row ID | ✓ bila cursor = ID | — (kolom yang selalu naik) |

Opsi lama `time_kind` / `time_format` tanpa `time_type` tetap dibaca, jadi konfigurasi mesin yang sudah tersimpan tidak perlu diubah.

**Cursor** (cara membaca baris baru):
- **ID column** (disarankan): kolom yang selalu naik (auto-increment). `WHERE id > terakhir`. Paling andal.
- **Punch time**: `WHERE waktu > terakhir`, ditambah **re-check window** (default 10 menit) yang membaca ulang baris lebih lama yang telat ditulis.
  - Baris dengan detik yang sama di batas halaman tidak terlewat.
  - Kalau dipakai dengan waktu berupa teks, formatnya harus bisa diurutkan (mis. `YYYY-MM-DD HH:mm:ss`).

Mengganti jenis cursor (ID ↔ Punch time) atau tipe mesin mereset posisi baca, jadi mesin dibaca ulang dari awal (atau dari tanggal **Read punches from**).

Membaca ulang selalu aman: idempotency key dibentuk dari serial, employee ref, waktu, dan ID baris. Tombol **Test** menampilkan punch persis seperti yang akan diterima sistem HR.

### Adapter uji `fake`

Mesin simulasi untuk dev/test tanpa hardware (`pkg/attendanceagent/machine/fake`). Diatur dari tab **Machines** di UI (vendor "Simulated machine"), lalu dicek dengan tombol *Test* atau `test-device`. Dua mode:

- **grid** (default): satu punch per `employee_refs` setiap `interval`, mulai `start`. Praktis untuk aliran cepat, tapi hanya di kelipatan `interval`, semua ref pada jam yang sama, dan clock-out bergeser seiring tick baru (punch terakhir = pulang).
- **`logs`**: mereplay log eksplisit — satu punch per baris `employee_ref,occurred_at[,direction[,verification]]` (RFC3339 dengan offset; default `unknown`/`fingerprint`; baris kosong/berawalan `#` diabaikan). Menentukan tanggal & jam persis dan hasilnya tetap. Saat `logs` diisi, `employee_refs`/`interval`/`start` diabaikan.

Contoh isi field **Logs** di form mesin:
```
1023,2026-10-15T09:00:00+07:00,in,fingerprint
1023,2026-10-15T17:05:00+07:00,out,fingerprint
5001,2026-10-15T08:15:00+07:00
```

`occurred_at` tidak boleh lebih dari 5 menit di masa depan (aturan kontrak §2); punch dengan `employee_ref` yang sudah dipetakan (§6) akan ter-resolve ke karyawan tersebut.

### Punch dari mesin yang belum terdaftar

Agent mengambil daftar mesin aktif miliknya (`GET /agent/config`) saat start, lalu tiap 1 menit.

- **Ditahan, tidak dikirim:** punch yang serial-nya tidak ada di daftar itu tetap `pending` di antrean lokal (kolom `queue.event_serial`).
- **Hasil `UNKNOWN_DEVICE`:** kalau server tetap menjawab `UNKNOWN_DEVICE` (misalnya mesin baru dinonaktifkan), event dikembalikan ke status tahanan, tidak menjadi dead.
- **Dilaporkan sebagai detected:** setiap heartbeat mengirim `detected_devices`, yaitu ringkasan per serial: jumlah punch tertahan serta kapan pertama dan terakhir terlihat. Backoffice (Machines & Agents → pilih agent) menampilkannya sebagai **Detected Machines**. Pengguna bisa mencentang, memberi nama, memilih branch dan tipe, lalu klik **Register Selected**.
- **Terkirim setelah didaftarkan:** dalam ±1 menit setelah serial didaftarkan, punch yang tertahan ikut terkirim. Tidak ada punch yang hilang.
- **Web UI agent:** halaman Status menampilkan daftar "Waiting for registration".

Serial yang sudah terdaftar tetapi nonaktif atau milik agent lain tetap muncul sebagai detected, dengan keterangan `registered_device`. Perbaiki device itu (aktifkan atau pindahkan agent-nya); jangan mendaftarkannya ulang.

## 6. Endpoint

**Dipanggil agent** (tanpa JWT, auth `X-Agent-Key`, body maks. 4 MB):

| Method | Endpoint | Keterangan |
|---|---|---|
| POST | `/api/v1/attendance/agent/events/batch` | Kirim batch event (§2) |
| POST | `/api/v1/attendance/agent/heartbeat` | `{agent_version, devices:[{device_serial, online, error?, last_fetch_at?}], detected_devices?:[{device_serial, pending_events, first_seen_at, last_seen_at}]}` → 204. `detected_devices` adalah set lengkap. Server mengganti isi `attendance_detected_devices` milik agent itu (maks. 500 serial), tanpa serial yang sudah terdaftar aktif ke agent tersebut |
| GET | `/api/v1/attendance/agent/config` | Mesin aktif milik agent: `{agent_id, agent_name, devices:[{device_serial, vendor, name}]}` |

Semua response memakai envelope standar `{success, data, meta}`.

**Admin** (JWT):

| Method | Endpoint | Permission | Keterangan |
|---|---|---|---|
| GET | `/attendance/agents` | `attendance:read` | Daftar agent (+ `last_seen_at`, `last_version`) |
| POST | `/attendance/agents` | `attendance:config` | `{name}` → agent + **`key` plaintext (sekali saja)** |
| POST | `/attendance/agents/{id}/revoke` | `attendance:config` | Key langsung tidak berlaku |
| POST | `/attendance/agents/{id}/rotate-key` | `attendance:config` | Key baru (sekali saja), key lama mati |
| GET | `/attendance/devices?agent_id=&branch_id=` | `attendance:read` | Daftar mesin + status koneksi |
| POST | `/attendance/devices` | `attendance:config` | `{agent_id, branch_id, vendor, serial, name}` |
| PATCH | `/attendance/devices/{id}` | `attendance:config` | Ubah field / `active: false` |
| GET | `/attendance/devices/detected?agent_id=` | `attendance:read` | Serial yang ditahan agent karena belum terdaftar: `[{agent_id, serial, pending_events, first_seen_at, last_seen_at, registered_device?}]` |
| POST | `/attendance/devices/bulk` | `attendance:config` | `{agent_id, branch_id, vendor, items:[{serial, name?}]}` (1–200 item). Agent dan branch dicek sekali; bila salah, seluruh request gagal. Setiap serial mendapat hasil sendiri: `created` / `exists` / `error` (`code`, `message`). Nama default: `Machine <serial>`. Kuota `max_devices` dicek per item. Serial yang berhasil dihapus dari detected |
| GET | `/attendance/raw-events?status=&device_id=&employee_ref=` | `attendance:read` | Audit raw event, mis. `status=unmatched` |

| GET | `/attendance/employee-mappings?device_id=&employee_id=&employee_ref=` | `attendance:read` | Daftar mapping |
| GET | `/attendance/employee-mappings/resolve?device_id=&employee_ref=` | `attendance:read` | Cek ref ini sekarang ter-resolve ke siapa (`source`: `device_mapping` / `tenant_mapping` / `employee_number`); 404 bila tidak ada |
| POST | `/attendance/employee-mappings` | `attendance:config` | `{device_id?, employee_ref, employee_id}` — tanpa `device_id` = berlaku untuk semua mesin |
| DELETE | `/attendance/employee-mappings/{id}` | `attendance:config` | Hapus mapping |
| POST | `/attendance/employee-mappings/import` | `attendance:config` | Import massal (Cara 3), lihat di bawah |

Key agent berformat `hra_<prefix>_<secret>`; server hanya menyimpan `sha256(secret)`.

### Resolusi `employee_ref` → karyawan

Urutan (doc 10 §4a), berhenti di yang pertama cocok:
1. Mapping untuk mesin ini (Cara 2, per mesin).
2. Mapping tanpa `device_id` (Cara 2, semua mesin).
3. `employee_ref == employee_number` (Cara 1, tanpa konfigurasi).

### Import mapping massal (Cara 3)

`POST /attendance/employee-mappings/import`:
```json
{
  "dry_run": true,
  "device_id": null,
  "rows": [
    { "employee_ref": "11", "employee_number": "E-002" },
    { "employee_ref": "12", "employee_id": "<uuid>" }
  ]
}
```
- Maks. 2000 baris. Backoffice mem-parse CSV/ekspor mesin lalu mengirim `rows` (JSON).
- Karyawan diidentifikasi lewat `employee_number` **atau** `employee_id`; kalau keduanya diisi, harus menunjuk orang yang sama. Pencocokan **berdasarkan nama tidak dilakukan server** (rawan salah orang); bila perlu, itu menjadi saran di UI sebelum dikirim.
- **Dua fase:** `dry_run: true` → validasi saja, tanpa menulis. `dry_run: false` → baris valid disimpan (partial success). Setelah itu punch `unmatched` untuk ref yang baru dibuat langsung diproses ulang (`requeued`).
- Hasil per baris (`row` 1-based):
  - `create`;
  - `skip` (`ALREADY_MAPPED`, atau `REF_MATCHES_EMPLOYEE_NUMBER` karena sudah ter-resolve tanpa mapping);
  - `error` (`MISSING_EMPLOYEE_REF`, `MISSING_EMPLOYEE`, `EMPLOYEE_NOT_FOUND`, `EMPLOYEE_ID_AND_NUMBER_DISAGREE`, `DUPLICATE_REF_IN_FILE`, `REF_MAPPED_TO_OTHER_EMPLOYEE`).
- Menjalankan ulang file yang sama aman: baris yang sudah dibuat menjadi `skip`. Ref yang sudah dipetakan ke orang lain **tidak ditimpa**; hapus mapping lamanya dulu.

Mapping eksplisit selalu menang, termasuk atas `employee_number` yang kebetulan sama. Mapping ke karyawan yang sudah dihapus **tidak** jatuh ke langkah 3; hasilnya tidak cocok (`unmatched`). Branch yang dipakai untuk jadwal/aturan adalah **branch karyawan**, bukan branch mesin (sama dengan clock-in mobile).

## 7. Pemrosesan Raw Event → `attendance_records`

**Pemicu:** hanya **Evaluate Attendance** (`POST /attendance/records/evaluate`, juga dipanggil payroll). Ingest dan reprocess hanya menyimpan punch sebagai `pending`; tidak ada consumer atau sweep yang membuat record. Evaluate memproses punch `pending` milik tenant yang hari kerjanya masuk rentang tanggal (dan branch) yang diminta, **sebelum** mengisi hari kosong dengan `absent`/libur/cuti. Punch dimuat dengan kelonggaran 1 hari di kedua sisi (timezone, shift lintas tengah malam); punch yang hari kerjanya di luar rentang tetap `pending`. Hasilnya ada di field `machine_punches` pada response evaluate.

**Langkah per raw event:**
1. Resolusi `employee_ref` → karyawan (§6). Tidak cocok → `unmatched`.
2. Tentukan **hari kerja** (`work_date`) di timezone branch karyawan. Punch pagi (sebelum 12:00) yang masih di dalam shift lintas tengah malam hari sebelumnya ikut **hari sebelumnya**. Batasnya `clock_out_window.to` shift, atau akhir shift + 4 jam bila window tidak diatur.
3. Per (karyawan, hari):
   - periode payroll terkunci → `skipped_locked`;
   - record hari itu milik sumber lain (`mobile`/`web`/`kiosk`/`manual`, atau record `machine` yang sudah **dikoreksi HR**) → record tidak disentuh, punch `superseded`;
   - selain itu (belum ada record, record `system` hasil Evaluator, atau record `machine`) → **hitung ulang dari semua punch hari itu** dan simpan sebagai `source: machine`, `verification` dari punch masuk.

**Pemasangan punch** (`entity.PairPunches`, per karyawan per hari):
1. Punch diurutkan. Scan < 1 menit setelah punch sebelumnya yang dipakai → `duplicate`.
2. Kalau tersisa ≥ 2 punch dan **semuanya** `in` (atau semuanya `out`), mesin dianggap tidak punya tombol mode → direction diabaikan untuk hari itu.
3. Masuk = punch pertama yang bukan `out`.
4. Pulang = punch **terakhir** sesudah masuk yang bertanda `out`, atau tanpa direction dan minimal 30 menit setelah masuk.
5. Tidak ada punch yang layak jadi masuk (satu `out` saja) → record **tanpa clock-in**, clock-out = `out` terakhir, status `incomplete`.
6. Sisanya `ignored`, dengan catatan alasan.

Auto clock-out sistem tetap dipertahankan sampai ada punch pulang yang asli.

| # | Punch hari itu | Masuk | Pulang | Record | Punch lain |
|---|---|---|---|---|---|
| 1 | in 08:00, out 17:00 | 08:00 | 17:00 | present (+late/early/overtime) | – |
| 2 | 08:00, 17:00 (tanpa direction) | 08:00 | 17:00 | present | – |
| 3 | satu punch in / tanpa direction | punch itu | – | incomplete | – |
| 4 | satu punch `out` | – | punch itu | incomplete (tanpa clock-in) | – |
| 5 | in 08:00, in 12:00, in 17:00 | 08:00 | 17:00 | present (direction diabaikan) | 12:00 ignored: between clock-in and clock-out |
| 6 | out 08:00, out 17:00 | 08:00 | 17:00 | present (direction diabaikan) | – |
| 7 | in 08:00, in 08:10 | 08:00 | – | incomplete | 08:10 ignored: too soon after the clock-in |
| 8 | out 07:00, in 08:00, out 17:00 | 08:00 | 17:00 | present | 07:00 ignored: out punch before the clock-in |
| 9 | in 08:00, out 12:00, in 13:00, out 17:00 | 08:00 | 17:00 | present | 12:00, 13:00 ignored: between |
| 10 | in 08:00, out 17:00, in 17:30 | 08:00 | 17:00 | present | 17:30 ignored: after the clock-out |
| 11 | in 08:00, out 16:00, out 17:00 | 08:00 | 17:00 | present | 16:00 ignored: between |
| 12 | in 08:00, out 08:05, 08:20 | 08:00 | 08:05 | present, early leave | 08:20 ignored: after the clock-out |
| 13 | 08:00:10, 08:00:40 | 08:00:10 | – | incomplete | 08:00:40 duplicate |
| 14 | 08:00, 08:20 (tanpa direction) | 08:00 | – | incomplete | 08:20 ignored: too soon after the clock-in |

**Role punch** (`punch_role` + `role_note` di `attendance_raw_events`, hanya untuk status `processed`): `clock_in`, `clock_out`, `duplicate`, `ignored`. Ditulis ulang untuk **semua** punch hari itu setiap kali hari itu dihitung ulang, karena punch yang telat bisa menggeser peran. `GET /attendance/raw-events` menerima filter `punch_role`. Tabel kasus ini juga tampil di backoffice (Machine Punches → *How punches are paired*).

Karena selalu dihitung ulang dari semua punch, punch yang telat datang (agent offline berhari-hari) otomatis memperbaiki record, dan memproses ulang aman (idempotent). Berbeda dengan clock-in mobile, clock window dan `NO_SCHEDULE` **tidak** menolak punch mesin: punch tetap dicatat dan statusnya dihitung apa adanya.

**Status raw event:** `pending` → `processed` / `unmatched` / `superseded` / `skipped_locked` / `error`.

**Reprocess:** `POST /attendance/raw-events/reprocess` (`attendance:config`) `{statuses:[unmatched|error|superseded|skipped_locked], device_id?, employee_ref?}` → `{requeued}`. Punch hanya dikembalikan ke `pending`; record baru terbentuk di Evaluate Attendance berikutnya yang mencakup harinya. Membuat mapping baru otomatis me-reprocess punch `unmatched` dengan ref tersebut (response mapping berisi `requeued`).

## 8. Versi Kontrak

`v1`. Penambahan field opsional tetap `v1`; perubahan yang memecah kompatibilitas menaikkan versi dan server mendukung versi lama selama masa transisi.
