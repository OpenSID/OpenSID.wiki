Menu Analisis digunakan sebagai: 

* tempat mengelola data hasil survei sesaat, seperti Analisis Kemiskinan Partisipatif (AKP), dan 
* tempat menyerap data yang perlu dikelola berkesinambungan, seperti Prodeskel.

Data serapan seperti Prodeskel dikelola sebagai analisis bawaan sistem dan sama untuk semua pengguna. Data survei sekali pakai berbeda untuk setiap desa.

## Analisis/survei diprakarsai desa sendiri

*Analisis*  adalah  module  yang  akan  membawa  aplikasi  SID  ke  wujud  visinya  sebagai  alat  pendukung pengelolaan data dan informasi sumber daya komunitas. Berdasarkan data dasar kependudukan yang menjadi  data dasar, komunitas desa pengguna SID akan bisa mendapatkan manfaat hasil olah data sumber daya, baik  sumber daya manusia maupun sumber daya lainnya, yang bersifat  tangible dan  intangible.  Fungsi  module “Analisis”  yang  pada  tahap  ini  disediakan  untuk  mewadahi  kebutuhan  tujuan  Analisis  Kemiskinan Partisipatif  (AKP),  ke  depan  bisa  dimanfaatkan  untuk  memenuhi  kebutuhan  analisis  beragam  sektor/isu.  Model pendataan AKP yang sederhana itu menyimpan potensi fungsi yang sangat luas dan terbuka. Dengan  berlandaskan pada data dasar kependudukan, AKP bisa menjadi model atau contoh pemanfaatan olah data  dengan  SID  untuk  isu  yang  beragam  pada  sektor  apapun.  Hal  ini  menjadikan  aspek  kebermanfaatan  SID  untuk lingkaran komunitas yang lebih luas bisa semakin dekat.

Panduan menyusun analisis ada di [[Menyusun Analisis]].

## Analisis serapan

Fitur yang disediakan modul Analisis sangat fleksibel dan dapat digunakan untuk menyimpan himpunan data yang rumit dan bervariasi. Karena itu, modul Analisis cocok digunakan untuk mengelola data yang bukan bersifat data pokok, tetapi yang tetap perlu dikelola oleh desa secara berkesinambungan. Contohnya adalah data _Profil Desa dan Kelurahan_ (Prodeskel). 

Data serapan berkelanjutan, seperti Prodeskel, dikelola di menu Analisis sebagai analisis bawaan sistem, yang sama untuk semua pengguna OpenSID.

Petunjuk pengelolaan data Prodeskel ada di [[Prodeskel]].

## Daftar analisis

Gambar berikut menunjukkan halaman Analisis, yang mendaftarkan semua analisis bawaan sistem dan analisis yang dibuat oleh desa.

[tampilan layar halaman Analisis]

Analisis bawaan sistem, seperti _Data Anggota Keluarga (Prodeskel)_, tidak ada tombol [trash-icon] di kolom _Aksi_. Analisis bawaan sistem tidak dapat dihapus, dan hanya informasi tertentu yang dapat diubah.

Daftar Analisis ini dapat diurut menurut kolom di mana disediakan aikon [sort-icon].

Daftar Analisis ini dapat difilter menurut Subjek dan Status Analisis, seperti terlihat di gambar di atas.

## Subjek atau sasaran analisis

    Siapa yang dapat melengkapi ini?

## Menambah analisis baru

Untuk menambahkan analisis baru klik _Tambah Analisis Baru_ seperti terlihat di gambar berikut.

