## Langkah install mempergunakan unduhan script
Panduan berikut ini memberi langkah menginstall OpenSID dengan mengunduh script OpenSID dari repository di Github. Langkah-langkah di bawah dapat dipakai untuk menginstall OpenSID pada sistem operasi Windows, Linux ataupun Apple Mac.

### 1. Siapkan Server
https://github.com/OpenSID/OpenSID/wiki/Persiapan-Install-OpenSID

### 2. Unduh Script OpenSID

Release OpenSID Umum dapat diunduh dari laman release di https://github.com/opensid/opensid/releases.

Release OpenSID Umum dapat diunduh dari laman release di https://github.com/OpenSID/rilis-premium/releases.

Untuk mengunduh dan memasang OpenSID ikuti [Panduan Unduh script OpenSID](Unduh-script-OpenSID).

### 3. Buat Database SID

Buat database Mysql mempergunakan perangkat phpmyadmin yang tersedia di server XAMPP anda.

Catat nama database, nama user and password yang anda pergunakan.
Untuk membuat database Mysql lihat langkah [Membuat Database SID](https://github.com/OpenSID/OpenSID/wiki/Membuat-Database).

### 6. Konfigurasi database
Buka file **desa/config/database.php**, dan ubah file ini dengan memasukkan nama database, nama user database dan password yang anda gunakan diserver.

### 7. Migrasi DataAwal
Setelah proses 1 - 6 selesai, lakukan refresh halaman website anda atau kunjungi http://localhost/index.php/. Proses migrasi penambahan data awal akan dilakukan secara otomatis, tunggu hingga selesai.

### 8. Ganti Password Standar
Buka halaman http://localhost/index.php/siteman untuk akses pertama kali, dengan menggunakan username dan password login standar berikut:
```
    Username: admin
    Password: sid304
```

Sebelum melanjutkan, anda akan di arahkan untuk mengganti username dan password standar untuk keamanan.

# Video Tutorial
Untuk lebih jelasnya, bisa simak video berikut : https://www.youtube.com/watch?v=R2-vCJisOPY

Catatan: 
* Proses intalasi dengan cara ini hanya berlaku di OpenSID Premium dengan versi v22.06-premium atau OpenSID Umum dengan versi v23.01. 