<!-- 📁 plans/2026-11-10-backoffice-browser-tabs.md -->
# Rencana: Tab per Menu Sidebar di Backoffice

| | |
|---|---|
| **Status** | **Revisi 3 (2026-12-08) diimplementasikan, menunggu uji browser.** Model berubah dari tab mirip browser menjadi **satu tab per item sidebar** (§0.2). Revisi 3 menggantikan semua bagian dokumen ini yang menyebut `?_tab`, tab duplikat, Ctrl/Cmd-click, dan tombol `+`; bagian lain (KeepAlive per tab, `AppModulePage`, strip UI, reset, timer) tetap berlaku. |
| **Tanggal** | 2026-11-10. Revisi 1: 2026-11-13 (commit `41bb60e`, persistensi state halaman `f099ef4`). **Revisi 2: 2026-12-07** — diverifikasi ulang ke backoffice `ff7d4ff` (116 commit sesudah revisi 1) dan ke internal Nuxt 4.5.2; ringkasan perubahan di §0. |
| **Pemicu** | Admin ingin membuka beberapa halaman sekaligus dalam satu sesi backoffice, masing-masing dengan konteks data sendiri (mis. dua tab Leave Request dengan filter berbeda), tanpa login ulang dan tanpa keluar dari satu sesi auth/authz. Perilaku tab meniru tab browser: buka, switch, tutup, dan state halaman tetap hidup saat berpindah tab. |
| **Keputusan user** | **Revisi 3 menggantikan (3) dan (4)**, lihat §0.2. (1) Strip tab diletakkan **di bawah AppNavbar** (di atas body halaman). (2) State halaman **disimpan penuh** lewat KeepAlive, termasuk filter dan fetch yang sedang berjalan. (3) Tab boleh **duplikat untuk menu yang sama** asalkan filter state-nya berbeda. (4) Tab **dibuat hanya saat "open new tab"**; navigasi biasa memindahkan tab aktif. (5) **Tanpa pinned home tab.** (6) Ikon & label tab diambil dari **sidebar**. (7) Ganti cabang **me-reset semua tab**. (8) Daftar tab **bertahan saat reload** (sessionStorage) untuk semua portal (`/platform`, `/tenants`, `/ess`). |
| **Modul terdampak** | Hanya HR-SYSTEM-BACKOFFICE (layout, navbar, routing, store user). Tidak ada perubahan API/backend dan tidak ada perubahan kontrak auth/authz. |
| **Repo terkait** | HR-SYSTEM-BACKOFFICE (utama), HR-SYSTEM-DOCS |
| **Mengubah keputusan** | Tidak mengubah dokumen modul mana pun. Dokumen ini menambah lapisan UI/routing di atas arsitektur navigasi yang sudah ada (lihat `CLAUDE.md` backoffice: "sidebar hanya, tanpa top nav duplikat"). |

---

## 0. Perubahan revisi 2 (2026-12-07)

| # | Temuan saat verifikasi | Dampak ke rencana |
|---|---|---|
| R1 | Sudah ada `app/utils/pageKey.ts` (`pageKeyByPath`, `pageKeyByFullPath`) dari `ce6711e`: **page-key wajib fungsi stabil**, bukan arrow inline — arrow baru tiap re-render (mis. ganti bahasa) dianggap ganti key dan memicu loading bar yang tidak pernah selesai. | Snippet `app.vue` lama (`:page-key="route => ..."`) salah. Tambah `pageKeyByTab` di `pageKey.ts` (§3.3). |
| R2 | Wrapper modul kini **16**, bukan 17 (`salary` tidak lagi wrapper). 8 sudah `pageKeyByPath`, **8 masih `pageKeyByFullPath`**: `tenants/recruitment`, `performance`, `payroll`, `core-hr`, `settings`, `platform/access`, `billing`, `entitlements`. | Daftar file §11 diperbarui; perlu audit kecil halaman yang membaca `route.query` sekali di setup (§11). |
| R3 | **Inner `keepalive` di wrapper dihapus dari rencana.** Dengan inner keepalive, alur list → create/edit → kembali ke list akan mengaktifkan ulang list lama tanpa refetch (data basi). State filter/search/sort/page sudah dipulihkan oleh `usePageState` + `list-query-memory` saat remount, jadi inner keepalive tidak memberi nilai tambah. | D2 direvisi: KeepAlive hanya di level top (isolasi antar tab). Di dalam satu tab, child page tetap remount seperti sekarang. |
| R4 | KeepAlive bawaan `NuxtPage` membungkus halaman dalam `PageRouteProvider` yang **diberi nama sesuai komponen halaman**, sehingga `include`/`exclude` KeepAlive tidak bisa menarget satu tab. **Tidak ada cara mengeluarkan satu instance tab dari cache** saat tab ditutup. | Instance tab yang ditutup tinggal di cache sampai tergeser LRU `max`. Mitigasi: batas jumlah tab, `max` kecil, dan timer halaman di-pause saat deactivated (§3.6). Spike memvalidasi (Fase 0). |
| R5 | Kembali ke modul yang pernah dibuka **dalam tab yang sama** dengan key `${tab}:${modul}` akan mengaktifkan instance lama (data basi, child page lama). | Key top-level memakai **generasi per tab** (`gen`) yang naik setiap tab berpindah modul (§3.3). |
| R6 | `switchBranch` (sesi nyata) kini memanggil `POST /auth/switch-branch` lalu **`reloadNuxtApp`** ke path saat ini (query tanpa `branch_id`). `switchTenant` juga `reloadNuxtApp`. Watcher `currentBranchId` dari rencana lama tidak lagi tepat. | §9 ditulis ulang: reset tab dipanggil langsung di `switchBranch`/`switchTenant` sebelum reload, dan `_tab` dibuang dari path reload. Ganti tenant juga me-reset tab. |
| R7 | Backoffice kini dua bahasa: label sidebar berasal dari `t('nav.*')`. | Label/ikon **tidak disimpan** ke `sessionStorage`; selalu di-resolve dari nav map reaktif saat render (§6, §8). |
| R8 | Route di luar tiga portal: `/notifications` (index, settings), `/go/[...target]` (redirect client), `/core-hr/*` (legacy). Halaman `/notifications` tidak memakai `AppNavbar`. | `isDashboardRoute` mencakup `/notifications`; `/go/*` tidak pernah membuat/mengubah tab; `/notifications` perlu `AppNavbar` agar strip tab muncul (§3.2, §5). |
| R9 | Ada timer di halaman: `tenants/core-hr/data-operations.vue` (polling 5 detik) dan `ess/attendance.vue` (jam). Halaman ter-cache tetap menjalankan timer dan watcher store global. | Pause/resume via `onDeactivated`/`onActivated` (§3.6). |
| R10 | SSR aktif (tidak ada `ssr: false`); `sessionStorage` hanya ada di client. | `AppTabsBar` dibungkus `<ClientOnly>`; ID tab fallback harus deterministik di server dan client (§3.1). |
| R11 | Inkonsistensi lama: D4 menyebut `_tab` hanya saat multi-tab, §3.2 menyuntik `_tab` di setiap navigasi. | Disatukan: **`_tab` selalu ada** setelah hidrasi (D4). |
| R12 | `sessionStorage` dibagi oleh semua login di tab browser yang sama. | Key storage di-scope per user + tenant (§8). |

