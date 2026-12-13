# SewaBilik - PWA untuk telefon

Pakej ini ialah web app yang boleh dipasang di telefon (Android, iPhone, Huawei). Ia mesti dihoskan di alamat HTTPS supaya boleh dipasang.

## Fail
- `index.html` - aplikasi utama
- `manifest.webmanifest` - maklumat pemasangan (nama, ikon, warna)
- `sw.js` - service worker supaya app boleh dibuka tanpa internet
- `icons/` - ikon 192 px dan 512 px

## Cara hoskan (GitHub Pages, percuma)
1. Buat repo baharu di GitHub, contoh `sewabilik`.
2. Muat naik semua fail dalam pakej ini ke root repo (struktur folder kekal sama).
3. Pergi ke **Settings > Pages**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, kemudian Save.
4. Tunggu beberapa minit. Alamat akan jadi: `https://USERNAME.github.io/sewabilik/`

## Cara pasang di telefon
- **Android (Chrome):** buka alamat tadi. Tekan butang **Pasang app** di bawah skrin, atau menu tiga titik > **Pasang app** / **Tambah ke Skrin Utama**.
- **Huawei (Huawei Browser):** buka alamat tadi, tekan menu > **Tambah ke Skrin Utama**.
- **iPhone (Safari):** buka alamat tadi, tekan butang **Kongsi** > **Tambah ke Skrin Utama**.

Selepas dipasang, ikon SewaBilik akan muncul di skrin utama dan dibuka seperti app biasa.

## Kemas kini app
Setiap kali fail app diubah, tukar nombor versi dalam `sw.js` (contoh `sewabilik-v1` kepada `sewabilik-v2`) supaya telefon ambil versi baharu.

## Had prototaip
- Data disimpan dalam pelayar setiap telefon. Pengguna lain tidak akan nampak data anda.
- Tiada kata laluan. Log masuk hanya guna emel.
- Bayaran belum disambungkan. Perjanjian ialah draf dan belum disahkan peguam.
- Untuk digunakan sebenar, data perlu disimpan di pelayan (contoh Firebase).
