OpenSID menyediakan berbagai setting konfigurasi aplikasi untuk menyesuaikan aplikasi dengan kebutuhan desa. Misalnya, ada setting untuk menggantikan sebutan _desa_ dengan kata lain, misalnya _kampung_. Juga disediakan fitur untuk mengaktifkan/non-aktifkan modul-modul utama (seperti _Peta_, _Bantuan_ atau _Persil_) sesuai kebutuhan desa.

## Pengaturan Modul

Di modul Admin, admin dapat menentukan modul-modul mana saja yang ditampilkan di menu utama. Misalnya, apabila desa belum melakukan pengelolaan tanah desa, modul _Persil_, _Plan_ dan _Peta_ bisa di-non-aktifkan supaya tidak membingungkan pengguna. 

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


## Setting Aplikasi

Di modul Admin, admin dapat menentukan setting aplikasi sesuai dengan kebutuhan desa. Misalnya, untuk menentukan sebutan wilayah desa (seperti _kampung_, _nagari_, dsbnya) atau untuk memilih tema yang akan digunakan untuk menampilkan website desa. 

Setting aplikasi dilakukan di halaman _Aplikasi_. Untuk menampilkan halaman _Aplikasi_, klik menu _Pengaturan_ > _Aplikasi_ seperti terlihat di gambar berikut.

<img width="80%" alt="navigasi-halaman-setting-aplikasi" src="https://user-images.githubusercontent.com/33612251/58426969-c5b46e80-80d0-11e9-99c9-ad64f866861e.png">

<span>&nbsp;</span><br>
Di halaman _Aplikasi_ setiap setting dapat diubah. Klik tombol _Simpan_ untuk menyimpan perubahan yang dibuat.

<img width="80%" alt="navigasi-halaman-setting-aplikasi" src="https://user-images.githubusercontent.com/33612251/58427058-0b713700-80d1-11e9-81e8-dcb09ab30f8f.png">

## Daftar Setting

