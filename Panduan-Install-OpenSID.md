## Perhatian

Aplikasi OpenSID telah mengubah SID 3.04 dari CRI. Apabila anda ingin mendapatkan SID 3.04 asli dari CRI, bergabunglah dengan [sid.web.id](http://sid.web.id).

OpenSID tidak memiliki installer Windows, seperti halnya release SID dari CRI di http://sid.web.id.

Panduan berikut ini memberi langkah menginstall OpenSID dengan mengunduh script OpenSID dari repository di Github. Langkah-langkah di bawah dapat dipakai untuk menginstall OpenSID pada sistem operasi Windows, Linux ataupun Apple Mac.

## Langkah install

1. Siapkan server
1. Unduh script OpenSID
1. Buat folder _desa_
1. Buat database SID
1. Siapkan file konfigurasi database
1. Import data awal

### 1. Siapkan server

Perangkat lunak yang diperlukan:
* PHP 5.x, minimal 5.3

Supaya konsisten dengan kebanyakan instalasi SID, dianjurkan memakai:
* Apache
* Mysql 5.x

Umumnya, untuk mudahnya, kebanyakan pengguna SID memakai XAMPP untuk menyiapkan server yang dibutuhkan. XAMPP untuk operating system anda dapat diunduh dari https://www.apachefriends.org/download.html. Seperti gambar berikut (Untuk pengguna Windows).

![download xampp](https://cloud.githubusercontent.com/assets/20512335/16940465/c361ec2e-4dbc-11e6-88eb-dc107f06c3fb.png)

 Ikutilah petunjuk berikut untuk menginstall XAMPP.
 1. Klik dua kali XAMPP yang sudah didownload (xampp-win32-5.5.37-0-VC11-installer.exe), maka akan tampil seperti berikut. lalu pilih Yes.

     ![xampp](https://cloud.githubusercontent.com/assets/20512335/16940471/c36edef2-4dbc-11e6-9d3c-b434ec05fd21.png)
 2. Selanjutnya Pilih Next.

    ![xampp 2](https://cloud.githubusercontent.com/assets/20512335/16940466/c366efc6-4dbc-11e6-81c3-d7c602849b54.png)
 3. Pilih next lagi.

    ![xampp 3](https://cloud.githubusercontent.com/assets/20512335/16940467/c3691b84-4dbc-11e6-805d-78ca89979e6e.png)
 4. selanjutnya pilih lokasi install XAMPP (Disarankan Pilih defaultnya di Drive C saja) dan pilih Next Lagi.

    ![xampp 4](https://cloud.githubusercontent.com/assets/20512335/16940469/c36ad0d2-4dbc-11e6-8f2f-2427e5e65676.png)
 5. Pilih Next lagi dan tunggu sampai proses install selesai.

    ![xampp 5](https://cloud.githubusercontent.com/assets/20512335/16940470/c36ce82c-4dbc-11e6-8a5e-35c1b3dfdf65.png)

### 2. Unduh script OpenSID

Release OpenSID dapat diunduh dari laman release di https://github.com/eddieridwan/sid304-jms/releases. 

Tentunya anda juga bisa saja men-download commit mana saja yang diinginkan dari https://github.com/eddieridwan/opensid. 

1. Tinggal pilih branch dan commit yang dibutuhkan.

   ![download opensid](https://cloud.githubusercontent.com/assets/20512335/16964981/962f6118-4e30-11e6-8702-7a9aea2813e9.png)

2. Kemudian klik tombol _Clone or download_ untuk mengunduh aplikasi dalam format file zip.

   ![download opensid2](https://cloud.githubusercontent.com/assets/20512335/16965148/69718bd2-4e31-11e6-93fb-fbe55015ceaf.png)

3. Selanjutnya bongkar file zip yang telah diunduh dan letakkan isinya di folder _htdocs_ di server XAMPP anda seperti pada gambar berikut

  ![xampp](https://cloud.githubusercontent.com/assets/20512335/16966334/b11a7f34-4e36-11e6-8862-1c89840a2f65.png)

   Selanjutnya

  ![htdoc](https://cloud.githubusercontent.com/assets/20512335/16966353/c7b68846-4e36-11e6-8f49-749b8d01731b.png)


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