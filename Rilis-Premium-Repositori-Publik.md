### Langkah-langkah sebagai berikut : 
1. Clone repo beruptar (https://github.com/OpenSID/Berputar)
```
git clone https://github.com/OpenSID/Berputar.git
```

2. Sediakan rilis (premium) tag versi premium yang akan di rilis (yang sudah diobfuscate)

3. Buka folder project repo berputar, hapus semua file kecuali folder `.git`,`.github` dan `.ignore`.
![berputar](https://user-images.githubusercontent.com/57283157/165404699-d78837de-6fcc-4520-b53d-e985998d8ed6.png)

3. Buka folder project repo premium, dan copy semua file kecuali folder `.git` dan `.github` serta copy juga file `.github/workflows/deploy.yml` untuk proses deploy ke server berputar bisa jalan, ke folder project repo berputar.
![premium](https://user-images.githubusercontent.com/57283157/165404889-63dce6ae-578d-4578-973c-06e5472cf9f1.png)

4. Misalnya membuat rilis v22.05-premium. Jalankan perintah git berikut :
```
composer install --no-dev
php make_obfuscate.php
git add .
git commit -m "Rilis v[versi]-premium"
git tag v[versi]-premium
git push [remote] master
git push [remote] -uf tag v[versi]-premium
```
5. Buat rilis di https://github.com/OpenSID/Berputar/releases/new menggunakan tag yang sudah dibuat td atau jika belum membuat tag, bisa dibuat saat melakukan rilis menggunakan branch dengan update rilis terbaru.
6. Tambahkan catatan rilis.
7. Publish rilis.
8. Update situs demo https://berputar.opensid.or.id dengan rilis baru. Petunjuk mengupdate website demo ini ada di [[Memasang Demo di VPS]].
9. Umumkan rilis di Forum Pengguna dan Pegiat OpenSID di https://www.facebook.com/groups/OpenSID/
10. Lengkapi panduan untuk disesuaikan dengan perubahan di rilis baru
11. Buat posting di https://www.facebook.com/groups/OpenSID/, mengajak pegiat membuat installer Windows untuk rilis baru.