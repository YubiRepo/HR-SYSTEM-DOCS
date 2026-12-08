# 03 · API Contract

Semua endpoint mengikuti envelope response standar HRMS (`success` + `data`/`error` + `meta`) dan berada di bawah prefix `/api/v1/auth`. Semua request wajib HTTPS.

---

## Ringkasan Endpoint

| Method | Endpoint | Deskripsi | Auth |
|---|---|---|---|
| POST | `/auth/register` | Registrasi pengguna baru | Admin |
| POST | `/auth/login` | Login (issue token) | Publik |
| POST | `/auth/token` | Tukar/refresh token (OAuth2) | Publik |
| POST | `/auth/logout` | Cabut sesi | Bearer |
| POST | `/auth/token/introspect` | Cek status token | Service |
| POST | `/auth/token/revoke` | Cabut token spesifik | Bearer |
| GET | `/auth/me` | Profil & klaim pengguna aktif | Bearer |
| PATCH | `/auth/me` | Ubah `display_name` dan/atau identifier sendiri (`email`/`phone`/`username`, dicek unik) | Bearer |
| POST | `/auth/password/forgot` | Minta reset password | Publik |
| POST | `/auth/password/reset` | Setel ulang password via token | Publik |
| POST | `/auth/password/change` | Ganti password (login) | Bearer |
| GET | `/auth/password/policy` | Aturan password untuk petunjuk & validasi di UI | Publik |
| POST | `/auth/users/{id}/password/reset` | Admin menyetel password baru untuk user lain | Bearer + `users:write` |
| POST | `/auth/email/verify` | Verifikasi email | Publik |
| POST | `/auth/mfa/enroll` | Daftarkan MFA | Bearer |
| POST | `/auth/mfa/verify` | Verifikasi kode MFA | Publik* |
| POST | `/auth/me/avatar/presign` | Presigned PUT avatar (public bucket) | Bearer |
| POST | `/auth/me/avatar/confirm` | Confirm + promote avatar, simpan key. Key bukan `pending/avatars/…` atau objek tidak ada → `422 VALIDATION_ERROR` | Bearer |
| DELETE | `/auth/me/avatar` | Hapus avatar | Bearer |
| GET | `/.well-known/jwks.json` | Public keys (JWKS) | Publik |

\* dalam konteks challenge login yang sudah dimulai.

---

## 1. POST /auth/login

Field `identifier` menerima **email, nomor telepon, atau username**. Server mendeteksi tipenya otomatis (lihat catatan resolusi di bawah).

> **Catatan tenancy:** `tenant_id` di-resolve otomatis (mis. dari subdomain/discovery), bukan diketik user. Model tenancy sudah final — 2 level (Tenant → Cabang), shared DB. Lihat [`architecture/HRMS_Tenancy_Model.md`](../../architecture/HRMS_Tenancy_Model.md). Identifier unik **global**; `tenant_id` di body login opsional dan hanya preferensi. Bila user anggota beberapa tenant, login bisa mengembalikan `tenant_selection_required` + `selection_token`, lalu lanjut ke `POST /auth/select-tenant`. Bila anggota >1 tenant (aktif/undangan), login **selalu** meminta pemilihan tenant; `last_tenant_id` dikirim sebagai petunjuk untuk menyorot tenant terakhir. Pindah tenant: `POST /auth/switch-tenant`; daftar tenant: `GET /auth/me/tenants`.

> **Cabang aktif di token:** `POST /auth/switch-branch {branch_id: string|null, refresh_token?}` menerbitkan pasangan token baru dengan claim `branch_id` (sesi lama & family refresh token dicabut; refresh berikutnya mempertahankan cabang — kolom `refresh_tokens.active_branch_id`). Saat claim terisi, PrincipalMiddleware mempersempit grant: grant `tenant` → `branch` di cabang itu, grant cabang lain dibuang (`principal.NarrowToBranch`), sehingga setiap endpoint yang memakai `branchscope` otomatis mengikuti. Cabang harus milik tenant; boleh dipilih bila user punya `branch:read` scope tenant atau punya grant di cabang itu (`PERMISSION_DENIED` bila tidak, `RESOURCE_NOT_FOUND` bila bukan cabang tenant). `null` = semua cabang (tidak mempersempit; grant tetap membatasi). `GET /auth/me` mengembalikan `active_branch_id`. Tidak tersedia untuk sesi impersonasi. Detail: [plans/2026-11-04-tenant-member-email-global.md](../../plans/2026-11-04-tenant-member-email-global.md).

