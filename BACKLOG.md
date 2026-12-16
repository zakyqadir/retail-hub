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

### FEAT-002 — Login admin: User ID + Password, diverifikasi ke core_employee_master (TODO)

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

## Terbuka

- ~~Gerbang password `admin123` di-hardcode~~ digantikan FEAT-002. Kalau portal memuat link internal
  dan mau lapis jaringan, tetap bisa ditutup Cloudflare Access (butuh keputusan user).
- `config.json` di repo tidak lagi dibaca halaman (sumber daftar aplikasi = GAS `CLOUD_SYNC_URL`). Kandidat dihapus.
