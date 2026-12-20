# MiraTrade — Website Edukasi + Simulator Demo

Website statis versi baru MiraTrade (20 Des 2026): yang dijual hanya
**kelas edukasi strategi GRID + simulator demo uang virtual**.
Tidak ada klaim bot live, koneksi broker/akun real, janji hasil, atau
pengelolaan dana. Website lama (miratrade.web.id) tidak diubah oleh
folder ini.

## Isi folder

- `index.html` — halaman mandiri (CSS inline, tanpa dependensi eksternal)
- `assets/logo-miratrade.jpg` — logo asli pengguna, dipakai apa adanya

Section: Hero, Tentang, Konsep GRID, Simulator Demo, Chart Edukasi,
Kurikulum, Harga (`id="harga"`), Syarat Langganan & Refund, FAQ +
disclaimer risiko, Kontak (WA 0821 4044 2252).

Harga paket edukasi: Basic GRATIS bulan pertama (normal Rp309.000),
Advanced Rp590.000/bln, Pro Rp1.590.000/bln. CTA ke simulator demo
https://miratrade.biz.id/?install=1.

## Cara deploy ke Vercel (dilakukan pengguna)

Pilihan A — repo GitHub baru (disarankan, mirip website lama):
1. Buat repo baru di GitHub, misalnya `miratrade-edukasi-website`.
2. Upload isi folder ini (`index.html` + folder `assets/`) ke repo.
3. Di Vercel: Add New → Project → import repo tersebut.
   Framework Preset: **Other**. Root Directory: `./`.
   Build Command: kosongkan. Output Directory: kosongkan/`./`.
4. Deploy, lalu pasang domain yang diinginkan di
   Project → Settings → Domains.

Pilihan B — drag & drop:
1. Buka vercel.com → Add New → Project → deploy folder ini langsung
   (Vercel CLI: `vercel deploy` dari dalam folder ini juga bisa).

## Setelah live

- Cek halaman harga bisa dibuka langsung: `https://<domain>/#harga`.
- Baru setelah website edukasi live (dan aplikasi benar-benar mode
  simulasi demo untuk pelanggan berbayar), ajukan ulang payment
  gateway dengan deskripsi sesuai produk edukasi/simulasi ini.
- Jangan arahkan domain lama miratrade.web.id ke site ini sebelum
  pengguna memutuskan mengganti website lama.
