## Perhatian

Aplikasi OpenSID telah mengubah SID 3.04 dari CRI. Apabila anda ingin mendapatkan SID 3.04 asli dari CRI, bergabunglah dengan [sid.web.id](http://sid.web.id).

OpenSID tidak memiliki installer Windows, seperti halnya release SID dari CRI di http://sid.web.id.

Panduan berikut ini memberi langkah menginstall OpenSID dengan mengunduh script OpenSID dari repository di Github. Langkah-langkah di bawah dapat dipakai untuk menginstall OpenSID pada sistem operasi Windows, Linux ataupun Apple Mac.

## Langkah install

1. Siapkan server
1. Unduh script OpenSID
1. Buat database SID
1. Siapkan file konfigurasi database
1. Import data awal

### 1. Siapkan server

Perangkat lunak yang diperlukan:
* PHP 5.x

Supaya konsisten dengan kebanyakan instalasi SID, dianjurkan memakai:
* Apache
* Mysql 5.x

Umumnya, untuk mudahnya, kebanyakan pengguna SID memakai XAMPP untuk menyiapkan server yang dibutuhkan. XAMPP untuk operating system anda dapat diunduh dari https://www.apachefriends.org/download.html. seperti gambar Berikut (untuk pengguna windows).
![Download XAMPP](https://drive.google.com/file/d/0B4wF83BjOgKbZXo1cE5XTVVtYlk/view?usp=sharing)

 Ikutilah petunjuk berikut untuk menginstall XAMPP.
 1. Klik dua kali XAMPP, maka akan tampil seperti berikut. lalu pilih Yes.
 2. Selanjutnya Pilih Next.
 3. Pilih next lagi.
 4. selanjutnya pilih lokasi install XAMPP (Disarankan Pilih defaultnya di Drive C saja) dan pilih Next Lagi.
 5. Pilih Next lagi dan tunggu sampai proses install selesai.

### 2. Unduh script OpenSID

Release OpenSID dapat diunduh dari laman release di https://github.com/eddieridwan/sid304-jms/releases. 

Tentunya anda juga bisa saja men-download commit mana saja yang diinginkan dari https://github.com/eddieridwan/opensid. Tinggal pilih branch dan commit yang dibutuhkan, kemudian klik tombol _Clone or download_ untuk mengunduh aplikasi dalam format file zip.

Bongkar file zip yang telah diunduh dan letakkan isinya di folder _htdocs_ di server XAMPP anda.

### 3. Buat folder desa

Di direktori root di server anda (_htdocs_ kalau memakai XAMPP), disediakan folder <em>desa-contoh</em>. Buat folder _desa_ dan copy semua isi _desa-contoh_ ke folder _desa_. Folder _desa_ ini akan dipakai untuk menyimpan semua file yang diubah sesuai kebutuhan desa.

Untuk penjelasan struktur folder _desa_ lihat [Folder Desa](Folder-Desa).

### 4. Buat database SID

Buat database Mysql mempergunakan perangkat phpmyadmin yang tersedia di server XAMPP anda.

Catat nama database, nama user and password yang anda pergunakan.

### 5. Siapkan file konfigurasi database
Di folder _desa/config_, anda akan temukan file _database.php_. Ubah file ini dengan memasukkan nama database, nama user database dan password yang anda catat di langkah _buat database SID_ di atas.

### 6. Import data awal
Di folder _htdocs_ ada file <em>sid304_contoh_[yyyymmdd].sql</em>. File ini berisi data contoh untuk aplikasi SID. Import data awal ini ke dalam database anda mempergunakan perangkat phpmyadmin yang tersedia di server XAMPP anda.

## Daftar Bacaan

* [Panduan penggunaan SID yang dikeluarkan CRI](https://drive.google.com/file/d/0B7LNzEl-w45qX0d4MWM0cE1WYmc/view)
* [Video: Instalasi SID Secara Lokal (Offline) di Linux](https://www.youtube.com/watch?v=rN37HvFT__0) oleh Ari Widodo