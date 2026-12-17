# CamProX+ Landing Page

Landing page statis untuk **CamProX+** (berdasarkan source CamProXPlus_Updated).

## Isi folder
- `index.html` — halaman utama
- `logo.png` / `logo-sm.png` — logo dari source app

## Deploy ke Vercel + custom domain

1. Buat repo GitHub (atau upload langsung di Vercel).
2. Import project di [vercel.com](https://vercel.com) → Framework Preset: **Other** (static).
3. Setelah deploy, buka **Settings → Domains** → Add domain kamu.
4. Di DNS provider domain:
   - **Apex** (`example.com`): Type **A**, Name `@`, Value = IP yang ditampilkan Vercel (sering `76.76.21.21`)
   - **www**: Type **CNAME**, Name `www`, Value = target CNAME dari dashboard Vercel
5. Tunggu propagasi DNS → status **Valid Configuration** → SSL otomatis.

## Kustomisasi cepat
- Ganti link tombol **Unduh APK** di `index.html` (cari `id="btn-download"` atau `href="#"` di section download).
- Ganti link Telegram.
- Ubah warna aksen di `:root` CSS (`--accent`, `--accent2`).

## Catatan
APK tidak ikut di ZIP source. Build APK dari source Android lalu host di GitHub Releases / Drive / Telegram, lalu tempel URL-nya di tombol download.
