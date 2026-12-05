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
- Verifikasi: DoH lookup + `curl --resolve retailhub.mataharijakarta.cloud:443:<ip>` → 200, sertifikat valid.

## Terbuka

- Gerbang password `admin123` di-hardcode di `index.html` — hanya kosmetik. Kalau portal memuat link internal,
  tutup dengan Cloudflare Access (butuh keputusan user).
- `config.json` di repo tidak lagi dibaca halaman (sumber daftar aplikasi = GAS `CLOUD_SYNC_URL`). Kandidat dihapus.
