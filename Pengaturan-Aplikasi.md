## Pengaturan Aplikasi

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
|enable_track|Setting ini untuk menentukan apakah akan mengirim data nama dan lokasi desa ke server Tracker OpenSID. Data yang dikirim ditampilkan di http://tracksid.bangundesa.info/. Keterangan lebih rinci mengenai Fitur Pemantauan Penggunaan OpenSID dapat dilihat di http://opensid.my.id/fitur-pemantauan-penggunaan-opensid/| Ya |
|format_nomor_surat| Format penomoran surat, yang berisi kode isian template surat lainnya untuk membentuk nomor surat lengkap. Kode isian yg disediakan : `[kode_surat]`, `[nomor_surat, 3]`, `[tahun]`, `[bulan_romawi]`, `[kode_desa]`, `tulisan biasa`|[kode_surat]/[nomor_surat, 3]/PEM/[tahun]|
|google_key|** Perhatian. Mulai versi v18.06 (Juni 2018) semua peta menggunakan OpenStreetMap, dan Google API Key tidak diperlukan lagi.** Masukkan Google API Key yang diperoleh dari Google. API Key ini diperlukan untuk menampilkan peta di modul web. Panduan memperoleh Google API Key ada di [Panduan Memasang Google API Key](Memasang-Google-API-Key).||
|libreoffice_path|Apabila server SID memakai sistem operasi Windows dan LibreOffice terpasang, masukkan di sini path ke program LibreOffice di server SID. LibreOffice dibutuhkan untuk menampilkan surat dalam format PDF, bukun RTF. Petunjuk lebih lanjut ada di [Panduan Mencetak Surat](Panduan-Mencetak-Surat). Kosongkan apabila libreoffice tidak terpasang di server SID.||
|login_title|Setting ini menentukan judul yang muncul di tab pada halaman _browser_ saat menampilkan laman login ke modul Administrasi (http://localhost/index.php/siteman).|OpenSID|
|offline_mode|Setting ini menyediakan tiga pilihan yang menentukan apakah website desa bisa diakses atau tidak: <br>1. <em>Web bisa diakses publik</em> <br>2. <em>Web dan peta hanya bisa diakses admin/operator/redaksi</em>. Setting ini bermanfaat bagi desa yang masih dalam tahap menyiapkan materi website, dan belum siap untuk disajikan ke publik. Dengan setting ini, pengunjung web selain admin/operator/redaksi akan melihat halaman yg menjelaskan web sedang dalam perbaikan <br> 3. <em>Web dan peta non-aktif sama sekali</em>. Setting ini dapat digunakan desa yang belum mempunyai rencana sama sekali untuk menyediakan akses ke/dari internet melalui OpenSID.|Web bisa diakses publik|
|panjang_nomor_surat|Setting ini menentukan panjang nomor urut surat. Digunakan untuk menambah digit '0' di sebelah kiri nomor, kalau perlu untuk memenuhi syarat panjang nomor. |Nomor surat tidak ditambah '0'|
|penomoran_surat|Setting ini untuk menentukan urutan nomor surat yang diisi otomatis di form surat. Ada tiga pilihan: (1) Nomor berurutan untuk masing-masing surat masuk dan keluar; dan untuk semua surat layanan. (2) Nomor berurutan untuk masing-masing surat masuk dan keluar; dan untuk setiap surat layanan dengan jenis yang sama. (3) Nomor berurutan untuk keseluruhan surat layanan, masuk dan keluar. |Pilihan (2)|
|sebutan_camat|Masukkan setting ini untuk mengubah sebutan camat yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _kepala distrik_ apabila ingin menampilkan kata _kepala distrik_ untuk menggantikan _camat_ di aplikasi|camat|
|sebutan_desa|Masukkan setting ini untuk mengubah sebutan desa yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _kampung_ apabila ingin menampilkan kata _kampung_ untuk menggantikan _desa_ di aplikasi.|desa|
|sebutan_dusun|Masukkan setting ini untuk mengubah sebutan dusun yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _jorong_ apabila ingin menampilkan kata _jorong_ untuk menggantikan _dusun_ di aplikasi.|dusun|
|sebutan_kabupaten|Masukkan setting ini untuk mengubah sebutan kabupaten yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _kota_ apabila ingin menampilkan kata _kota_ untuk menggantikan _kabupaten_ di aplikasi|kabupaten|
|sebutan_kabupaten_singkat|Masukkan setting ini untuk mengubah sebutan kabupaten singkat yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _kota_ apabila ingin menampilkan kata _kota_ untuk menggantikan _kab._ di aplikasi|kab.|
|sebutan_kecamatan|Masukkan setting ini untuk mengubah sebutan kecamatan yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _distrik_ apabila ingin menampilkan kata _distrik_ untuk menggantikan _kecamatan_ di aplikasi|kecamatan|
|sebutan_kecamatan_singkat|Masukkan setting ini untuk mengubah sebutan kecamatan singkat yang akan ditampilkan di laman aplikasi maupun di surat. Misalnya, masukkan _dis._ apabila ingin menampilkan kata _dis._ untuk menggantikan _kec._ di aplikasi|kec.|
|sebutan_singkatan_kadus|Masukkan setting ini untuk mengubah sebutan kepala dusun yang akan ditampilkan di lembar disposisi pada halaman _Surat Masuk_|kawil|
|sumber_gambar_slider|Pilih setting untuk menentukan gambar yang akan ditampilkan di slider besar di modul Web|Gambar utama artikel terbaru|
|timezone|Pilih zona waktu sesuai dengan lokasi desa|Asia/Jakarta|
|warna_tema_admin|Tentukan warna dasar tema komponen Admin |skin-purple|
|website_title|Setting ini menentukan judul yang muncul di tab pada halaman _browser_ (misalnya Chrome/Firefox) saat menampilkan modul Web.|Website Desa nama-desa|
|web_artikel_per_page|Setting ini menentukan jumlah artikel yang kelihatan di front end.|5|
|web_theme| Setting ini untuk menentukan tema penampilan web yang akan digunakan. Saat ini, selain tema _default_ yang tersedia adalah tema _hadakewa_ yang dikembangkan oleh Happy Agung untuk Desa Hadakewa|default|

## Setting sebutan_desa

Berikut ini contoh tampilan layar aplikasi dan surat setelah mengubah setting sebutan_desa menjadi _kampung_.

<img src="https://user-images.githubusercontent.com/51182125/68683694-d16df180-0599-11ea-9c08-88722c103a07.png" width="80%">

<img src="https://cloud.githubusercontent.com/assets/249563/20515106/d89ff41e-b0f4-11e6-9bf5-265b01dfbf39.jpg" width="80%">

## Setting sebutan_dusun

Berikut ini contoh tampilan layar aplikasi setelah mengubah setting sebutan_dusun menjadi _jorong_.

<img src="https://user-images.githubusercontent.com/51182125/68684563-47bf2380-059b-11ea-8908-cea29fd8e4cb.png" width="80%">

## Setting web_theme

Rilis OpenSID menyediakan dua tema web, yaitu tema _default_ dan tema _hadakewa_. Gunakan setting ini untuk memilih tema web yang akan digunakan.

Berikut ini contoh tampilan Web setelah mengubah setting web_theme menjadi _hadakewa_.

<img width="80%" alt="contoh-tema-hadakewa" src="https://user-images.githubusercontent.com/51182125/68685347-95885b80-059c-11ea-9ae5-082477f5ee1f.png">

<span>&nbsp;</span><br>
Jika setting <em>web_theme</em> dikosongkan atau dihapus, tema yang diaktifkan adalah tema _default_.

<img width="80%" alt="contoh-tema-default" src="https://user-images.githubusercontent.com/51182125/68685707-1c3d3880-059d-11ea-858b-727532e23ea8.png">

<span>&nbsp;</span><br>
OpenSID diperkenankan untuk menambah/membuat tema web sendiri, dengan mengikuti ketentuan yang ada. Petunjuk mengubah tampilan web ada di [[Mengubah Penampilan Web]].

