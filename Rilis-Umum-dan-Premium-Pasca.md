## Pembekuan

Pembekuan branch dilakukan agar tidak ada lagi penambahan fitur baru, untuk rilis yang akan datang. Pembekuan branch ini dilakukan 2 hari sebelum rilis. Misalnya: 30 Agustus 2021 (krn jumlah hari 31 / 2 hari sebelum tgl 1 September 2021).

## Pengecekan
Pengecekan dilakukan saat branch dibekukan, dimana pengecekan perlu melibatkan sebanyak mungkin pengguna. Selalu usahakan memuat versi pra-rilis terkini di situs demo, dan ajak semua anggota komunitas OpenSID di https://www.facebook.com/groups/OpenSID/ untuk ikut mengujicoba dan melaporkan masalah yang ditemukan. Pengecekan dilakukan dengan mengecek semua perbaikan bugs dan penambahan fitur yg akan dirilis.

### Pengecekan Meliputi : 
1. Fitur yang ditambahkan.
2. Perbaikan bugs.
3. Proses migrasi.
Untuk pengecekan proses migrasi dilakukan uji coba menggunakan database desa betulan untuk rilis umum dan premium. Pastikan setting sql_mode MySQL dibuat strict semua lengkap.