## 0.2 Revisi 3 (2026-12-08): satu tab per menu sidebar

Permintaan user: tab tidak lagi murni seperti tab browser. Setiap menu sidebar yang punya halaman sendiri adalah satu tab dengan state tetap. Pindah menu akan membuka tab menu itu: tab baru dengan state baru, atau tab yang sudah ada dengan state terakhirnya. Klik menu yang tab-nya sudah ada akan kembali ke tab itu.

| Topik | Keputusan user |
|---|---|
| Unit tab | Per item sidebar yang punya halaman (Leave Request, Leave Balances, Daily Records, Working Time, …), bukan grup. Halaman detail/create/edit ikut tab item induknya (`/tenants/leave/requests/5` → tab Leave Request). |
| Batas | 10 tab. Membuka menu ke-11 ditolak dengan toast sampai user menutup tab. |
| Deep link ke menu yang tab-nya sudah ada | Tab itu aktif dan pindah ke URL link; filter list tetap tersimpan dan muncul lagi saat kembali ke list. |
| Ctrl/Cmd-click sidebar, tombol `+` | Dihapus; Ctrl/Cmd-click kembali ke perilaku browser. |

Desain:

- **Identitas dari path, tanpa `?_tab`.** `menuKeyOf(path)` = path item sidebar dengan longest-prefix (`utils/tabs.ts` `matchMenuPath`). Root portal (`/tenants`, `/platform`, `/ess`) hanya cocok bila path persis sama. Halaman yang tidak dicakup item sidebar (`/tenants/account/*`, `/tenants/approvals`, …) memakai path top-level halamannya (`tabModuleOf`) sebagai tab sendiri.
- **`id` stabil vs `menuKey` yang dihitung ulang.** Sidebar baru lengkap setelah permission/entitlement termuat, jadi `menuKey` tab dihitung ulang setiap kali peta sidebar berubah. Bila dua tab jatuh ke menu yang sama, tab aktif dipertahankan. Key KeepAlive (`tab:<id>:<gen>`) memakai `id`, sehingga halaman tidak remount. Peta sidebar digabung, tidak pernah dipangkas, karena sidebar berganti isi antara `/tenants` dan `/ess`.
- **Kembali ke tab** (`plugins/app-tabs.client.ts`): navigasi ke URL bare sebuah menu (sidebar, breadcrumb) dari tab lain diarahkan ke URL terakhir tab itu, termasuk detail yang sedang terbuka. Di dalam tab yang sama, URL bare membuka list dengan filter yang dipulihkan `list-query-memory`.
- **State per path.** Path ↔ tab kini 1:1, jadi `usePageState` dan `list-query-memory` kembali di-key per path. Menutup tab menghapus state dan memori query semua path milik menu itu: membuka menu lagi dimulai bersih.
- **Tutup tab terakhir / Close all** → Dashboard portal di tab baru.
- Storage `app-tabs:v2:<user>:<tenant>` berisi `{ id, menuKey, fullPath }`; data v1 diabaikan dan ikut dihapus saat reset.

Skenario uji tambahan:

1. Leave Request (filter) → Daily Records → klik Leave Request di sidebar: tab lama aktif dengan filter dan scroll; tidak ada tab ketiga.
2. Leave Request → detail #5 → Leave Balances → klik Leave Request: kembali ke detail #5. Breadcrumb dari detail → list berfilter.
3. Dashboard → link detail cuti saat tab Leave Request ada: tab itu aktif menampilkan detail.
4. 10 menu terbuka → menu ke-11 ditolak dengan toast; tutup satu → bisa.
5. Tutup tab Leave Request → buka lagi: filter default.
6. Reload dengan beberapa tab di `/tenants/leave/requests`: strip pulih, tidak ada tab ganda setelah entitlement termuat.
7. `/tenants/account/*` dari UserMenu → tab sendiri. `/platform/tenants` → detail tenant → satu tab.

## 0.1 Catatan implementasi (2026-12-07)

