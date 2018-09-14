## Persiapan

Panduan ini berasumsi OpenSID sudah di-instal di komputer lokal dengan URL http://localhost/OpenSID, dan contoh data awal sudah diimpor. Kalau OpenSID terinstal di lokasi atau server lain, sesuaikan URL dengan lokasi tempat OpenSID terinstal. Misalnya, jika terinstal di hosting dengan domain _desaku.desa.id_, maka gunakan URL http://desaku.desa.id.

Setelah menginstal OpenSID ([[Panduan Install OpenSID]]), dan sebelum memasukkan data desa sebenarnya, pelajari dulu penggunaan OpenSID memakai contoh data awal. Untuk mempelajari fitur OpenSID ikuti panduan ini.

Kalau sudah siap untuk memasukkan data desa sebenarnya, ikuti [panduan menyiapkan data desa](Menyiapkan-Data-Desa) untuk menyiapkan data desa dan merencanakan penerapan OpenSID untuk mendukung layanan dan administrasi desa.

## Komponen OpenSID

OpenSID terdiri dari dua komponen:

* Komponen Web
* Komponen Administrasi

### Komponen Web

Komponen Web menampilkan website desa, untuk publikasi informasi desa kepada publik dan tempat warga dapat mengakses layanan desa melalui internet.

Yang menggunakan Komponen Web (website desa) adalah:

* publik yang mengakses melalui internet untuk mendapatkan informasi tentang desa
* warga yang mengakses melalui internet untuk mendapatkan informasi desa dan layanan mandiri

Website desa diakses melalui URL http://localhost/OpenSID/index.php/first.

Gambar berikut menunjukkan penampilan website menggunakan tema _default_.

[gambar komponen Web]

Petunjuk menggunakan website desa ada di [[Panduan Komponen Web]].

### Komponen Administrasi

Komponen Administrasi digunakan oleh perangkat desa untuk:

* mengelola data desa
* mendukung layanan administrasi desa
* memberi layanan pada warga 
* mengelola konten website desa

Komponen Administrasi bisa diakses melalui http://localhost/OpenSID/index.php/siteman. 

URL tersebut juga dapat diakses melalui tautan atau tombol di tampilan website desa, seperti terlihat di gambar2 berikut.

[tampilan tema default]

[tampilan tema hadakewa]

URL tersebut akan menampilkan halaman login seperti terlihat di gambar berikut.

[gambar login]

Isi username dan password anda dan klik tombol _Login_. Username administrator awal adalah 'admin' dengan password default 'sid304'.

Setelah login, halaman muka Komponen Administrasi akan ditampilkan, seperti terlihat di gambar berikut.

[gambar komponen Administrasi]

Panduan menggunakan Komponen Administrasi ada di [[Panduan Komponen Administrasi]].