# Tema Warna Backoffice

Backoffice sekarang memakai tema yang sama dengan platform-service (Kmotion Hub). Tema sebelumnya ("biru logo") dicatat di bawah supaya bisa dipakai lagi atau dikembalikan.

## Tema aktif: mengikuti platform-service

Sumber: `HR-SYSTEM-BACKOFFICE/app/assets/css/theme.css` (salinan dari `platform-service/web/app/assets/css/theme.css`) dan alias di `app/app.config.ts`.

| Alias Nuxt UI | Palet | Basis |
| --- | --- | --- |
| `primary` | `brand` (olive) | `#53602D` (shade 600) |
| `secondary` | `accent` (lime) | `#8DAE2A` (shade 500) |
| `neutral` | `ink` (netral hangat ber-tint olive) | `#737567` (shade 500) |

| Token | Mode terang | Mode gelap |
| --- | --- | --- |
| `--ui-primary` | campuran 65% brand-600 + 35% brand-500 (sedikit lebih cerah dari platform-service) | campuran 65% brand-300 + 35% brand-200 |
| Kartu / modal (`--ui-bg`) | putih | `#111111` |
| Area konten (`bg-canvas`) | `#FFFFFF` | `#0A0A0A` |
| Sidebar / navbar (`bg-sidebar`, `bg-navbar`) | sama dengan `--ui-bg` | `#0F0F0F` |
| Item menu aktif (`bg-nav-active`) | accent-100 | `#1F1F1F` |
| Border (`--ui-border`) | default Nuxt UI (ink) | `#232323` |
| Teks (`--ui-text`) | default Nuxt UI (ink) | `#E5E5E5` |

Sidebar mengikuti mode terang/gelap (tidak lagi dipaksa gelap). Tombol solid primary memakai default Nuxt UI: di mode gelap latar olive muda dengan teks gelap. Font tetap Manrope. Warna status/kategori (jenis cuti, funnel rekrutmen, shortcut ESS) dan `landing.vue` tidak ikut tema.

Ganti warna cukup di `theme.css`; komponen hanya memakai token semantic (`primary`, `secondary`, `neutral`, `bg-canvas`, `bg-sidebar`, `bg-nav-active`, dst.), bukan hex langsung.

## Tema sebelumnya: "biru logo"

Commit terakhir dengan tema biru di repo backoffice: `49e7eeb`. Lihat file lama dengan `git show 49e7eeb:<path>` (`app/app.config.ts`, `app/layouts/default.vue`, `app/layouts/auth.vue`, `app/components/TeamsMenu.vue`). Catatan yang sama ada di `HR-SYSTEM-BACKOFFICE/docs/theme-legacy-blue.md`.

| Peran | Mode terang | Mode gelap |
| --- | --- | --- |
| Nuxt UI `primary` / `neutral` | Tailwind `blue` / `zinc` | sama |
| Solid primary (tombol, badge, pill/tab aktif, garis highlight) | `#0057e6` | `#003a9e` |
| Hover / active solid primary | `#0047c0` | `#00307f` |
| Label di atas solid primary | putih | putih (dipaksa) |
| Label tab aktif (variant link) | `#0057e6` | `text-primary` Nuxt UI |
| Hover item menu non-aktif | `#0057e6` 15% | sama |
| Latar sidebar | gradasi `#003a9e` → `#051556` (selalu gelap) | sama |
| Teks / ikon sidebar | putih; label seksi `white/80`; border `white/15` | sama |
| Dropdown pemilih organisasi (TeamsMenu) | `#061f68`, ring `white/15` | sama |
| Panel kiri halaman login | gradasi `#003a9e` → `#051556` | sama |
| Kartu RBAC di `/platform/access` | `#07152f` | sama |
| Font | Manrope | Manrope |

Aksen panel login: garis grid `rgba(96,165,250,0.08)` ukuran 36px, glow `blue-500/20` dan `cyan-400/10`, teks eyebrow `blue-300`, teks isi `blue-100/70`, teks kecil `blue-100/50` / `blue-200/60`, tile ikon `bg-blue-400/10 text-blue-300`.

Cara pemasangannya dulu:

- `app.config.ts`: `colors: { primary: 'blue', neutral: 'zinc' }` ditambah `compoundVariants` yang menulis hex di atas langsung pada `button`, `badge`, `tabs`, `navigationMenu` (pill aktif berteks putih, tint hover, garis highlight) dan `dropdownMenu` (item aktif `before:bg-primary text-white`).
- `layouts/default.vue`: `UDashboardSidebar` diberi class `dark bg-linear-to-b from-[#003a9e] to-[#051556] text-white` (desktop lewat `class`, mobile lewat `ui.content`). Class `dark` memaksa token gelap Nuxt UI di dalam sidebar apa pun mode halamannya, sehingga label dan ikon menu dipaksa putih.
- `components/TeamsMenu.vue`: konten dropdown `dark bg-[#061f68] ring ring-white/15`; teks pemicu `text-white` / `text-white/80`, chevron `text-white/70`.