| # | Hal | Keterangan |
|---|---|---|
| I1 | **Inner `NuxtPage` wrapper membaca route global** (temuan baru). `RouterView` di dalam wrapper yang ter-cache tetap ikut route aktif, karena efek render komponen yang di-deactivate KeepAlive tetap berjalan. Untuk dua tab dengan modul dan child path yang sama, child page di tab belakang akan menerima query tab aktif. | Komponen baru `AppModulePage.vue` menggantikan inner `<NuxtPage>` di 16 wrapper: `<NuxtPage :route="useRoute()" :page-key="pageKeyByPath" />`. `useRoute()` di dalam wrapper adalah snapshot `RouteProvider` yang diam saat tab di belakang. Aturan di `CLAUDE.md` diperbarui. |
| I2 | "Modul" tab = path record top-level **dengan parameter terisi** (`/platform/tenants/<id>`). | Halaman top-level berparameter tetap remount saat id berganti, seperti perilaku default Nuxt sebelumnya. |
| I3 | `/notifications/*` ternyata halaman redirect (middleware ke inbox portal), bukan halaman berisi. | Tidak dimasukkan ke `isTabPath` dan tidak perlu `AppNavbar` (R8 direvisi). Root tab: `/platform`, `/tenants`, `/ess`, `/core-hr`. |
| I4 | Halaman di luar tab (`/auth/*`, `/`, `/go/*`) memakai key KeepAlive yang tidak pernah dipakai ulang (`page:<counter>`). | Halaman tersebut tidak pernah diaktifkan ulang dari cache (redirect `/go` tetap jalan setiap kali). |
| I5 | `gen` diambil dari counter global, bukan per tab. | ID tab yang dipakai ulang (mis. `firstTabId` setelah reset) tidak bisa bertabrakan dengan instance lama di cache. |
| I6 | Semua 8 wrapper `pageKeyByFullPath` kini by-path lewat `AppModulePage`; `pageKeyByFullPath` dihapus. | Halaman yang membaca `route.query` hanya saat setup dan bisa terdampak bila query berubah di path yang sama: `recruitment/pipeline.vue` (`job_id`), `performance/reviews/[id].vue` (`tab`), `performance/goals/new.vue` (`type`). Perlu dicek saat uji. |
| I7 | Reset tab juga terjadi saat route masuk `/auth/*` (mencakup sesi habis). | Sesudah reload penuh di halaman login, daftar tab user yang sama dipulihkan setelah login (difilter `isAllowed`). |
| I8 | Mock session (`switchBranch` dev portal) tidak reload. | Strip direset menjadi satu tab untuk halaman saat ini; halaman tetap bereaksi lewat watcher seperti sebelumnya. |
| I9 | Uji lokal: `bun install` (tanpa mengubah lockfile) diperlukan karena `node_modules` lokal belum berisi `@nuxtjs/i18n`; lint memakai config sementara karena `.nuxt/eslint.config.mjs` berisi path pnpm dari container. | Baseline typecheck: 115 error yang sudah ada sebelumnya, sesudah perubahan 113; tidak ada error di file yang disentuh. |

## 1. Ringkasan

### 1.1 Kondisi saat ini (backoffice `ff7d4ff`, Nuxt 4.5.2)

| Area | Kondisi | Lokasi |
|---|---|---|
| Layout | `default.vue` merender `UDashboardSidebar` (satu-satunya sumber navigasi) + kolom konten. Tidak ada top navbar global; `AppNavbar` dirender **per halaman top-level** (25 halaman, tidak ada yang bersarang). `topLinks`/`bottomLinks` adalah `computed<NavigationMenuItem[]>` dengan label `t('nav.*')`; helper `flattenNavItems` dipakai command palette. `isEssView` mengganti isi sidebar untuk `/ess`. | `app/layouts/default.vue` |
| Navbar | `AppNavbar` = `UDashboardNavbar`: breadcrumb di kiri (di ponsel hanya crumb terakhir), `#right` slot + `NotificationsBell` + `UserMenu` di kanan. | `app/components/AppNavbar.vue` |
| Routing | Satu `NuxtPage` global tanpa `keepalive`/`page-key` di `app.vue` (di dalam `UApp` > `NuxtLayout`). `pageTransition: { name: 'page', mode: 'out-in' }` global. Wrapper modul merender `<UDashboardPanel>` dengan `#header` (`AppNavbar`) dan `#body` (inner `<NuxtPage>`). | `app/app.vue`, `nuxt.config.ts:20`, `app/pages/tenants/leave.vue` |
| Page key | Util `pageKeyByPath`/`pageKeyByFullPath` (wajib fungsi stabil). 16 wrapper: 8 by-path (`tenants/leave`, `employee`, `attendance`, `account`, `hr-setting`, `platform/settings`, `ess`, `ess-account`), 8 by-fullPath (lihat R2). | `app/utils/pageKey.ts` |
| Filter list | `useListFilters` menyimpan filter ke query URL; query key asing **dipertahankan** saat menulis filter. Key filter didaftarkan ke `useRememberedQuery`. | `app/composables/useListFilters.ts` |
| State halaman | `usePageState(key, default)` → `useState('page-state')` global dengan key **`${route.path}::${key}`**. Dipakai `usePagingState`, `AppDataTable` (`persist-key`), `AppListPage` (`list:${tab ?? 'main'}`). | `app/composables/usePageState.ts:14` |
| Memori query | Plugin `list-query-memory.client.ts`: `afterEach` menyimpan query terakhir per `to.path` (`Map` memori); `beforeEach` memulihkan key terdaftar bila navigasi datang ke path lain dengan query kosong. | `app/plugins/list-query-memory.client.ts` |
| Auth | Satu session (cookie `access_token`/`refresh_token` + Pinia `useUserStore`). `auth.global.ts` menegakkan tier persona dan `meta.permissions` di setiap navigasi. `logout()` single-flight. | `app/middleware/auth.global.ts`, `app/stores/user.ts:800` |
| Ganti cabang/tenant | Sesi nyata: `switchBranch` → `POST /auth/switch-branch` → `reloadNuxtApp({ path: route.path + query tanpa branch_id })`. `switchTenant(id, path)` → `reloadNuxtApp`. Sesi mock (dev portal): `switchBranch` hanya set `currentBranchId` + toast. | `app/stores/user.ts:710`, `:744` |
| KeepAlive Nuxt | `NuxtPage` menerima `keepalive` dan `pageKey`. Anak KeepAlive = `Suspense` > `PageRouteProvider` (nama = nama komponen halaman, key = page key). `RouteProvider` memberi snapshot route per instance, jadi `useRoute()` di halaman ter-cache stabil. | `node_modules/nuxt/dist/pages/runtime/page.js:92-171`, `app/components/route-provider.js` |
| Timer | `core-hr/data-operations.vue` polling 5 dtk (dibersihkan `onBeforeUnmount`), `ess/attendance.vue` jam (`onUnmounted`). Plugin `notifications.client.ts` global (tidak terdampak). | lihat R9 |