**Request**
```json
{
  "identifier": "budi@example.com",
  "password": "••••••••",
  "tenant_id": "tenant_01H8..."
}
```

Contoh nilai `identifier` yang valid:
```
"budi@example.com"      → email
"+6281234567890"        → phone (format E.164)
"budi.santoso"          → username
```

**Resolusi identifier (sisi server):**
1. Cocok pola email (mengandung `@`) → cari berdasarkan `email`.
2. Cocok pola telepon (diawali `+`/digit, format E.164) → cari berdasarkan `phone`.
3. Selain itu → cari berdasarkan `username`.
4. Pencarian selalu dalam lingkup `tenant_id`; kegagalan tetap membalas `INVALID_CREDENTIALS` yang seragam.

**Response `200 OK`**
```json
{
  "success": true,
  "data": {
    "access_token": "eyJhbGci...",
    "refresh_token": "rt_9f2a...",
    "token_type": "Bearer",
    "expires_in": 900
  },
  "meta": { "request_id": "req_...", "timestamp": "2026-08-09T08:30:00Z" }
}
```

**Response `200 OK` — MFA diperlukan**
```json
{
  "success": true,
  "data": {
    "mfa_required": true,
    "mfa_token": "mfa_01H8...",
    "methods": ["totp"]
  }
}
```

**Error:** `401 INVALID_CREDENTIALS`, `423 ACCOUNT_LOCKED`, `403 EMAIL_NOT_VERIFIED`.

---

## 2. POST /auth/token

Endpoint OAuth2 multiguna berbasis `grant_type`.

**Refresh token**
```json
{ "grant_type": "refresh_token", "refresh_token": "rt_9f2a..." }
```

**Authorization code + PKCE**
```json
{
  "grant_type": "authorization_code",
  "code": "ac_01H8...",
  "code_verifier": "dBjftJeZ...",
  "redirect_uri": "https://app.example.com/callback"
}
```

**Client credentials (service-to-service)**
```json
{
  "grant_type": "client_credentials",
  "client_id": "svc_payroll",
  "client_secret": "••••••••",
  "scope": "payroll:read"
}
```

**Response `200 OK`** — sama seperti login (`access_token`, `refresh_token`, `expires_in`). Pada refresh, `refresh_token` baru dikembalikan (rotation).

**Error:** `400 INVALID_GRANT`, `401 INVALID_CLIENT`, `400 INVALID_SCOPE`.

---

## 3. POST /auth/logout

**Request**
```json
{ "refresh_token": "rt_9f2a..." }
```
**Response `204 No Content`** — refresh dicabut; access di-blacklist hingga `exp`.

---

## 4. POST /auth/token/introspect

Untuk resource server memeriksa token opaque / status revocation.

**Request**
```json
{ "token": "eyJhbGci..." }
```
**Response `200 OK`**
```json
{
  "success": true,
  "data": {
    "active": true,
    "sub": "usr_01H8...",
    "tenant_id": "tenant_01H8...",
    "scope": "employees:read",
    "exp": 1754900100
  }
}
```

---

## 5. GET /auth/me

**Header:** `Authorization: Bearer <access_token>`

**Response `200 OK`**
```json
{
  "success": true,
  "data": {
    "id": "usr_01H8...",
    "email": "budi@example.com",
    "phone": "+6281234567890",
    "username": "budi.santoso",
    "display_name": "Budi",
    "name": "Budi Santoso",
    "tenant_id": "tenant_01H8...",
    "roles": ["hr_admin"],
    "scope": ["employees:read", "employees:write"],
    "mfa_enabled": true,
    "status": "active"
  }
}
```

- `display_name` — nama milik akun (kolom `users.display_name`), bisa diubah lewat `PATCH /auth/me {"display_name": "..."}` (maks 150 karakter; `""` mengosongkan).
- `name` — nama yang ditampilkan untuk sesi ini, di-resolve server: `full_name` employee yang ter-link ke akun di tenant sesi → `display_name` → `username` → `email`. Nama HR resmi tetap milik employee (core-hr, per tenant) dan tidak disinkronkan ke akun.

---

## 6. POST /auth/password/forgot

