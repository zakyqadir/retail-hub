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

## Terbuka

- Gerbang password `admin123` di-hardcode di `index.html` — hanya kosmetik. Kalau portal memuat link internal,
  tutup dengan Cloudflare Access (butuh keputusan user).
- `config.json` di repo tidak lagi dibaca halaman (sumber daftar aplikasi = GAS `CLOUD_SYNC_URL`). Kandidat dihapus.