### 1.2 Target

- Strip tab satu baris tepat di bawah AppNavbar di semua halaman dashboard (`/platform`, `/tenants`, `/ess`, `/notifications`); tidak muncul di `/auth`, `/landing`, `/go`.
- Beberapa tab terbuka bersamaan. Tab aktif dirender; tab lain tetap hidup (KeepAlive) dengan state, filter, scroll, dan fetch masing-masing.
- Dua tab dari menu yang sama boleh berbeda filter dengan **data yang benar-benar terpisah** (termasuk saat salah satu masih fetch).
- Auth/authz satu pintu: setiap perpindahan tab menjalankan middleware yang sama; tidak ada token/session per tab.
- Daftar tab bertahan saat reload (sessionStorage); ganti cabang/tenant me-reset seluruh tab.

## 2. Keputusan desain

| # | Keputusan | Alasan |
|---|---|---|
| D1 | Identitas tab = **`_tab` (ID internal) di query URL**, bukan `fullPath`/`path`. | Dua tab menu sama dengan filter berbeda harus punya instance terpisah; `fullPath` berubah tiap filter berubah. |
| D2 | KeepAlive **hanya di level top (`app.vue`)**, key `pageKeyByTab` = `${tabId}:${gen}`. Inner `NuxtPage` wrapper tetap tanpa keepalive, key `pageKeyByPath`. | Level top mengisolasi tab. Di dalam satu tab, child remount seperti sekarang supaya list selalu segar setelah create/edit; state dipulihkan oleh `usePageState` + `list-query-memory` (R3). |
| D3 | Navigasi biasa **memperbarui tab aktif**; tab baru hanya dari aksi eksplisit (Ctrl/Cmd-click, middle-click — lihat §15 Q2, tombol `+`, context menu). | Keputusan user (4). |
| D4 | **`_tab` selalu ada di URL dashboard** setelah hidrasi. Tab pertama ber-ID deterministik `t${hash(path)}` sehingga render SSR (tanpa `_tab`) dan render client (dengan `_tab`) menghasilkan key yang sama. | Satu aturan sederhana; tidak ada remount saat `_tab` disuntik (R10, R11). |
| D5 | Label & ikon di-resolve dari `topLinks`/`bottomLinks` via **longest-prefix match**, saat render (bukan disimpan). | Keputusan user (6); label ikut bahasa aktif (R7). |
| D6 | `sessionStorage`, key `app-tabs:v1:${userId}:${tenantId ?? 'platform'}`. | Semantik tab browser; tidak bocor antar login/tenant (R12). |
| D7 | Reset tab dipanggil eksplisit di `switchBranch`/`switchTenant` sebelum `reloadNuxtApp`, dan `_tab` dibuang dari path reload. | Mengikuti alur reload yang sudah ada (R6); reload juga membersihkan cache KeepAlive. |
| D8 | `usePageState` di-scope per tab: key `${tabId}::${route.path}::${key}`. | Tanpa ini dua tab menu sama berbagi search/sort/page/page size. Satu perubahan menutup semua pemakai. |
| D9 | `list-query-memory` di-key `${tabId}::${path}` (fallback per path), mengabaikan `_tab` saat cek query kosong, dan membawa `_tab` saat restore. | Tanpa ini sidebar di tab A memulihkan filter tab B, atau restore tidak pernah jalan karena query selalu berisi `_tab`. |
| D10 | Batas **10 tab** (`MAX_TABS`); KeepAlive `max: 12`. | Instance tab tertutup tidak bisa dikeluarkan dari cache (R4); batas menjaga memori dan jumlah watcher aktif. Saat batas tercapai, open-new-tab menampilkan toast dan tidak membuat tab. |

## 3. Arsitektur

### 3.1 Identitas tab dan `_tab`

```ts
// app/stores/tabs.ts
export interface AppTab {
  id: string        // unik per tab; tab pertama: `t${hash(path)}`, lainnya: id acak pendek
  gen: number       // naik setiap tab berpindah modul (matched[0].path berubah)
  module: string    // matched[0].path terakhir, untuk mendeteksi perpindahan modul
  fullPath: string  // URL terakhir tab, termasuk query dan `_tab`
  path: string      // path tanpa query
}
// label & icon TIDAK disimpan: diturunkan dari nav map (computed) saat render
```

Contoh dua tab menu sama:

```
/tenants/leave/requests?status=pending&_tab=k3f9a
/tenants/leave/requests?status=approved&_tab=p81zc
```

`useListFilters` sudah mempertahankan query key asing, jadi `_tab` tidak hilang saat Apply/Preset/Reset filter.

`hash` = hash string pendek non-kriptografis (mis. FNV-1a base36), dipakai di server dan client.

### 3.2 Sinkronisasi router — `app/plugins/app-tabs.client.ts`

```ts
router.beforeEach((to) => {
  if (!isTabRoute(to) || to.query._tab) return
  const id = tabs.activeId ?? firstTabId(to.path)   // `t${hash(path)}`
  return { path: to.path, query: { ...to.query, _tab: id }, hash: to.hash, replace: true }
})

router.afterEach((to, _from, failure) => {
  if (failure || !isTabRoute(to)) return
  tabs.syncFromRoute(to)
})
```

`isTabRoute(to)`: path diawali `/platform`, `/tenants`, `/ess`, `/notifications`, `/core-hr`, dan **bukan** `/go/*`, dan `meta.tabs !== false`.

