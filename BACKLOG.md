# BACKLOG — retail-hub

Portal akses aplikasi toko. Situs statis (index.html) di GitHub Pages.
Konvensi: entri `FEAT-` / `REV-` / `BUG-` ditulis **sebelum** kode, status `TODO` → `DONE`.

## FEAT

### FEAT-001 — Pindah ke domain retailhub.mataharijakarta.cloud (DONE)

- Tujuan: portal diakses lewat domain sendiri, bukan `zakyqadir.github.io/retail-hub/`.
- Perubahan:
  - `CNAME` = `retailhub.mataharijakarta.cloud` (dipakai GitHub Pages untuk custom domain, build type `legacy`).
  - GitHub Pages setting: `cname=retailhub.mataharijakarta.cloud`, `https_enforced=true` (via `gh api`).
- DNS (di luar repo, Cloudflare zona `mataharijakarta.cloud`):
  - CNAME `retailhub` → `zakyqadir.github.io`, **proxy OFF** saat provisioning sertifikat.
  - Wajib record eksplisit: zona punya wildcard `*` → Vercel, jadi subdomain baru nyasar ke Vercel tanpa record ini.
- Verifikasi (5 Des 2026, 11:47 WIB): DoH CNAME → `zakyqadir.github.io.`; `curl --resolve` → **200**;
  cert Let's Encrypt `CN=retailhub.mataharijakarta.cloud`, valid s/d 5 Mar 2027; `http://` → 301; HTTPS enforced.
  Catatan: `PUT /pages` dengan `cname` gagal `404 The certificate does not exist yet` sampai build ulang
  dipicu (`POST /pages/builds`) — set `https_enforced` setelah cert terbit.

### FEAT-002 — Login admin: User ID + Password, diverifikasi ke core_employee_master (DONE)

- Permintaan user (16 Des 2026): hanya ID `m223247` yang bisa masuk Mode Admin; tiap klik Admin
  harus memunculkan popup minta username + password (tidak ada sesi admin tanpa login).
- Perubahan `index.html`:
  - Modal Admin: dua field — User ID & Password (copy baru English), error pesan seragam.
  - `handleLogin()` async → `POST https://backend.mataharijakarta.cloud/hub/api/portal-admin`
    (JSON `{username,password}`) — verifikasi password contre `core_employee_master` (sha256)
    dilakukan SERVER-SIDE di hub FastAPI; anon key TIDAK masuk halaman Pages.
  - Tombol header "Admin" selalu membuka popup (termasuk saat mode admin aktif = re-auth).
  - Restore admin dari sessionStorage DIHAPUS — reload halaman wajib login lagi.
- Batas yang disepakati: gate tetap level UI — GAS sync backend (`CLOUD_SYNC_URL`) tanpa auth;
  tutup total = Cloudflare Access (keputusan terpisah).
- Verifikasi (16 Des 2026 ~20:1x WIB, commit `0273eb3`, Pages build live ±40 dtk):
  - Uji backend via instance sementara :8029 (`HUB_ADMIN_IDS=M223247,ZZTEST32`): kredensial benar
    → `ok:true` (sha256 contre core_employee_master terbukti jalan), salah password → `ok:false`
    pesan seragam, NIK di luar allowlist → `ok:false` TANPA cek DB, body kosong aman.
    Preflight OPTIONS origin retailhub → 200 + ACAO; origin asing → 400. Baris ZZTEST32 DIHAPUS,
    verifikasi kosong.
  - Publik setelah restart main-hub (pid 13452, commit hub `553112e`): `POST /hub/api/portal-admin`
    → deny generik untuk M999999; ACAO hanya retailhub; preflight 200.
  - Browser nyata ke `retailhub.mataharijakarta.cloud`: klik Admin → popup dua field (User ID +
    Password, placeholder `admin123` hilang); submit m223247+password salah → pesan error tampil,
    admin tidak aktif, klik Admin lagi → popup muncul ulang dengan field kosong; nol error JS/CORS.
  - Jalur sukses login admin nyata = uji user sendiri (password m223247 tidak lewat agent).
    Catatan: uji E2E memakai 2 slot throttle `MAX_PER_NIK=8/10 mnt` untuk M223247.

### FEAT-003 — Opsi kartu Active/Inactive (DONE)

- Permintaan user (18 Des 2026): kartu aplikasi punya opsi status Active/Inactive;
  yang Inactive tetap tampil di portal tapi tidak bisa diklik.
- Perubahan `index.html`:
  - Modal Tambah/Ubah: select Status (Active/Inactive, default Active).
  - `renderApps()`: inactive → kartu sedikit redup + pill "Inactive", tombol
    "Buka Aplikasi" diganti span disabled (tanpa href, cursor-not-allowed);
    tombol admin (geser/edit/hapus) tetap jalan; pencarian tetap menemukan kartu.
  - Nilai lama `"Aktif"` dianggap Active; status ikut tersimpan ke localStorage
    + payload GAS (backend passthrough, tanpa perubahan).
- Verifikasi (18 Des 2026, Playwright lokal via http.server, fetch POST di-stub — GAS produksi
  tidak ditimpa): 16/16 PASS — legacy `"Aktif"` tetap ada link; kartu inactive tampil (redup +
  pill), tanpa `a[href]`, chip `aria-disabled` ditolak Playwright sbg "not enabled" dan
  force-click tidak navigasi; pencarian tetap menemukannya; modal menampilkan `inactive`,
  save → payload modules[].status benar + localStorage; 0 error JS.

## Terbuka

- ~~Gerbang password `admin123` di-hardcode~~ digantikan FEAT-002. Kalau portal memuat link internal
  dan mau lapis jaringan, tetap bisa ditutup Cloudflare Access (butuh keputusan user).
- `config.json` di repo tidak lagi dibaca halaman (sumber daftar aplikasi = GAS `CLOUD_SYNC_URL`). Kandidat dihapus.
