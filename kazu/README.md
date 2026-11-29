# Kazu — PWA Offline + Dark Mode

## Jalankan
Service Worker hanya aktif melalui HTTPS atau `localhost` (bukan `file://`).

```bash
python -m http.server 4173
```

Buka http://localhost:4173 lalu tunggu halaman selesai dimuat sekali saat online.
Setelah Service Worker selesai install, halaman utama dan aset lokal tersedia offline.

## Install
- Android/desktop Chromium: gunakan menu Install app / Add to Home Screen.
- iPhone/iPad: buka di Safari → Share → Add to Home Screen.

## Offline behavior
- `sw.js` melakukan precache app shell (HTML, manifest, ikon).
- Navigasi memakai network-first dengan fallback ke HTML cache.
- Aset lokal dan CDN/font yang pernah dimuat disimpan ke cache runtime.
- Agar seluruh font dan ikon eksternal tersedia offline, buka app sekali saat online
  dan biarkan resource selesai dimuat.

## Dark mode
Tombol bulan/matahari di header mengganti tema. Pilihan disimpan di localStorage;
kunjungan pertama mengikuti preferensi sistem.

Catatan: Service Worker menyediakan offline caching, bukan push notification.