Hidrasi SSR: halaman pertama dirender server tanpa `_tab`. Plugin client saat init memanggil `router.replace` dengan `_tab = firstTabId(path)` (atau ID tab aktif hasil restore bila path-nya cocok). Key top-level sama di kedua render (D4), jadi tidak ada remount.

Aturan `syncFromRoute(to)`:

1. `_tab` cocok dengan tab yang dikenal → aktifkan, perbarui `fullPath`/`path`. Bila `matched[0].path` ≠ `tab.module` → `gen++`, perbarui `module`.
2. Belum ada tab sama sekali → buat tab dengan ID dari `_tab`.
3. `_tab` tidak dikenal (back/forward ke URL tab yang sudah ditutup, URL dibagikan orang lain): **tulis ulang ke tab aktif** (`router.replace` dengan `_tab = activeId`, `gen++`). Tidak membuat tab baru diam-diam. Bila tidak ada tab aktif → kasus 2.

Aksi tab:

- `openInNewTab(fullPath)`: bila `tabs.length >= MAX_TABS` → toast, selesai. Selain itu buat tab background (`id` acak, `gen` 0), `fullPath` = target + `_tab=id`. Route aktif tidak berubah.
- `activate(id)`: `router.push(tab.fullPath)`.
- `close(id)`: hapus tab, hapus `page-state` dan `list-query-memory` berprefix `id::`. Bila yang ditutup tab aktif → aktifkan tetangga (kanan, lalu kiri).
- `closeOthers(id)`, `closeAll()` (lalu satu tab baru untuk home persona).
- `reloadTab(id)`: `gen++` lalu `router.replace` — memaksa remount bersih tanpa reload aplikasi.

### 3.3 KeepAlive di level top

```ts
// app/utils/pageKey.ts — fungsi stabil, sesuai aturan R1
export function pageKeyByTab(route: RouteLocationNormalizedLoaded): string {
  const id = (route.query._tab as string | undefined) ?? firstTabId(route.path)
  const tab = useTabsStore().byId(id)
  return `${id}:${tab?.gen ?? 0}`
}
```

```vue
<!-- app/app.vue -->
<NuxtPage :keepalive="{ max: 12 }" :page-key="pageKeyByTab" />
```

- Satu instance penuh (wrapper + child aktif) per tab. Pindah tab = deactivate instance lama, activate instance target.
- Navigasi dalam modul yang sama di tab yang sama mempertahankan key → wrapper tetap, inner `NuxtPage` (by-path) me-remount child seperti sekarang.
- Pindah modul dalam tab yang sama menaikkan `gen` → key baru → instance baru. Instance lama tergeser LRU. Kembali ke modul lama juga menaikkan `gen`, sehingga tidak pernah mengaktifkan instance basi (R5) dan tidak pernah ada satu key untuk dua tipe komponen.
- `gen` dibaca dari store di dalam fungsi key; karena `syncFromRoute` jalan di `afterEach`, spike Fase 0 wajib memastikan key sudah memakai `gen` baru pada render pertama route baru. Bila tidak, naikkan `gen` di `beforeEach` (perbandingan `to.matched[0].path` vs `tab.module`).

Inner wrapper: **tidak berubah** selain 8 wrapper `pageKeyByFullPath` → `pageKeyByPath` (§11).

### 3.4 Isolasi data per tab

- Halaman ter-cache tidak di-unmount; fetch yang berjalan selesai ke instance tab itu.
- `RouteProvider` memberi snapshot route per instance, jadi `useRoute()` di tab non-aktif tidak ikut berubah.
- **Syarat keras:** key `useAsyncData` untuk data yang bergantung pada record/query tidak boleh statis. Dua instance dengan key yang sama berbagi satu ref data (Nuxt 4). Audit di §11.
- **Syarat keras (D8):** `usePageState` membaca `tabId` dari `useRoute().query._tab` dengan fallback `firstTabId(route.path)`. State tab baru mulai dari default (tidak menyalin tab asal).

### 3.5 Interaksi dengan `list-query-memory`

- `app-tabs.client.ts` terdaftar sebelum `list-query-memory.client.ts` (urutan alfabet). Redirect injeksi `_tab` memulai ulang navigasi; pada putaran kedua query berisi `_tab` sehingga tidak "kosong". Jangan bergantung pada urutan: cek "kosong" mengabaikan `_tab`, dan hasil restore menyertakan `_tab` dari `to.query`.
- Open-in-new-tab dari sidebar (URL tanpa query) untuk path yang pernah dibuka: tab baru memakai fallback memori per path (filter terakhir), konsisten dengan perilaku sekarang.

### 3.6 Perilaku halaman ter-cache

Halaman yang sedang tidak aktif tetap hidup: watcher, timer, dan listener tetap berjalan.

- **Timer:** pindahkan start/stop ke `onActivated`/`onDeactivated` (tetap bersihkan di unmount): `core-hr/data-operations.vue`, `ess/attendance.vue`. Aturan ini ditambahkan ke `CLAUDE.md`.
- **Listener `window`/`document`** (keydown, resize, scroll) di halaman: harus dilepas saat deactivated, kalau tidak shortcut halaman tab lain ikut terpicu. Audit lewat grep `addEventListener`/`useEventListener` di `app/pages` (Fase 3).
- **Overlay** (`UModal`, `USlideover`) yang terbuka saat pindah tab: teleport ke body tetap tampil. Tutup overlay saat `onDeactivated`, atau tolak pindah tab saat ada overlay terbuka. Validasi di spike.
- **Scroll:** posisi scroll body panel tersimpan karena DOM tidak dihapus; pastikan `scrollBehavior` router tidak me-reset ke atas saat aktivasi tab.

## 4. Siklus hidup tab

