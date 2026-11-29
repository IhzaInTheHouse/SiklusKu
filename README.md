# Siklus Ku

Aplikasi web (PWA) pelacak haid: catat tanggal mulai dan selesai, lihat perkiraan haid berikutnya, ovulasi, dan masa subur di kalender, lalu tambahkan jadwalnya ke Google Calendar. Bisa dipakai offline dan dipasang di layar utama HP.

## Isi folder
- `index.html` aplikasinya
- `manifest.json` nama, warna, dan ikon aplikasi
- `sw.js` service worker untuk mode offline
- `icons/` logo dan maskot asisten (`asisten.png`), `logo.svg` logo vektor

## Pasang ke GitHub Pages
1. Buat repository baru, lalu upload SEMUA isi folder ini (bukan folder luarnya), termasuk folder `icons`.
2. Buka Settings > Pages, pilih branch `main`, folder `/ (root)`, lalu Save.
3. Buka alamat Pages-nya. Harus lewat https agar mode offline aktif.
4. Buka sekali saat online supaya semua file tersimpan. Setelah itu aplikasi jalan tanpa internet.

## Pasang di HP
Buka alamatnya di Chrome HP, lalu pilih menu titik tiga > Tambahkan ke layar utama (Install app).

## Jadi APK
Buka pwabuilder.com, tempel alamat Pages-mu, pilih Android, lalu download paketnya. Atau pakai Bubblewrap/Capacitor kalau mau lebih lengkap.

## Catatan
- Data tersimpan di `localStorage` browser perangkat, jadi tidak pindah antar perangkat.
- Tombol tambah ke Google Calendar butuh internet.
- Kartu Fun dan Tanya AI hanya muncul saat dibuka lewat Claude, dan tersembunyi di GitHub Pages. Kalau mau, buat server perantara untuk API key. Jangan taruh API key di `index.html`.
- Setelah mengubah file, naikkan angka `V` di `sw.js` (misalnya `siklus-ku-v2`) supaya pengguna mendapat versi baru.
- Perkiraan hanya estimasi, bukan alat medis atau KB.
