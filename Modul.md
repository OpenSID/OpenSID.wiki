## Pengaturan Server

Di Pengaturan Server, admin dapat memilih setting sesuai penggunaan server. Setting server itu kemudian dapat digunakan untuk secara otomatis menentukan modul-modul default untuk server tersebut. Selain itu, admin juga dapat melakukan manipulasi data sesuai dengan jenis server. 

Sebagai contoh, berikut dijelaskan penggunaan server sebagai web publik saja di hosting. Yaitu server yang tidak digunakan untuk mengelola data desa atau menyediakan layanan seperti surat-menyurat. Penggunaan server seperti ini diperlukan di kabupaten yang tidak memperbolehkan data penduduk tersimpan secara daring atau di mana desa tidak bersedia mengambil resiko ada pelanggaran privasi data penduduk.

Gambar berikut menunjukkan setting untuk menentukan server hanya untuk web publik. Di langkah #4, setelah tombol tersebut di-klik, modul yg dapat dipakai hanya untuk Pengaturan dan Admin Web.

![server-publik-1](https://user-images.githubusercontent.com/249563/114012282-7c76fd80-98a9-11eb-827e-27a8eca7834e.jpg)

Untuk server web publik, disediakan fitur untuk menyamarkan data penduduk, supaya nama, NIK dan nomor Kartu Keluarga yang tersimpan bukan yang sebenarnya. Dengan demikian, di server ini tidak ada resiko pelanggaran privasi data penduduk.

![server-publik-2](https://user-images.githubusercontent.com/249563/114012298-80a31b00-98a9-11eb-8272-1196ce9e1902.jpg)

Untuk server web publik, juga disediakan tombol untuk memutakhirkan data penduduk dan keluarga dengan cara mengimpor data dari file. Proses impor tersebut tidak akan menyimpan nama, NIK atau nomor KK yang sebenarnya di server web publik. File yang diimpor perlu disiapkan dari server offline yang digunakan untuk mengelola data penduduk, dengan cara mengekspor dalam format CSV dan dipadatkan ke dalam file .zip.


![server-publik-3](https://user-images.githubusercontent.com/249563/114012302-81d44800-98a9-11eb-8eaa-ecda42f23681.jpg)

![server-publik-4](https://user-images.githubusercontent.com/249563/114012304-826cde80-98a9-11eb-9cdb-0e3f0423efdc.jpg)



## Pengaturan Modul

Di Pengaturan Modul, admin dapat menentukan modul-modul mana saja yang ditampilkan di menu utama. Misalnya, apabila desa belum melakukan pengelolaan tanah desa, modul _Persil_, _Plan_ dan _Peta_ bisa di-non-aktifkan supaya tidak membingungkan pengguna. 

Setting modul dilakukan di halaman _Modul_. Untuk menampilkan halaman _Modul_, klik menu _Pengaturan_ > _Modul_ seperti terlihat di gambar berikut.

<img width="80%" alt="menu-pengaturan-modul" src="https://user-images.githubusercontent.com/33612251/58426657-b680f100-80cf-11e9-90cb-5aa8a2863b90.png">

<span>&nbsp;</span><br>
Untuk mengubah setting suatu modul, klik tombol _Ubah_ seperti ditunjukkan pada gambar berikut untuk menampilkan _Form Manajemen Modul_.

<img width="80%" alt="tombol-ubah-setting-modul" src="https://user-images.githubusercontent.com/33612251/58426711-e4fecc00-80cf-11e9-8dba-a3b5f1c4952a.png">

<span>&nbsp;</span><br>
Klik tombol _Aktif_ untuk mengaktifkan modul itu dan klik tombol _Tidak Aktif_ untuk me-nonaktifkan modul tersebut. Klik _Simpan_ untuk menyimpan setting yang dipilih.

<img width="80%" alt="aktif-nonaktifkan-modul" src="https://user-images.githubusercontent.com/33612251/58426788-22fbf000-80d0-11e9-950f-2051806b9644.png">

<span>&nbsp;</span><br>
Gambar berikut menunjukkan tampilan menu modul utama setelah modul _Pertanahan_, _Peta_ dan _SMS_ di-nonaktifkan.

<img width="80%" alt="tampilan-modul-setelah-dinonaktifkan" src="https://user-images.githubusercontent.com/33612251/58426893-79692e80-80d0-11e9-84df-0f386afeb7cc.png">

### **Catatan** : Mengaktifkan / menonaktifkan modul hanya untuk pengelolaan data oleh pengguna pada bagian administrator saja (tidak akan mempengaruhi bagian lain). Misalnya, jika modul Penduduk dinon-aktifkan, saat ini tidak ada implikasi data penduduk keseluruhannya juga dinon-aktifkan. Yang terjadi hanya OpenSID itu, atau pengguna di mana modul itu dinonaktifkan, tidak dapat mengelola data penduduk.