| Aksi | Perilaku |
|---|---|
| Load pertama | Satu tab `t${hash(path)}`; `_tab` disuntik dengan `replace`. |
| Klik menu sidebar / link biasa | Perbarui tab aktif; `gen++` bila pindah modul. |
| Ctrl/Cmd-click (dan middle-click, §15 Q2) link sidebar | Tab baru di background. |
| Tombol `+` | Tab baru untuk home persona (`/platform`, `/tenants`, atau `/ess`), langsung aktif. |
| Klik tab | `router.push(tab.fullPath)`; middleware auth berjalan. |
| Ubah filter | Query berubah, `_tab` tetap; tidak remount; composable filter refetch. |
| Tutup tab | Hapus tab + state berprefix ID; tetangga diaktifkan bila perlu. |
| Tutup tab terakhir | Satu tab baru untuk home persona. |
| Reload aplikasi | Daftar tab dipulihkan dari `sessionStorage`; tab aktif dari URL. Tab background baru di-mount saat diklik (state `usePageState` hilang; filter di URL tetap). |
| Back/Forward browser | Riwayat global. URL milik tab lain yang masih ada → tab itu aktif. URL milik tab yang sudah ditutup → ditulis ulang ke tab aktif (§3.2 aturan 3). |
| Ganti cabang / ganti tenant | Tab dihapus, storage dihapus, reload tanpa `_tab` (§9). |
| Logout / session habis | Tab dihapus, storage dihapus. |
| Batas 10 tab | Open-new-tab ditolak dengan toast. |

## 5. UI `AppTabsBar.vue`

- Dirender di `AppNavbar.vue`, tepat setelah `</UDashboardNavbar>`, dibungkus `<ClientOnly>` (R10).
- Karena `AppNavbar` ada per halaman, tiap instance tab punya salinan strip sendiri. Posisi scroll horizontal strip disimpan di store dan diterapkan saat `onActivated`/mount; tab aktif selalu di-scroll ke tampilan.
- `/notifications/index` dan `/notifications/settings` perlu memakai `AppNavbar` (R8).
- Struktur: `role="tablist"`, tiap tab `role="tab"` + `aria-selected`, tombol close `aria-label` dari i18n.
- Elemen tab: ikon, label, tombol close, indikator aktif. Tooltip berisi ringkasan filter aktif agar dua tab menu sama bisa dibedakan.
- Interaksi: klik = switch; middle-click pada tab = close; context menu = Close / Close Others / Close All / Reload Tab; tombol `+`.
- Overflow: scroll horizontal (wheel + tombol kiri/kanan); keyboard `←`/`→`/`Home`/`End` di tablist.
- Tidak ada shortcut global Ctrl+T/Ctrl+W (dipakai browser).
- Semua teks UI lewat i18n en + id.
- Escape hatch `definePageMeta({ tabs: false })`.
- Tanpa pinned home tab.
- Tampilan di layar kecil / ESS: lihat §15 Q1.

## 6. Label & ikon dari sidebar

- `default.vue` mem-flatten `topLinks` + `bottomLinks` dengan `flattenNavItems` menjadi peta `path → { label, icon }` dan menyimpannya di store (`setNavMap`) lewat watcher `immediate`. Karena `topLinks` bergantung pada `t()`, peta ikut berganti saat bahasa berganti.
- Resolve via **longest-prefix match**: `/tenants/employee/123` memakai item `/tenants/employee`.
- Fallback: `route.meta.title` → label breadcrumb → `titleCase(segmen terakhir)`.
- Tab yang path-nya tidak ada di sidebar persona saat ini (mis. `/notifications`) memakai fallback.

## 7. Auth & authz

- Tidak ada perubahan backend. Semua tab memakai satu cookie session dan satu `useUserStore`.
- Switch tab memakai `router.push`, sehingga `auth.global.ts` menegakkan tier persona dan `meta.permissions` di setiap aktivasi.
- Saat restore, `pruneUnauthorized()` membuang tab yang tier-nya tidak cocok dengan `personaTier` atau `router.resolve(fullPath).meta.permissions` gagal `usePermissions().can()`. Prune dijalankan setelah `useUserStore` selesai hidrasi (tunggu `isAuthenticated` + permission termuat).
- Tab baru hanya bisa dibuka dari link yang terlihat di sidebar (sudah difilter permission/entitlement), lalu tetap divalidasi middleware saat diaktifkan.

## 8. Persistensi

- Key `app-tabs:v1:${userId}:${tenantId ?? 'platform'}`; nilai `{ tabs: [{ id, fullPath, path }], activeId }`. `gen`/`module` tidak disimpan (mulai 0 setelah reload).
- Ditulis lewat watcher store (debounce ringan).
- Saat init: baca storage → validasi `router.resolve` → `pruneUnauthorized` → sinkronkan dengan `_tab` di URL. Bila URL tidak punya `_tab` atau `_tab`-nya tidak ada di storage, URL saat ini menjadi tab aktif (ditambahkan bila belum ada).
- Tab background tidak di-mount/fetch sampai diaktifkan.

## 9. Reset saat ganti cabang / tenant

Tambahkan `resetTabs()` (hapus store + key storage) dan pemanggilnya di `app/stores/user.ts`:

- `switchBranch`, cabang sesi nyata: panggil `resetTabs()` setelah token baru diterima dan sebelum `reloadNuxtApp`; buang `_tab` (selain `branch_id`) dari query path reload.
- `switchBranch`, cabang sesi mock: `resetTabs()` lalu `router.replace` ke path saat ini tanpa `_tab` (tanpa reload; cache KeepAlive lama tergeser LRU).
- `switchTenant`: `resetTabs()` sebelum `reloadNuxtApp` (key storage tenant baru memang berbeda, reset ini membersihkan key tenant lama).
- `logout`: `resetTabs()` di jalur sign-out lokal.

Hindari import siklik store user ↔ store tab: `resetTabs` berupa fungsi utilitas yang hanya menyentuh `sessionStorage` + `useTabsStore` dan dipanggil secara lazy di dalam aksi.

## 10. Daftar file

**Baru**

