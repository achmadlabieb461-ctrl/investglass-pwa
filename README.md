# InvestGlass PWA

File siap deploy ke GitHub Pages:
- `index.html` — aplikasi (sudah terhubung ke manifest + service worker)
- `manifest.json`
- `sw.js`
- `icons/` — ikon 192, 512, maskable, Apple touch, dan favicon

Di GitHub: buat repository, unggah semua file ini ke root repository,
lalu Settings > Pages > Deploy from a branch > main / (root).
Data investasi tetap tersimpan lokal di browser (localStorage).
