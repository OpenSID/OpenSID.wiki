## Langkah install mempergunakan unduhan script
Panduan berikut ini memberi langkah menginstall OpenSID dengan mengunduh script OpenSID dari repository di Github. Langkah-langkah di bawah dapat dipakai untuk menginstall OpenSID pada sistem operasi Windows, Linux ataupun Apple Mac.

### 1. Siapkan Server
https://github.com/OpenSID/OpenSID/wiki/Persiapan-Install-OpenSID

### 2. Unduh Script OpenSID

Release OpenSID Umum dapat diunduh dari laman release di https://github.com/opensid/opensid/releases.

Release OpenSID Premium dapat diunduh dari laman release di https://github.com/OpenSID/rilis-premium/releases.

Untuk mengunduh dan memasang OpenSID ikuti [Panduan Unduh script OpenSID](Unduh-script-OpenSID).

### 3. Buat Database Kosong

Buat database kosong MySql mempergunakan perangkat phpmyadmin yang tersedia di server anda.

Catat nama database, nama user and password yang anda pergunakan.
Untuk membuat database Mysql lihat langkah [Membuat Database SID](https://github.com/OpenSID/OpenSID/wiki/Membuat-Database).

### 4. Membuat Folder Desa
Pada tahap ini, folder desa akan dibuat otomatis hanya dengan mengakses halaman website / domain utama. Setelah folder desa dibuat, akan tampil halaman berikut :
![error 1](https://user-images.githubusercontent.com/57283157/171181514-b24df28e-6ef9-4bbb-8393-1e872f589a96.png)

### 5. Konfigurasi database
Buka file **desa/config/database.php**, dan ubah file ini dengan memasukkan nama database, nama user database dan password yang anda gunakan diserver (Point 3).
![setting db](https://user-images.githubusercontent.com/57283157/171182170-0e867d35-88b7-4380-95a8-8a8993603f7b.png)


### 6. Migrasi DataAwal
Setelah proses 1 - 5 selesai, lakukan refresh halaman website anda. Proses migrasi penambahan data awal akan dilakukan secara otomatis, tunggu hingga selesai. Setelah semua proses seeder selesai, akan di arahkan ke halaman berikut : 
![tampil 1](https://user-images.githubusercontent.com/57283157/171181987-6e7c3139-d098-4b7a-b991-92ea7f9754cf.png)

### 7. Ganti Password Standar
Buka halaman http://localhost/index.php/siteman untuk akses pertama kali, dengan menggunakan username dan password login standar berikut:
```
    Username: admin
    Password: sid304
```
Setelah klik Masuk/Login maka sistem akan meminta anda untuk membuat password baru dengan format _(kombinasi huruf besar, huruf kecil, karakter, angka)_
**Contoh : Adm1nistr@tor**

Sebelum melanjutkan, anda akan di arahkan untuk mengganti username dan password standar untuk keamanan.

# Video Tutorial
Untuk lebih jelasnya, bisa simak video berikut : 
1. https://www.youtube.com/watch?v=R2-vCJisOPY
2. https://www.youtube.com/watch?v=vF5kssyo1zk

Catatan: 
* Proses intalasi dengan cara ini hanya berlaku di OpenSID Premium dengan versi v22.06-premium atau OpenSID Umum dengan versi v23.01. 
* Pastikan database yang digunakan adalah database kosong.

***
## Langkah install mempergunakan unduhan installer
![Cara Praktis Instal OpenSID Offline Terbaru](https://github.com/OpenSID/OpenSID/assets/45189822/3705a605-6c7c-4057-9f62-9df96b6e0765)

Panduan berikut ini adalah langkah menginstall OpenSID dengan mengunduh installer. Installer tersebut merupakan gabungan dari laragon-wamp versi 4.0 php 4.7 dan mariaDB 10.5 dengan OpenSID umum versi 2306.0.0 
Langkah-langkah di bawah ini hanya dipakai untuk menginstall OpenSID pada sistem operasi Windows.

### 1. Siapkan Installer
Unduh OpenSID v-2306.0.0.exe di https://drive.google.com/file/d/1yxj90vWPNOV56Rdr8n50hRVYu7XJY6l9/view?usp=sharing

### 2. Video tutorial
 Cara instalasinya dapat dilihat pada https://www.youtube.com/watch?v=pPiTSddK744&t=25s