| File | Isi |
|---|---|
| `app/stores/tabs.ts` | State tab, `AppTab`, `MAX_TABS`, `syncFromRoute`, `openInNewTab`, `activate`, `close*`, `reloadTab`, `setNavMap`, `resolveMeta(path)`, persistensi, `pruneUnauthorized`. |
| `app/utils/tabs.ts` | `firstTabId(path)`, `hash`, `isTabRoute(route)`, `resetTabs()`, `stripTabQuery(query)`. |
| `app/components/AppTabsBar.vue` | UI strip, context menu, keyboard, overflow, scroll tersimpan. |
| `app/plugins/app-tabs.client.ts` | `beforeEach` injeksi `_tab`, `afterEach` sinkronisasi, restore storage + replace saat init. |
| `i18n/locales/{en,id}` (key `tabs.*`) | Teks UI strip tab (close, close others, close all, reload, batas tab). |

**Diubah**

| File | Perubahan |
|---|---|
| `app/app.vue` | `<NuxtPage :keepalive="{ max: 12 }" :page-key="pageKeyByTab" />`. |
| `app/utils/pageKey.ts` | Tambah `pageKeyByTab`. |
| `app/components/AppNavbar.vue` | `<ClientOnly><AppTabsBar v-if="showTabs" /></ClientOnly>` di bawah navbar. |
| `app/layouts/default.vue` | Bangun nav map; intercept Ctrl/Cmd-click (+ middle-click bila Q2 = ya) pada link sidebar untuk open-in-new-tab. |
| 8 wrapper `pageKeyByFullPath` → `pageKeyByPath` | `tenants/recruitment`, `performance`, `payroll`, `core-hr`, `settings`, `platform/access`, `billing`, `entitlements`. Sebelum mengganti, cek child page yang membaca `route.query` hanya sekali di setup (recruitment 1 file, performance 2, payroll 3, platform/access 1) — harus diubah ke `watch`/computed. |
| `app/composables/usePageState.ts` | Key per tab (D8) + `clearPageState(tabId)`. Signature publik tetap. |
| `app/plugins/list-query-memory.client.ts` | Memori per `${tabId}::${path}` + fallback per path; abaikan `_tab` saat cek kosong; bawa `_tab` saat restore; `clearQueryMemory(tabId)`. |
| `app/stores/user.ts` | Panggil `resetTabs()` di `switchBranch`, `switchTenant`, `logout` (§9). |
| `app/pages/notifications/index.vue`, `settings.vue` | Pakai `AppNavbar`. |
| `app/pages/tenants/core-hr/data-operations.vue`, `app/pages/ess/attendance.vue` | Timer pause/resume di `onDeactivated`/`onActivated`. |
| `app/pages/tenants/employee/[id].vue` | Key async ber-identitas untuk 4 fetch (lihat audit). |
| `CLAUDE.md` (backoffice) | Catatan: halaman bisa di-cache per tab — state lewat `usePageState`; timer/listener global wajib pause di `onDeactivated`; key `useAsyncData` untuk data per record/query wajib ber-identitas. |

**Audit key async (dicek ulang 2026-12-07)**

| Halaman | Status |
|---|---|
| `tenants/employee/[id].vue` — `core-hr-employee-detail`, `-reporting-line`, `-account`, `-account-permissions` | **Masih key statis.** Ubah ke getter, mis. `() => \`core-hr-employee-detail-${employeeId.value}\`` (dua yang terakhir: berbasis `employee.value?.userId`). `access-users` boleh statis. |
| Halaman detail lain yang tercatat di revisi 1 (`rotation-simulations/[id]`, `working-time/[id]`, `mutasi/[id]`, `performance/*/[id]`, `platform/tenants/[id]`, `salary/*`, `hr-setting/*-[id]`) | Aman per revisi 1. Ulang grep `useAsyncData\('` dengan string literal di Fase 3 untuk menangkap halaman yang ditambahkan sesudahnya. |
| List composable | Aman (key berisi query); `page`/`perPage` aman setelah D8. |
| Key referensi bersama (`platform-users`, `access-roles`, `tenant-branches`, dll.) | Boleh statis. |

## 11. Fase implementasi

| Fase | Isi | Output |
|---|---|---|
| 0 | **Spike** di branch terpisah: `pageKeyByTab` + `keepalive` di `app.vue`, satu wrapper (`tenants/leave`) + satu detail (`employee/[id]`). Validasi: (a) `gen` sudah berlaku di render pertama route baru; (b) `pageTransition out-in` + KeepAlive tidak berkedip/hang; (c) hidrasi SSR tanpa remount; (d) overlay terbuka saat pindah tab; (e) memori setelah buka-tutup 30 tab (heap snapshot). | Keputusan final §3.3/§3.6; bila (b) gagal, matikan transition untuk perpindahan tab. |
| 1 | Store + utils + plugin + persistensi + prune + scoping `usePageState` & `list-query-memory` (D8, D9). | Tab bisa dibuat/diaktifkan lewat devtools; reload memulihkan; state tidak bocor. |
| 2 | `AppTabsBar` + `AppNavbar` + nav map + i18n + `/notifications` pakai `AppNavbar`. | Strip tampil dan bisa dipakai. |
| 3 | Open-in-new-tab, 8 wrapper → by-path, audit key async, timer & listener deactivated. | Dua tab menu sama terisolasi penuh. |
| 4 | Reset di `switchBranch`/`switchTenant`/`logout`, batas tab, back/forward tab tertutup, keyboard/overflow/mobile. | Edge case selesai. |
| 5 | `bun run lint`, `bun run typecheck`, uji manual §13; update `CLAUDE.md`. | Siap review. |

## 12. Risiko & mitigasi