|Setting|Keterangan|Default|
| ---   | ---      | ---   |
|admin_title|Setting ini menentukan judul yang muncul di tab pada halaman _browser_ saat menampilkan modul Administrasi.|Sistem Informasi Desa|
|current_version|Setting ini menentukan Versi Rilis dari OpenSID.|Sesuai Versi|
|dashboard_program_bantuan|Setting ini menentukan Jenis Program bantuan yang ditampilkan di dashboard OpenSID|1|
|enable_track|Setting ini untuk menentukan apakah akan mengirim data nama dan lokasi desa ke server Tracker OpenSID. Data yang dikirim ditampilkan di http://tracksid.bangundesa.info/| Ya |
|google_key|** Perhatian. Mulai versi v18.06 (Juni 2018) semua peta menggunakan OpenStreetMap, dan Google API Key tidak diperlukan lagi.** Masukkan Google API Key yang diperoleh dari Google. API Key ini diperlukan untuk menampilkan peta di modul web. Panduan memperoleh Google API Key ada di [Panduan Memasang Google API Key](Memasang-Google-API-Key).||
|libreoffice_path|Apabila server SID memakai sistem operasi Windows dan LibreOffice terpasang, masukkan di sini path ke program LibreOffice di server SID. LibreOffice dibutuhkan untuk menampilkan surat dalam format PDF, bukun RTF. Petunjuk lebih lanjut ada di [Panduan Mencetak Surat](Panduan-Mencetak-Surat). Kosongkan apabila libreoffice tidak terpasang di server SID.||
|login_title|Setting ini menentukan judul yang muncul di tab pada halaman _browser_ saat menampilkan laman login ke modul Administrasi (http://localhost/index.php/siteman).|OpenSID|
|offline_mode|Setting ini menyediakan tiga pilihan yang menentukan apakah website desa bisa diakses atau tidak: <br>1. <em>Web bisa diakses publik</em> <br>2. <em>Web dan peta hanya bisa diakses admin/operator/redaksi</em>. Setting ini bermanfaat bagi desa yang masih dalam tahap menyiapkan materi website, dan belum siap untuk disajikan ke publik <br> 3. <em>Web dan peta non-aktif sama sekali</em>. Setting ini dapat digunakan desa yang belum mempunyai rencana sama sekali untuk menyediakan akses ke/dari internet melalui OpenSID.|Web bisa diakses publik|
|panjang_nomer_surat|Setting ini menentukan panjang judul surat|null|
|penomoran_surat|Setting ini untuk menentukan urutan nomor surat yang diisi otomatis di form surat. Ada tiga pilihan: (1) Nomor berurutan untuk masing-masing surat masuk dan keluar; dan untuk semua surat layanan. (2) Nomor berurutan untuk masing-masing surat masuk dan keluar; dan untuk setiap surat layanan dengan jenis yang sama. (3) Nomor berurutan untuk keseluruhan surat layanan, masuk dan keluar. |Pilihan (2)|
|sebutan_camat|Masukkan setting ini untuk mengubah sebutan camat yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _kepala distrik_ apabila ingin menampilkan kata _kepala distrik_ untuk menggantikan _camat_ di aplikasi|camat|
|sebutan_desa|Masukkan setting ini untuk mengubah sebutan desa yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _kampung_ apabila ingin menampilkan kata _kampung_ untuk menggantikan _desa_ di aplikasi.|desa|
|sebutan_dusun|Masukkan setting ini untuk mengubah sebutan dusun yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _jorong_ apabila ingin menampilkan kata _jorong_ untuk menggantikan _dusun_ di aplikasi.|dusun|
|sebutan_kabupaten|Masukkan setting ini untuk mengubah sebutan kabupaten yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _kota_ apabila ingin menampilkan kata _kota_ untuk menggantikan _kabupaten_ di aplikasi|kabupaten|
|sebutan_kabupaten_singkat|Masukkan setting ini untuk mengubah sebutan kabupaten singkat yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _kota_ apabila ingin menampilkan kata _kota_ untuk menggantikan _kab._ di aplikasi|kab.|
|sebutan_kecamatan|Masukkan setting ini untuk mengubah sebutan kecamatan yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _distrik_ apabila ingin menampilkan kata _distrik_ untuk menggantikan _kecamatan_ di aplikasi|kecamatan|
|sebutan_kecamatan_singkat|Masukkan setting ini untuk mengubah sebutan kecamatan singkat yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _dis._ apabila ingin menampilkan kata _dis._ untuk menggantikan _kec._ di aplikasi|kec.|
|sebutan_singkatan_kadus|Masukkan setting ini untuk mengubah sebutan kepala dusun yang akan ditampilkan di lembar disposisi pada halaman _Surat Masuk_|kawil|
|sumbar_gambar_slider|Pilih setting untuk menentukan gambar yang akan ditampilkan di slider besar di modul Web|Gambar utama artikel terbaru|
|timezone|Pilih zona waktu sesuai dengan lokasi desa|Asia/Jakarta|
|tombol_cetak_surat|Tentukan apakah di form surat, akan ditampilkan tombol Cetak surat langsung kalau templatenya tersedia. |Tidak|
|warna_tema_admin|Tentukan warna dasar tema komponen Admin |skin-purple|
|website_title|Setting ini menentukan judul yang muncul di tab pada halaman _browser_ (misalnya Chrome/Firefox) saat menampilkan modul Web.|Website Desa nama-desa|
|website_title|Setting ini menentukan judul yang muncul di tab pada halaman _browser_ (misalnya Chrome/Firefox) saat menampilkan modul Web.|Website Desa nama-desa|
|web_artikel_per_page|Setting ini menentukan jumlah artikel yang kelihatan di front end.|5|
|web_theme| Setting ini untuk menentukan tema penampilan web yang akan digunakan. Saat ini, selain tema _default_ yang tersedia adalah tema _hadakewa_ yang dikembangkan oleh Happy Agung untuk Desa Hadakewa|default|

## Setting sebutan_desa

Berikut ini contoh tampilan layar aplikasi dan surat setelah mengubah setting sebutan_desa menjadi _kampung_.

<img src="https://cloud.githubusercontent.com/assets/249563/20515107/d8a0795c-b0f4-11e6-8126-5203b242978e.jpg" width="80%">

<img src="https://cloud.githubusercontent.com/assets/249563/20515106/d89ff41e-b0f4-11e6-9bf5-265b01dfbf39.jpg" width="80%">

## Setting sebutan_dusun

Berikut ini contoh tampilan layar aplikasi setelah mengubah setting sebutan_dusun menjadi _jorong_.

<img src="https://cloud.githubusercontent.com/assets/249563/20827952/2e7654ba-b8c9-11e6-8c87-27633e972756.jpg" width="80%">

## Setting web_theme

Style untuk setiap tema harus ada di folder tersendiri di bawah folder _desa/css_. Misalnya, untuk tema _hadakewa_, file styling yang digunakan oleh tema ini perlu diletakkan di folder _desa/css/hadakewa_.

Berikut ini contoh tampilan Web setelah mengubah setting web_theme menjadi _hadakewa_.

<img width="80%" alt="contoh-tema-hadakewa" src="https://cloud.githubusercontent.com/assets/249563/25802599/4d72916a-3436-11e7-9798-bf7d28ba1520.png">

<span>&nbsp;</span><br>
Jika setting <em>web_theme</em> dikosongkan atau dihapus, tema yang diaktifkan adalah tema _default_ yang tersimpan di folder _desa/css/default_.

Di dalam OpenSID diperkenankan untuk menambah/membuat sendiri web_theme, dengan mengikuti ketentuan yang ada tentunya, kemudian meletakkan folder web_theme tersebut didalam folder _desa/themes/_ kemudian jangan lupa untuk melakukan _Migrasi Database_ terlebih dahulu. Karena salah satu fungsi _Migrasi Database_ adalah berfungsi untuk mendeteksi tema yang ditambahkan supaya bisa tampil di pilihan Pengaturan>Aplikasi.

## Menghapus index.php dari URL OpenSID

Di folder root (biasanya _htdocs_) disediakan berkas _htaccess.txt_. Jika server SID mengizinkan penggunaan _.htaccess_, ubah nama file _htaccess.txt_ menjadi _.htaccess_ untuk menghilangkan _index.php_ dari URL OpenSID. Setelah itu, misalnya, modul Web yang biasanya diakses menggunakan URL  _http://localhost/index.php/first_ sekarang bisa diakses dengan URL _http://localhost/first_. 

    Apabila server SID tidak mengizinkan penggunaan .htaccess, perubahan nama 
    berkas htaccess.txt menjadi .htaccess akan menyebabkan terjadinya error.

    Perhatian: pada hosting, ada kalanya .htaccess tidak berfungsi, tetapi file .htaccess 
    tetap disediakan oleh hosting secara default (walaupun mungkin tidak tampak di 
    File Manager CPanel). Dalam hal ini, anda akan mengalami error di mana
    halaman yang anda tuju, misalnya http://mulyajaya.next/index.php/surat, tidak ditemukan, 
    sedangkan yang muncul di address bar browser anda adalah http://mulyajaya.next/surat
    (yaitu, tidak ada 'index.php'). Jika ini terjadi, anda perlu hapus file .htaccess tersebut.
    Biasanya pada File Manager CPanel, anda perlu mengaktifkan dulu setting untuk menampilkan 
    'hidden' (yang mulai dengan titik, seperti .htaccess) file, supaya bisa hapus.
    

<img src="https://cloud.githubusercontent.com/assets/249563/24393059/92578b12-13d1-11e7-95e0-e1cfa76641d7.jpg" title="htaccess" width="80%">