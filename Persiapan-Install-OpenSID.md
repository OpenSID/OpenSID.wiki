# Persiapan Install OpenSID
Berikut ini adalah perkiraan persyaratan sistem yg dibutuhkan untuk menggunakan OpenSID. Jika anda memiliki kurang dari persyaratan minimum, anda tidak akan dapat menginstal OpenSID dengan benar.

### **Perangkat Lunak**
Untuk menjalankan aplikasi OpenSID diperlukan spesifikasi minimal perangkat lunak yakni sbb:
* Minimal PHP 7.3 atau 7.x
* Apache 2.x
* Minimal MySQL 5.6.5 (2012-04-10, Milestone 8); diperlukan untuk memungkinkan adanya beberapa kolom berisi TIMESTAMP pada suatu tabel.

    > Untuk pengguna linux, install: php-gd

Untuk memudahkan, kebanyakan pengguna SID umumnya memakai XAMPP untuk menyiapkan server yang dibutuhkan.

### **PHP Extension**
Selain versi PHP yg digunakan, perlu juga dilakukan penyesuaian PHP Extension sebelum atau sesudah menginstal OpenSID agar aplikasi berjalan normal. Adapun PHP Extension yg perlu diaktifkan yakni sbb :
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

![php-extension](https://user-images.githubusercontent.com/57283157/98254317-b9635f00-1fae-11eb-8e21-ea2c65b22f7a.JPG)
 
Adapun PHP Extension yg perlu dinonaktifkan yakni sbb :
- [x] sqllite3