**Request** — `identifier` bisa email/phone/username.
```json
{ "identifier": "budi@example.com", "tenant_id": "tenant_01H8..." }
```
**Response `202 Accepted`** — selalu balas sukses walau identifier tak terdaftar (cegah user enumeration). Bila akun ada dan punya email, dikirim email berisi tautan `BACKOFFICE_URL/auth/reset-password?token=<reset_token>` (berlaku `RESET_TOKEN_TTL_SECONDS`, sekali pakai). Halaman itu memanggil `POST /auth/password/reset`. 

**Email aktivasi akun baru.** `POST /auth/users`, `POST /core-hr/employees` dan `POST /core-hr/employees/{id}/account` menerima `send_invitation` (opsional, default `true`) dan mengembalikan `invitation_sent`. Akun baru langsung `active` dengan email belum terverifikasi dan bisa login memakai `temp_password`. Email berisi tautan `/auth/reset-password?token=…&mode=activation` (berlaku `ACTIVATION_TOKEN_TTL_SECONDS`, default 3 hari, sekali pakai). Kirim ulang: `POST /auth/users/{id}/invitation/resend`; tautan lama menjadi tidak berlaku.

---

## 7. POST /auth/password/reset

**Request**
```json
{ "reset_token": "prt_01H8...", "new_password": "••••••••" }
```
**Response `200 OK`** — password diperbarui; email ditandai terverifikasi; seluruh sesi aktif dicabut. Menerima token reset maupun token aktivasi.

**Error:** `400 INVALID_TOKEN`, `422 WEAK_PASSWORD`.

---

## 8. POST /auth/password/change

**Header:** `Authorization: Bearer <access_token>`
```json
{ "current_password": "••••••••", "new_password": "••••••••" }
```
**Response `200 OK`**. **Error:** `401 INVALID_CREDENTIALS`, `422 WEAK_PASSWORD`.

---

## 8a. GET /auth/password/policy

Publik (halaman reset password belum punya sesi). Mengembalikan aturan yang sama dengan yang divalidasi server, supaya klien tidak meng-hardcode nilai yang bisa diubah lewat ENV.

**Response `200 OK`**
```json
{ "min_length": 12, "passphrase_min_length": 20, "history_count": 5 }
```
- `min_length` — `PASSWORD_MIN_LENGTH`.
- `passphrase_min_length` — mulai panjang ini, password tidak wajib campuran huruf + angka/simbol.
- `history_count` — `PASSWORD_HISTORY_COUNT`; password baru tidak boleh sama dengan sekian password terakhir (dan tidak boleh sama dengan password saat ini).

---

## 8b. POST /auth/users/{id}/password/reset

Reset paksa oleh admin (mis. user terkunci). Platform staff boleh ke user mana pun; admin tenant hanya ke anggota tenantnya sendiri (bukan anggota → `AUTH_USER_NOT_FOUND`; akun yang juga dipakai tenant lain → `SHARED_ACCOUNT`). Password **ditentukan admin** — diketik atau dibuat otomatis di UI (`AdminResetPasswordModal` di backoffice); server tidak membuat dan tidak mengembalikan password. Semua sesi user dicabut.

**Header:** `Authorization: Bearer <access_token>`
```json
{ "new_password": "••••••••" }
```
**Response `200 OK`**
```json
{ "id": "<user_id>" }
```
**Error:** `WEAK_PASSWORD`, `SAME_PASSWORD`, `PASSWORD_REUSED` (policy sama dengan §8a), `AUTH_USER_NOT_FOUND`, `SHARED_ACCOUNT`.

---

## 9. MFA

**Enroll — `POST /auth/mfa/enroll`** (Bearer)
```json
{ "method": "totp" }
```
Response berisi `secret` & `otpauth_uri` (untuk QR).

**Verify — `POST /auth/mfa/verify`**
```json
{ "mfa_token": "mfa_01H8...", "code": "123456" }
```
Response `200 OK` → menerbitkan pasangan token penuh.

**Error:** `401 INVALID_MFA_CODE`, `400 MFA_TOKEN_EXPIRED`.

---

## 10. GET /.well-known/jwks.json

**Response `200 OK`** — daftar public key untuk verifikasi JWT.
```json
{
  "keys": [
    { "kty": "RSA", "kid": "key-2026-08", "use": "sig", "alg": "RS256", "n": "...", "e": "AQAB" }
  ]
}
```
