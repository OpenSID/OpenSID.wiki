## Perhatian

Aplikasi ini telah mengubah SID 3.04 (versi unduhan sid.web.id 24 Mei 2016) dari CRI. Apabila anda ingin mendapatkan SID 3.04 asli dari CRI, bergabunglah dengan [sid.web.id](http://sid.web.id).

sid304-jms tidak memiliki installer Windows, seperti halnya release SID dari CRI di http://sid.web.id.

Panduan ini memberikan langkah manual, tanpa memakai fasilitas git. Pemakaian git akan ditambahkan pada panduan terpisah.

Langkah install:

1. Siapkan server
1. Download sid304-jms
1. Buat database SID
1. Siapkan file konfigurasi database
1. Import data awal

## 1. Siapkan server

Perangkat lunak yang diperlukan:
* PHP 5.x

Supaya konsisten dengan kebanyakan instalasi SID, dianjurkan memakai:
* Apache
* Mysql 5.x

Umumnya, untuk mudahnya, kebanyakan pengembang SID memakai XAMPP untuk menyiapkan server yang dibutuhkan. XAMPP untuk operating system anda dapat diunduh dari https://www.apachefriends.org/download.html. Ikutilah petunjuk XAMPP untuk menginstall.

## 2. Download sid304-jms

Untuk download SID inti, di https://github.com/eddieridwan/sid304-jms pilih cabang _master_. Untuk download contoh penerapan SID untuk desa, pilih cabang _desa_.

Klik tombol _Clone or download_ untuk mengunduh aplikasi dalam format file zip.

Bongkar file zip yang telah diunduh dan letakkan isinya di folder htdocs di server XAMPP anda.
## 3. Buat database SID

Buat database Mysql mempergunakan perangkat phpmyadmin yang tersedia di server XAMPP anda.

Catat nama database, nama user and password yang anda pergunakan.

## 4. Siapkan file konfigurasi database
Di folder htdocs/donjo-app/config, anda akan temukan file db_donjo.php.contoh. Copy file tersebut ke file db_donjo.php di folder yang sama.

Ubah db_donjo.php dengan memasukkan nama database, nama user database dan password yang anda catat di langkah 3 di atas.

## 5. Import data awal
Di folder htdocs ada file sid304_fixed.sql. File ini berisi data contoh untuk aplikasi SID. Import data awal ini ke dalam database anda mempergunakan perangkat phpmyadmin yang tersedia di server XAMPP anda.