| Risiko | Mitigasi |
|---|---|
| Key async statis membuat dua tab berbagi data | Audit §10; uji dua detail karyawan berbeda. |
| Instance tab tertutup tidak bisa dikeluarkan dari cache (R4) | `MAX_TABS` 10, `max` 12, timer di-pause; spike mengukur heap. |
| Instance basi saat kembali ke modul dalam satu tab (R5) | `gen` per tab di key. |
| Data list basi setelah create/edit | Tidak ada inner keepalive (R3); child tetap remount dalam satu tab. Tab background menampilkan data saat terakhir dilihat (perilaku tab browser) — tersedia "Reload Tab". |
| Page-key berupa arrow inline memicu loading bar macet | `pageKeyByTab` sebagai fungsi util (R1). |
| Filter berubah memicu remount | 8 wrapper by-fullPath diganti by-path. |
| `usePageState`/paging/sort bocor antar tab | D8; uji §13 no. 12. |
| `list-query-memory` salah tab / tidak jalan | D9; uji §13 no. 13. |
| Timer/listener halaman tab lain tetap jalan | §3.6; aturan baru di `CLAUDE.md`. |
| Hydration mismatch strip tab | `<ClientOnly>`; ID tab pertama deterministik. |
| Tab dari user/tenant lain muncul setelah login ulang | Key storage per user + tenant; reset di logout/switch. |
| `UDashboardPanel` header pecah karena baris tambahan | Uji di beberapa modul; strip di dalam `#header`. |
| `pageTransition out-in` + KeepAlive | Spike (b). |
| Unsaved form hilang saat tab ditutup | Di luar cakupan v1. |

## 13. Skenario uji / definition of done

1. Buka dua tab Leave Request dengan status berbeda → filter, data, dan scroll masing-masing tetap.
2. Trigger fetch di tab A, pindah ke tab B sebelum selesai → hasil masuk ke tab A.
3. Reload saat multi-tab → daftar tab pulih, tab aktif benar; tab background di-mount saat diklik dengan filter dari URL.
4. Ganti cabang dan ganti tenant → semua tab hilang, satu tab untuk halaman saat ini dengan data baru, URL tanpa `_tab` lama.
5. Ctrl/Cmd-click sidebar → tab baru di background; klik biasa → tab aktif berganti konten.
6. Filter Apply/Preset/Reset → tidak remount, `_tab` tetap.
7. Dua detail karyawan berbeda → data tidak tertukar.
8. Permission dicabut / tier berubah → tab terkait hilang saat restore/aktivasi.
9. Close / Close Others / Close All / tab terakhir / Reload Tab.
10. Keyboard dan overflow pada viewport sempit.
11. `bun run lint` dan `bun run typecheck` bersih.
12. Dua tab Leave Request: ubah search, sort, halaman, page size di tab A → tab B tidak berubah.
13. Di tab A set filter, pindah modul lewat sidebar, kembali lewat sidebar → filter tab A pulih; `_tab` tetap.
14. Tutup tab → entri `page-state` dan memori query milik tab itu terhapus.
15. Tab A: Leave → Employee → Leave → halaman Leave dimuat segar (bukan instance lama).
16. List → create → simpan → kembali ke list dalam tab yang sama → data baru tampil.
17. Ganti bahasa → label semua tab ikut berganti; tidak ada loading bar yang macet.
18. Buka Data Operations di tab A, pindah ke tab B → polling berhenti (cek network); kembali ke A → polling lanjut.
19. Back browser ke URL tab yang sudah ditutup → tidak muncul tab baru; konten tampil di tab aktif.
20. Buka tab ke-11 → toast batas, tidak ada tab baru.
21. Logout lalu login sebagai user lain di tab browser yang sama → tidak ada tab user sebelumnya.

## 14. Keterbatasan

- **Back/Forward browser global**, bukan per tab (satu Vue Router). Riwayat per tab ditunda.
- **Duplikat URL identik** (path + query sama) tetap dua tab bila dibuka eksplisit sebagai tab baru; tidak ada dedup otomatis.
- **State `usePageState` tab background hilang saat reload aplikasi**; filter di URL tetap.
- **Instance tab tertutup tetap di memori** sampai tergeser LRU (R4).
- **Unsaved form guard** saat menutup tab belum termasuk v1.

## 15. Pertanyaan terbuka (sudah diputuskan saat implementasi)

| # | Pertanyaan | Rekomendasi |
|---|---|---|
| Q1 | Strip tab di layar kecil (< `lg`) dan di ESS (termasuk PWA terpasang dengan bottom nav)? | **Diputuskan:** disembunyikan di bawah `lg` (`max-lg:hidden`), termasuk ESS mobile; di desktop ESS tetap tampil. |
| Q2 | Middle-click link sidebar: buka tab app (intercept) atau tetap buka tab browser asli? | **Diputuskan:** middle-click dan Shift-click tetap perilaku browser; Ctrl/Cmd-click pada link sidebar membuka tab app di background. Context menu "Open in new tab" pada link sidebar tidak dibuat (menu klik kanan browser tetap). |
| Q3 | Batas tab 10 cukup? | **Diputuskan:** 10 (`MAX_TABS`), KeepAlive `max` 12; ditinjau ulang setelah ukur heap. |

## 16. Referensi kode

- `app/app.vue` — `NuxtPage` global.
- `app/utils/pageKey.ts` — fungsi page-key stabil (`ce6711e`).
- `app/layouts/default.vue` — sidebar, `topLinks`/`bottomLinks`, `flattenNavItems`, `isEssView`.
- `app/components/AppNavbar.vue` — titik integrasi strip.
- `app/composables/useListFilters.ts`, `usePageState.ts`, `useRememberedQuery.ts`; `app/plugins/list-query-memory.client.ts`.
- `app/components/AppDataTable.vue`, `AppListPage.vue` — `persist-key`.
- `app/stores/user.ts` — `switchTenant` (:710), `switchBranch` (:744), `logout` (:800).
- `app/middleware/auth.global.ts` — auth/authz per navigasi.
- `node_modules/nuxt/dist/pages/runtime/page.js:92-171` — key, KeepAlive, `PageRouteProvider` bernama per komponen.
- `node_modules/nuxt/dist/app/components/route-provider.js` — snapshot route per instance.