[[http://www.opensid.info/analisis/analisis_1.jpg]]

Atau impor data spesifikasi analisis berbentuk Excel dengan menekan tombol Impor Analisis, seperti terlihat di gambar berikut.

[[http://www.opensid.info/analisis/analisis_2.jpg]]


### Penjelasan form isian Master Analisis

[[http://www.opensid.info/analisis/analisis_3.jpg]]

Nama Analisis	:  diisi dengan nama pendataan cth : Pendataan DDK 2017
Unit Analisis 	: Pilih Salah satu sesuai dengan kebutuhan pendataan
Satus Analisis	: Pilih salah satunya Tidak Terkunci atau terkunci
Bilangan Pembagi : diisi dengan angka contoh : 1

## Menghapus analisis

    Siapa yang dapat melengkapi ini?

## Mengubah data analisis

    Siapa yang dapat melengkapi ini?

## Rincian analisis

    Siapa yang dapat melengkapi ini?

Keterangan lebih lanjut mengenai fitur di halaman _Rincian analisis_ ada di [[Rincian Analisis]].

## Import Google Form
### Panduan (Teknis) Instalasi AppScript Fitur Import Google Form OpenSID
Asset link:
- https://github.com/OpenSID/OpenSID-Scripts/blob/main/GFormAnalisis.gs
- https://developers.google.com/apps-script/api/quickstart/php

1. Buat project baru (atau dapat menggunakan yang sudah ada) di Google Cloud Platform dengan mengakses https://console.cloud.google.com/
2. Anda akan diarahkan pada dashboard project default dari akun GCP Anda. Untuk membuat project, tekan panel dropdown di bagian kiri atas tampilan GCP Anda. <img src="https://user-images.githubusercontent.com/10989147/115205820-26fde480-a124-11eb-92f7-0bee1a358729.png" width="80%">
3. Anda akan ditampilkan modal yang berisi daftar Project akun GCP Anda. Jika Anda ingin menggunakan project yang telah ada sebelumnya, pilih Project pada daftar Project. Jika Anda belum memiliki project, tekan New Project.
4. Isikan nama dari Project Anda, kemudian tekan Create. <img src="https://user-images.githubusercontent.com/10989147/115206344-b1dedf00-a124-11eb-8325-bf7444a11636.png" width="80%">
5. Tunggu beberapa saat hingga proses pembuatan project selesai. Setelah proses selesai, pada panel notifikasi Anda akan ditampilkan notifikasi berhasil. Pilih Project. <img src="https://user-images.githubusercontent.com/10989147/115205820-26fde480-a124-11eb-92f7-0bee1a358729.png" width="80%">
6. Pastikan Anda berada pada project yang baru dibuat (atau yang Anda pilih sebagai project acuan) <img src="https://user-images.githubusercontent.com/10989147/115206195-89ef7b80-a124-11eb-97d8-bf1fc7a45421.png" width="80%">
7. Kemudian pilih API & Services pada panel menu kiri, kemudian pilih credential. <img src="https://user-images.githubusercontent.com/10989147/115206410-c3c08200-a124-11eb-81f5-5f981031152e.png" width="80%">
8. Langkah berikutnya adalah membuat OAuth 2.0 Client IDs. Anda dapat mengakses https://developers.google.com/apps-script/api/quickstart/php (Asset 2). Tekan Enable the Google Apps Script API. <img src="https://user-images.githubusercontent.com/10989147/115206330-af7c8500-a124-11eb-9291-7f4dd21d1cf6.png" width="80%">
9. Anda akan ditampilkan modal untuk membuat project baru, tekan tombol BACK karena kita akan menggunakan project yang baru kita buat sebelumnya. <img src="https://user-images.githubusercontent.com/10989147/115205845-2d8c5c00-a124-11eb-84c0-5ac7b8918e9c.png" width="80%">
10. Pilih Project yang baru Anda buat sebelumnya, kemudian klik NEXT. <img src="https://user-images.githubusercontent.com/10989147/115206428-c8853600-a124-11eb-84a3-fbd40d811a69.png" width="80%">
11. Akan ditampilkan modal untuk memilih tipe aplikasi. Pilih web server. <img src="https://user-images.githubusercontent.com/10989147/115206295-a55a8680-a124-11eb-8887-c5086c11022c.png" width="80%">
12. Anda akan diminta untuk mengisi redirect URIs. Untuk sementara, isikan http://localhost/opensid/index.php/first/get_form_info. Kemudian tekan CREATE <img src="https://user-images.githubusercontent.com/10989147/115206579-f10d3000-a124-11eb-9d23-b076c5100d7b.png" width="80%">
13. Tunggu beberapa saat. Jika proses telah selesai Anda akan ditampilkan modal seperti gambar di bawah ini. Tekan DONE. <img src="https://user-images.githubusercontent.com/10989147/115206269-9f64a580-a124-11eb-9ffe-958de4f73836.png" width="80%">
14. Selanjutnya kembali ke halaman GCP pada menu API & Services -> Credentials. Akan muncul OAuth 2.0 Client IDs yang baru saja kita buat. Langkah selanjutnya adalah menekan icon pencil untuk mengedit redirect URIs. <img src="https://user-images.githubusercontent.com/10989147/115206394-befbce00-a124-11eb-84cf-30abd7f16871.png" width="80%">
15. Pada bagian Authorized redirect URIs, lengkapi redirect URIs dengan daftar URI berikut:
    - https://nama-desa.desa.id/index.php/first/get_form_info
    - http://berputar.opensid.my.id/first/get_form_info <img src="https://user-images.githubusercontent.com/10989147/115206143-7d6b2300-a124-11eb-8692-8eb8a662f7cc.png" width="80%">
### Buat project script
16. Selanjutnya buat project Apps Script baru. Kunjungi https://www.google.com/script/start/ . Kemudian tekan Start Scripting. <img src="https://user-images.githubusercontent.com/10989147/115206605-f66a7a80-a124-11eb-91b3-cd97249cb5fa.png" width="80%">
17. Pada halaman dashboard Apps Script, tekan New Project <img src="https://user-images.githubusercontent.com/10989147/115206231-9673d400-a124-11eb-956f-52516773c622.png" width="80%">
18. Anda akan diarahkan pada halaman kerja untuk Project Apps Script yang baru. <img src="https://user-images.githubusercontent.com/10989147/115206182-86f48b00-a124-11eb-89b8-dfb8481d7930.png" width="80%">

<img src="" width="80%">
