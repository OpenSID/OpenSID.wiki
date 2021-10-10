## Install di Windows menggunakan installer

Untuk rilis-rilis tertentu (lihat di catatan setiap rilis di https://github.com/OpenSID/OpenSID/releases), OpenSID menyediakan installer yang memudahkan proses menginstall awal OpenSID di Windows. 

Langkah yang perlu diikuti tergantung installer yang digunakan. Untuk versi 21.09, petunjuk untuk installer dapat dilihat di  [OpenSID-Installer](https://drive.google.com/file/d/1vXwjLFLTk_3aghfcUYKV3VkmoxO5_PUf/view) adalah sebagai berikut:

1. Unduh berkas installer untuk Windows 64 Bit melalui tautan [setup_openSID_21.09.exe 64 bit](https://drive.google.com/file/d/1PcqcvR9Eu5-Fg3uQuWr0ZrXmW0KbgTqT/view?usp=sharing)
2. Jalankan installer <em>[Install_OpenSID_V21.09_64_bit.exe]</em>

atau bisa menggunakan script installer berikut [setup_opensid_21.09.zip](https://github.com/OpenSID/OpenSID/archive/v21.09.zip)
petunjuk untuk installer dapat dilihat di  [Readme.txt](https://github.com/OpenSID/OpenSID/blob/v21.09/README.md)

Informasi tambahan :
1. Pastikan tidak ada xampp terinstall pada komputer anda sebelum menginstall aplikasi ini.
2. Web OpenSID akses ke http://localhost
3. Akses halaman administrator OpenSID http://localhost/index.php/siteman
4. Username : admin | Password : sid304 (digunakan di halaman administrator OpenSID).
5. Jangah lupa ubah Password bawaan OpenSID, dengan mengisi 2 kolom pada saat login pertama kali.

Perlu diperhatikan, data yang tampil berasal dari contoh yang disediakan di rilis OpenSID. Data tersebut perlu diganti dengan data untuk desa anda.

## Langkah install mempergunakan unduhan script
[Cek Video Tutorialnya disini](https://www.youtube.com/watch?v=C1pizsiMofk&list=PLrjg2CGJwZnA8tf9T60hSqh7ypB0xB9OT&index=6)
Panduan berikut ini memberi langkah menginstall OpenSID dengan mengunduh script OpenSID dari repository di Github. Langkah-langkah di bawah dapat dipakai untuk menginstall OpenSID pada sistem operasi Windows, Linux ataupun Apple Mac.

1. Siapkan server
1. Unduh script OpenSID
1. Buat folder _desa_
1. Buat database SID
1. Siapkan file konfigurasi database
1. Import data awal
1. Dapatkan Google API key and masukkan ke SID

### 1. Siapkan server
https://github.com/OpenSID/OpenSID/wiki/Persiapan-Install-OpenSID

### 2. Unduh script OpenSID

Release OpenSID dapat diunduh dari laman release di https://github.com/opensid/opensid/releases.

Tentunya anda juga bisa saja men-download commit mana saja yang diinginkan dari https://github.com/opensid/opensid.

Untuk mengunduh dan memasang OpenSID ikuti [Panduan Unduh script OpenSID](Unduh-script-OpenSID).


### 3. Buat folder desa

Di direktori root di server anda (_htdocs_ kalau memakai XAMPP), disediakan folder <em>desa-contoh</em>. Buat folder _desa_ dan copy semua isi _desa-contoh_ ke folder _desa_. Folder _desa_ ini akan dipakai untuk menyimpan semua file yang diubah sesuai kebutuhan desa.

Untuk penjelasan struktur folder _desa_ lihat [Folder Desa](Folder-Desa).

### 4. Buat Database SID

Buat database Mysql mempergunakan perangkat phpmyadmin yang tersedia di server XAMPP anda.

Catat nama database, nama user and password yang anda pergunakan.
Untuk membuat database Mysql lihat langkah [Membuat Database SID](Membuat-Database).

### 5. Siapkan file konfigurasi database
Di folder _desa/config_, anda akan temukan file _database.php_. Ubah file ini dengan memasukkan nama database, nama user database dan password yang anda catat di langkah _buat database SID_ di atas. Tampak seperti gambar berikut:

<img src="https://cloud.githubusercontent.com/assets/20512335/17801703/311bb172-661e-11e6-95de-ac4cf2d2f1c0.png" width="80%">

### 6. Import data awal
Di folder _htdocs_ ada file <em>contoh_data_awal_[yyyymmdd].sql</em>. File ini berisi data contoh untuk aplikasi SID. Import data awal ini ke dalam database anda mempergunakan perangkat phpmyadmin yang tersedia di server XAMPP anda.

Ikuti [Panduan Import Data Awal](Import-Data-Awal) untuk melakukan _Import data_ awal ke dalam database SID.

Setelah contoh data awal selesai diimport, anda dapat mengakses modul Admin di http://localhost/index.php/siteman dengan menggunakan:
```
    Username: admin
    Password: sid304
```
Catatan: 
* Jika anda menggunakan versi pra rilis, yang terdapat pada branch `master`. Lakukan proses [Migrasi DB](https://github.com/OpenSID/OpenSID/wiki/Panduan-Administrasi-Database#migrasi-db) setelah berhasil import data awal. 

### 7. Dapatkan MAPBOX API Key dan masukkan ke SID

> Perhatian. Di versi v18.06 (Juni 2018), semua peta menggunakan OpenStreetMap, dan Google API key tidak diperlukan lagi, dan untuk selanjut di opensid versi v19.12 kolom Google API key dipergunakan untuk Mapbox API Key

SID menyediakan berbagai fitur yang memakai fasilitas peta dari Mapbox Maps. Untuk mempergunakan fasilitas Mapbox Map tersebut, Mapbox mengharuskan pemakai memiliki Mapbox API Key.

Sebagai contoh, pilihan tampilan peta di modul pemetaan tidak akan menampilkan peta apabila Mapbox API Key belum terpasang.

Ikuti [Panduan Memasang Mapbox API Key](Memasang-Mapbox-API-Key) untuk mendapatkan Mapbox API Key dan memasangnya di OpenSID.

## Langkah install GitHub Desktop
Panduan berikut ini memberi langkah menginstall OpenSID dengan melakukan Cloning script OpenSID dari repository di Github. Langkah-langkah di bawah dapat dipakai untuk menginstall OpenSID pada sistem operasi Windows, Linux ataupun Apple Mac.

1. Siapkan server
1. Buat folder 'opensid' di C:\xampp\htdocs
1. Pastikan memiliki Akses internet karena ini adalah instalasi Online
1. Downlload dan Install GitHub Desktop dari https://central.github.com/deployments/desktop/desktop/latest/win32
1. Copy Clone Url https://github.com/OpenSID/OpenSID.git
1. Buka Aplikasi GitHub Desktop yang sudah di instal tadi
1. Klik File >> Clone Repository (Ctrl+shift+O) >> Klik tab URL dan paste alamat url yang tadi di copy
1. Masukkan nama folder 'C:\xampp\htdocs\opensid' pada kolom isian local folder --> Pastikan **Folder harus Kosong**
1. Klik tombol biru Clone untuk mengkloning data dari github... Tunggu sampai selesai
1. Setelah selesai, Buka Folder Opensid lalu >>
1. Buat folder _desa_
1. Buat database SID
1. Siapkan file konfigurasi database
1. Import data awal

## Yang perlu dilakukan setelah installasi berhasil
1. Kosongkan DB yg masih menggunakan contoh data awal (https://github.com/OpenSID/OpenSID/wiki/Database#kosongkan-database-sid)
2. Lakukan pengaturan awal aplikasi (https://github.com/OpenSID/OpenSID/wiki/Pengaturan-Aplikasi) (Bisa di lewati)
3. Isi data Identitas Desa (https://github.com/OpenSID/OpenSID/wiki/Identitas-Desa)
4. Isi token layanan pelanggan (https://github.com/OpenSID/OpenSID/wiki/Layanan-Pelanggan), untuk pengguna fitur premium hal ini di wajibkan agar bisa mengakses keseluruhan fitur yg ada di OpenSID Premium.
5. Data lainnya.

untuk pelanggan premium install baru, langhkah sedikit berbeda krn adanya pengecekan validasi :  3, 4, 1, 2/3, 5

## Update Dengan GitHub
Untuk melakukan update Opensid dari gitHub, caranya cukup Gampang.
1. Buka Aplikasi Github Desktop
1. Pilih Repository OpenSID
1. Pastikan berada di branch 'master'
1. Klik tombol 'fetch origin' tunggu sampai selesai
1. OpenSID anda sudah terupdate
1. Login admin dan lakukan migrasi database
## Daftar Bacaan

* [Panduan Install OpenSID di Linux Ubuntu atau LinuxMint](Install-OpenSID-di-Linux-Ubuntu-LinuxMint)
* [Menginstall OpenSID dengan XAMPP di Ubuntu 16.04](http://wiki.samsul.web.id/linux/Menginstall.OpenSID.degan.XAMPP.di.Ubuntu.16.04)
* [Panduan penggunaan SID yang dikeluarkan CRI](https://drive.google.com/file/d/0B7LNzEl-w45qX0d4MWM0cE1WYmc/view)
* [Video: Instalasi SID Secara Lokal (Offline) di Linux](https://www.youtube.com/watch?v=rN37HvFT__0) oleh Ari Widodo
* [Panduan Instal OpenSID 20.01 Oleh Parso Widodo](https://drive.google.com/file/d/1g6QmSe0ozMCtMN2blKNUJugcJz_RSaXV/view)
* [Instalasi OpenSID dengan Docker Container](Instalasi-OpenSID-dengan-Docker-Container)
* [Instalasi OpenSID dengan Installer Oleh Bung Andi Fahruddin Akas](https://github.com/OpenSID/installer/wiki/Panduan-Installer-OpenSID)