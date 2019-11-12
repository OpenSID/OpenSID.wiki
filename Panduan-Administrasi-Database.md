> [Wiki](Home) ▸ **Panduan Administrasi Database**

# <img src="https://cloud.githubusercontent.com/assets/249563/20507180/0e30ebec-b0be-11e6-9cd8-ab50bf457774.png" width="50px"> Database

Modul Database menyediakan fitur terkait administrasi database SID, termasuk impor data, ekspor data, backup/restore dan sebagainya. Penjelasan fitur yang tersedia di Modul Database dijelaskan berikut ini.

## Ekspor Data Desa

### Ekspor Data Penduduk Format Excel

Fitur ini meng-ekspor data penduduk dalam format yang bisa langsung diimpor dengan fitur _Impor Data Kependudukan_. Dengan demikian, apabila diperlukan, desa dapat mengekspor data penduduk untuk di-verifikasi/edit secara massal mempergunakan Excel. Misalnya, desa dapat memasukkan data penduduk awal mengikuti strategi berikut:

1. Impor data BIP, menggunakan fitur _Import BIP_.
1. Ekspor data penduduk ke format _Impor Data Kependudukan_, menggunakan fitur _Ekspor Data Penduduk Format Excel_.
1. Verifikasi data asal BIP dan edit untuk memutakhirkan data.
1. Impor balik data yang telah diverifikasi menggunakan fitur _Import Excel_.

Untuk mengekspor data penduduk dalam format _Import Excel_, klik tombol _Download_ seperti terlihat di gambar berikut.

<img src="https://user-images.githubusercontent.com/51182125/68697150-d7230180-05b0-11ea-9ee5-a7e1ed5d9c82.jpg" width="80%">

### Ekspor Data Dasar Kependudukan
Fitur ini meng-ekspor data penduduk dalam format  _.Sid_.

Untuk mengekspor data penduduk dalam format _.Sid_, klik tombol _Download_ seperti terlihat di gambar berikut.

<img src="https://user-images.githubusercontent.com/51182125/68698745-2e76a100-05b4-11ea-8cbd-fddb14e181ae.jpg" width="80%">

Berikut hasil ekspor data dengan format _.Sid_
<img src="https://user-images.githubusercontent.com/51182125/68702862-186cde80-05bc-11ea-984b-882952a0c863.png" width="80%">
### Ekspor Data Analisis
> Apakah ada dari teman-teman yang dapat membantu menulis petunjuk untuk fitur ini?

### Ekspor Data CSV

Tombol _Ekspor Data CSV_ mengekspor data penduduk dalam format CSV. Format ini biasanya digunakan untuk menyediakan data penduduk untuk diimpor ke aplikasi lain. 

Data dalam format CSV dapat juga diedit menggunakan Excel atau aplikasi spreadsheet lainnya.

## Impor Database

### Impor Data Kependudukan

Data penduduk dapat diimpor secara massal melalui fitur _Impor Data Kependudukan_. Data penduduk yang ingin dimasukkan ke database SID dimasukkan dulu ke dalam file Excel dan kemudian diimpor. Fitur _Impor Data Kependudukan_ ini umumnya dipakai untuk memasukkan data penduduk awal, yang disiapkan sendiri oleh desa, pada saat mulai menerapkan SID di desa.

Panduan _Impor Data Kependudukan_ ada di [Panduan Impor Data Kependudukan](Impor-Data-Kependudukan).

### Impor Pengelompokan Data Rumah Tangga

Data rumah tangga dapat diimpor secara masal melalui fitur Impor Data Rumah Tangga. Data rumah tangga yang ingin dimasukkan ke database SID dimasukkan dulu ke dalam file Excel dan kemudian diimpor. Fitur Impor Data Kerumah tangga ini umumnya dipakai untuk memasukkan data rumah tangga awal, yang disiapkan sendiri oleh desa, pada saat mulai menerapkan menu analisis untuk pendataan BDT. 

Penduan _Impor Pengelompokan Data Rumah Tangga_ ada di [[Impor-Pengelompokan-Data-Rumah-Tangga]]

## Impor Buku Induk Penduduk

Buku Induk Penduduk (BIP) yang diperoleh dari Disdukcapil dalam format Excel dapat diimpor langsung ke dalam database SID melalui fitur _Import BIP_. Fitur _Import BIP_ ini umumnya dipakai untuk memasukkan data penduduk awal, pada saat mulai menerapkan SID di desa.

Panduan _Import BIP_ ada di [Panduan Impor Data Buku Induk Penduduk](Impor-Data-Buku-Induk-Penduduk).

## Backup dan Restore
 _Backup_ adalah fitur untuk membuat salinan data utama agar suatu waktu dibutuhkan bisa digunakan kembali, sedangkan _restore_ adalah mengembalikan data backup ke dalam bentuk dan format aslinya. Fitur untuk _Backup_ dan _Restore_ dijelaskan di [Panduan Backup dan Restore](Backup-dan-Restore).

### Kosongkan Database SID

Biasanya pada saat menginstall SID, desa mengimpor data awal yang merupakan contoh yang disediakan agar pengguna dapat mempelajari fitur SID. Data awal tersebut tentunya mengandung data contoh yang bukan data desa.

Sebelum memasukkan data desa yang sebenarnya ke dalam database SID, data contoh tersebut perlu dikosongkan dulu. Pengosongan ini dapat dilakukan dengan mudah di laman Backup/Restore, seperti terlihat di gambar berikut. Fitur ini akan menghapus semua data contoh, termasuk data penduduk, data analisis, program bantuan, menu web, artikel dsbnya.

<img src="https://user-images.githubusercontent.com/51182125/68697530-97104e80-05b1-11ea-8acd-809aa602e97d.jpg" width="80%">

## Migrasi DB

Fitur ini melakukan migrasi database SID ke struktur database OpenSID terkini. Jalankan migrasi setelah melakukan upgrade ke versi OpenSID baru, apabila catatan rilis tersebut menyatakan adanya perubahan struktur database. Catatan setiap rilis disediakan pada setiap rilis di https://github.com/OpenSID/OpenSID/releases.

<img src="https://user-images.githubusercontent.com/51182125/59740346-077ca300-9292-11e9-8727-5c55c7f735d9.png" width="80%">


Fitur ini juga dapat digunakan untuk membantu pengguna SID CRI (3.04, 3.10) memindahkan database mereka ke format OpenSID, tanpa kehilangan data. Petunjuk pindah dari SID CRI ada di [Panduan Pindah Dari SID CRI ke OpenSID](Panduan-Pindah-Dari-SID-CRI-ke-OpenSID).

Migrasi Database (Migrasi DB) ini juga berfungsi untuk mendeteksi adanya **web_theme** baru yang ditambahkan di dalam folder _/desa/themes_ agar nantinya bisa tampil di pilihan Pengaturan>Aplikasi. Selain itu, fitur _Migrasi DB_ juga diperlukan untuk mendeteksi surat ubahan desa yang ditambahkan ke folder _desa/surat_ supaya bisa muncul di Layanan Surat.
