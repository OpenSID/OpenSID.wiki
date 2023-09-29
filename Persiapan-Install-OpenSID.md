Berikut ini adalah perkiraan persyaratan sistem yg dibutuhkan untuk menggunakan OpenSID. Jika anda memiliki kurang dari persyaratan minimum, anda tidak akan dapat menginstal OpenSID dengan benar.

## **Perangkat Lunak**
Untuk menjalankan OpenSID diperlukan spesifikasi minimal perangkat lunak yakni sbb:
- [x] Minimal PHP versi 7.4 dan extension yang diperlukan.
      > Belum support PHP 8
- [x] Minimal MySQL 5.6.5 (2012-04-10, Milestone 8); diperlukan untuk memungkinkan adanya beberapa kolom berisi TIMESTAMP pada suatu tabel.
    > Untuk pengguna linux, install: php-gd
    > Belum support MySQL 8
- [x] Berjalan Optimal pada MySQL 5.7.x atau MariaDB 10.3.x (seperti situs https://demosid.opendesa.id dan https://berputar.opendesa.id )
- [x] Web Server (Apache, Nginx, IIS, Litespeed)

Untuk memudahkan, kebanyakan pengguna SID umumnya memakai [XAMPP](https://www.apachefriends.org/download.html) untuk menyiapkan server yang dibutuhkan.

## **PHP Extension**
Selain versi PHP yg digunakan, perlu juga dilakukan penyesuaian PHP Extension sebelum atau sesudah menginstal OpenSID agar berjalan normal. Adapun PHP Extension yg perlu diaktifkan yakni sbb :
- [x] curl
- [x] fileinfo	
- [x] gd	
- [x] iconv	
- [x] json	
- [x] mbstring	
- [x] mysqli	
- [x] mysqlnd	
- [x] tidy	
- [x] zip
- [x] xml

![php-extension-cpanel](https://user-images.githubusercontent.com/57283157/98257461-49ef6e80-1fb2-11eb-8535-100248bfd225.JPG)

Jika aplikasi sudah terinstal, untuk melihat PHP Extension yg tidak aktif dengan cara  yakni sbb :
1. Login / Masuk ke OpenSID
2. Pilih menu Pengaturan > Info Sistem > Kebutuhan Sistem

![php-extension-opensid](https://user-images.githubusercontent.com/57283157/98254317-b9635f00-1fae-11eb-8e21-ea2c65b22f7a.JPG)
 
Adapun PHP Extension yg perlu dinonaktifkan yakni sbb :
- [x] sqllite3

## **Lainnya**
Pengaturan lain yg jg diperlukan untuk menggunakan OpenSID selain di atas yakni sbb:
- [x] force https, pakai .htaccess bawaan OpenSID (versi online)