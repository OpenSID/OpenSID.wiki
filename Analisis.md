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

## Impor Data Survei Google Form Ke Master Analisis
- [Tentang Impor Survei Google Form](#tentang-impor-survei-google-form)
- [Panduan Mendapatkan id Google Form Untuk Impor Ananlisis](#panduan-mendapatkan-id-google-form-untuk-impor-analisis)
- [Panduan Teknis Instalasi AppScript](#panduan-teknis-instalasi-appscript)

### Tentang Impor Survei Google Form
Fitur ini akan bermanfaat bagi desa untuk memasukkan data survei, seperti data SDGs yg sedang di lakukan desa. Contoh skenario penggunaan:
1. Buat google form untuk survei.
2. Petugas mendatangi warga membawa tablet (atau HP) , supaya petugas bisa langsung wawancara warga dan mengisikan data survei ke google form.
3. Setelah semua survei terisi, impor google form tersebut ke master analisis OpenSID.

Dengan skenario ini, penyiapan dan pengisian kertas fisik bisa dihindari. Form kertas tetap bisa digunakan sebagai backup atau kalau arsip fisik diperlukan.

### Panduan Mendapatkan id Google Form Untuk Impor Analisis
<p align="center">
   <a href="https://www.youtube.com/watch?v=5zelKvrkKAg">
      <img width="460" height="300" src="https://img.youtube.com/vi/5zelKvrkKAg/0.jpg">
   </a>
</p>

1. Anda dapat mendapatkan ID Google Form dari link URL Google Form Anda pada mode edit (bukan mode view/pratinjau). Selain itu, pastikan bahwa email yang Anda gunakan mendapatkan akses untuk mengedit Google Form tersebut. Sebagai contoh dapat digambarkan pada gambar berikut:
Gambar di bawah menunjukkan bahwa ID Google Form tersebut adalah **10LS50kT95xj_L4NxJaiIdFWCu-pUzAummP1OlhBlA48** <img src="https://user-images.githubusercontent.com/10989147/115256076-1c117700-a159-11eb-9ddc-c4b7f0423f36.png" width="80%">
2. Anda tidak dapat menggunakan ID Google Form pada mode view/pratinjau, seperti gambar di bawah ini. Kode **1FAIpQLSdBuc3X_qa91EKwhM7FEsVo2CBBjEKhevC2ZfkAOZW4czsMJA **bukan ID Google Form pada mode edit, sehingga kode tersebut tidak dapat digunakan. <img src="https://user-images.githubusercontent.com/10989147/115256043-1320a580-a159-11eb-9124-b614717a825b.png" width="80%">
3. Masukkan ID Google Form mode edit Anda pada isian Modal Impor Analisis seperti gambar di bawah ini. <img src="https://user-images.githubusercontent.com/10989147/115256062-19af1d00-a159-11eb-8051-0fbfced05921.png" width="80%">

### Panduan Teknis Instalasi AppScript
Asset link:
* https://github.com/OpenSID/OpenSID-Scripts/blob/main/GFormAnalisis.gs
* https://developers.google.com/apps-script/api/quickstart/php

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
19. Ubah nama project dan nama file sesuai yang Anda inginkan.
20. Akses Link Apps Script pada Asset 1. Kemudian copy pada halaman project baru Anda. Kemudian klik simpan.
21. Pastikan script berjalan dengan baik dengan menjalankan scriptnya. Pilih method “main” pada dropdown di bagian atas untuk dijalankan. Kemudian tekan Run. <img src="https://user-images.githubusercontent.com/10989147/115206125-793f0580-a124-11eb-8fd1-9a8cd58bcf9f.png" width="80%">
22. angkah selanjutnya adalah mendeploy kode Apps Script. Tekan Deploy -> Manage Deployment. <img src="https://user-images.githubusercontent.com/10989147/115206567-eeaad600-a124-11eb-8c2b-3893eeb72408.png" width="80%">
23. Kemudian tekan Create deployment. <img src="https://user-images.githubusercontent.com/10989147/115206212-907df300-a124-11eb-8d86-dc62b4e449f8.png" width="80%">
24. Selanjutnya pilih tipe deployment. Pilih API Executable. <img src="https://user-images.githubusercontent.com/10989147/115206320-ac819480-a124-11eb-98a1-a90044d13f3e.png" width="80%">
25. Isikan bagian Description. Kemudian tekan Change project type. <img src="https://user-images.githubusercontent.com/10989147/115206350-b4413900-a124-11eb-8855-b23f5c4ebd29.png" width="80%">
26. Pada bagian bawah, tekan Change Project. <img src="https://user-images.githubusercontent.com/10989147/115206278-a25f9600-a124-11eb-824f-e6a66a90b988.png" width="80%">
27. Masukkan GCP project number (terdapat pada dashboard project GCP). Kemudian tekan Set Project. <img src="https://user-images.githubusercontent.com/10989147/115206245-9a9ff180-a124-11eb-9599-ef4f5e72e2e0.png" width="80%"> <img src="https://user-images.githubusercontent.com/10989147/115206404-c15e2800-a124-11eb-8dd9-258b7c385858.png" width="80%">
28. Deployment telah terhubung dengan Project GCP Baru Anda. <img src="https://user-images.githubusercontent.com/10989147/115206278-a25f9600-a124-11eb-824f-e6a66a90b988.png" width="80%">
29. Kemudian kembali pada panel Deploy -> Manage Deployment. <img src="https://user-images.githubusercontent.com/10989147/115206357-b6a39300-a124-11eb-948f-3c7844f777e3.png" width="80%">
30. Pilih Create Deployment kembali. <img src="https://user-images.githubusercontent.com/10989147/115206212-907df300-a124-11eb-8d86-dc62b4e449f8.png" width="80%">
31. Pilih tipe deployment API Executable. Kemudian akan tampil modal berikut. <img src="https://user-images.githubusercontent.com/10989147/115206382-bc997400-a124-11eb-8bce-81aa1df48997.png" width="80%">
32. Isikan Description dan pilih hak akses dengan ‘Anyone with Google Account’. kemudian ketik Deploy. <img src="https://user-images.githubusercontent.com/10989147/115205863-311fe300-a124-11eb-900c-0415341f5485.png" width="80%">
33. Langkah selanjutnya adalah mengubah script ID yang ada pada menu pengaturan aplikasi OpenSID. Untuk mendapatkan script ID dari API yang baru di deploy, tekan Deploy -> Manage Deployment.
34. Pada bagian Deployment ID, tekan Copy. <img src="https://user-images.githubusercontent.com/10989147/115206111-75ab7e80-a124-11eb-9a5b-617586a74d39.png" width="80%">
35. Tempelkan script ID pada variabel Api Gform id Script, lalu tekan simpan. <img src="https://user-images.githubusercontent.com/10989147/115254089-39dddc80-a157-11eb-9648-95e4d7357609.png" width="80%">
36. Selanjutnya kembali pada halaman GCP Project Anda. Tekan API & Services -> Credentials. Kemudian unduh OAuth 2.0 yang tadi sudah disesuaikan redirect URIs nya. <img src="https://user-images.githubusercontent.com/10989147/115206371-b99e8380-a124-11eb-890c-82f7646a9369.png" width="80%">
37. Buka file dengan ektensi .json hasil download tersebut dengan text editor, copy seluruh isinya, kemudian paste di menu pengaturan aplikasi pada variable Api Gform Credential, setelah di copy klik simpan. <img src="https://user-images.githubusercontent.com/10989147/115254089-39dddc80-a157-11eb-9648-95e4d7357609.png" width="80%">