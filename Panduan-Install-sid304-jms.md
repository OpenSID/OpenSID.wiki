## Perhatian

Aplikasi ini telah mengubah SID 3.04 (versi berbagi teman2 https://www.facebook.com/groups/sisteminformasidesa/ tanggal 30 Mei 2016) dari CRI. Apabila anda ingin mendapatkan SID 3.04 asli dari CRI, bergabunglah dengan [sid.web.id](http://sid.web.id).

sid304-jms tidak memiliki installer Windows, seperti halnya release SID dari CRI di http://sid.web.id.

Panduan penggunaan SID yang dikeluarkan CRI dapat dilihat di https://drive.google.com/file/d/0B7LNzEl-w45qX0d4MWM0cE1WYmc/view. Panduan itu juga berisi petunjuk cara meng-install aplikasi SID. Panduan kami berikut ini tidak mengulangi informasi yang sudah dijelaskan di panduan CRI tersebut, tetapi hanya menjelaskan hal-hal yang berbeda.

Panduan berikut ini memberikan langkah manual, tanpa memakai fasilitas git. Pemakaian git akan ditambahkan pada panduan terpisah.

## Langkah install

1. Siapkan server
1. Download sid304-jms
1. Buat database SID
1. Siapkan file konfigurasi database
1. Import data awal

### 1. Siapkan server

Perangkat lunak yang diperlukan:
* PHP 5.x

Supaya konsisten dengan kebanyakan instalasi SID, dianjurkan memakai:
* Apache
* Mysql 5.x

Umumnya, untuk mudahnya, kebanyakan pengembang SID memakai XAMPP untuk menyiapkan server yang dibutuhkan. XAMPP untuk operating system anda dapat diunduh dari https://www.apachefriends.org/download.html. Ikutilah petunjuk XAMPP untuk menginstall.

### 2. Unduh sid304-jms

Release sid304-jms dapat diunduh dari laman release di https://github.com/eddieridwan/sid304-jms/releases. 

Tentunya anda juga bisa saja men-download commit mana saja yang diinginkan dari https://github.com/eddieridwan/sid304-jms. Tinggal pilih branch dan commit yang dibutuhkan, kemudian klik tombol _Clone or download_ untuk mengunduh aplikasi dalam format file zip.

Bongkar file zip yang telah diunduh dan letakkan isinya di folder _htdocs_ di server XAMPP anda.

### 3. Buat folder desa

Di direktori root di server anda (_htdocs_ kalau memakai XAMPP), disediakan folder <em>desa-contoh</em>. Buat folder _desa_ dan copy semua isi _desa-contoh_ ke folder _desa_. Folder _desa_ ini akan dipakai untuk menyimpan semua file yang diubah sesuai kebutuhan desa.

Untuk penjelasan struktur folder _desa_ lihat [Folder Desa](Folder-Desa).

### 4. Buat database SID

Buat database Mysql mempergunakan perangkat phpmyadmin yang tersedia di server XAMPP anda.

Catat nama database, nama user and password yang anda pergunakan.

### 5. Siapkan file konfigurasi database
Di folder _desa/config_, anda akan temukan file _database.php_. Ubah file ini dengan memasukkan nama database, nama user database dan password yang anda catat di langkah 3 di atas.

### 6. Import data awal
Di folder _htdocs_ ada file <em>sid304_contoh_[yyyymmdd].sql</em>. File ini berisi data contoh untuk aplikasi SID. Import data awal ini ke dalam database anda mempergunakan perangkat phpmyadmin yang tersedia di server XAMPP anda.

## Daftar Bacaan

* [Video: Instalasi SID Secara Lokal (Offline) di Linux](https://www.youtube.com/watch?v=rN37HvFT__0) oleh Ari Widodo