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
- [Panduan Teknis Membuat Credentials Google](#panduan-teknis-membuat-credentials-google)
  - [Membuat Akun Layanan](#membuat-akun-layanan)
  - [Membuat Kunci Akun Layanan](#membuat-kunci-akun-layanan)
- [Panduan Teknis Instalasi AppScript](#panduan-teknis-instalasi-appscript)
  - [Menyiapkan Script Untuk Impor Analisis](#menyiapkan-script-untuk-impor-analisis)
- [Panduan Pengguna Impor Survei Google Form](#panduan-pengguna-impor-survei-google-form)
  - [Panduan Mendapatkan id Google Form Untuk Impor Ananlisis](#panduan-mendapatkan-id-google-form-untuk-impor-analisis)

### Tentang Impor Survei Google Form

Fitur ini akan bermanfaat bagi desa untuk memasukkan data survei yang mengumpulkan data dari warga. Penggunaan Google Form memungkinkan pengisian data dilakukan secara mandiri oleh warge melalui Internet atau juga untuk fasilitasi pengisian data oleh petugas yang terjun ke lapangan. 

Contoh skenario penggunaan:

1. Buat google form untuk survei.
2. Petugas mendatangi warga membawa tablet (atau HP) , supaya petugas bisa langsung wawancara warga dan mengisikan data survei ke google form.
3. Setelah semua survei terisi, impor google form tersebut ke master analisis OpenSID.

Dengan skenario ini, penyiapan dan pengisian survei menggunakan kertas fisik bisa dihindari. Form kertas tetap bisa digunakan sebagai backup atau kalau arsip fisik diperlukan.

### Langkah Menggunakan Fitur Impor Google Form

1. Proses impor Google Form (struktur dan respons) menggunakan fasilitas Google API. Untuk itu diperlukan akun Google dan pemasangan Google App Script di akun tersebut. Sebaiknya desa membuat akun Google khusus untuk keperluan ini. Petunjuk menyiapkan akun Google untuk tujuan impor Google Form ada di tautan berikut: [[Menyiapkan Akun Google Untuk Impor Google Form]].

2. Setelah akun Google telah disiapkan, credentials/key untuk mengakses Google App Script yang telah dipasang perlu dimasukkan ke `Pengaturan > Aplikasi`. Cara memperoleh credentials tersebut dijelaskan di [[Memasang Credentials Google App Script]].

3. Setelah langkah (1) dan (2) berhasil dilakukan, fitur Impor Google Form siap digunakan. Sebelum digunakan tentunya Google Form yg akan digunakan perlu disiapkan dulu, disebarkan kepada responden dan ditunggu sampai isinya telah lengkap dan siap diimpor. 

4. Sebelum suatu Google Form dapat diimpor, diperlukan  ID dari Google Form tersebut. Untuk memperoleh ID Google Form, ikuti langkah di [[Memperoleh ID Google Form]].

5. Langkah (1) s/d (4) memerlukan keterampilan teknis dan sebaiknya dilakukan oleh petugas yg kompeten. Kalau langkah (1) s/d (4) telah dijalankan, Google Form di langkah (4) sudah siap diimpor. Petunjuk mengimpor Google Form yg telah siap dapat lihat di bawah.


### Panduan Teknis Membuat Credentials Google
Topik ini menunjukkan cara cepat mengautentikasi ke [Google Cloud API](https://cloud.google.com/apis) untuk tujuan pengujian. Ini tidak menunjukkan cara mengautentikasi ke non-Google Cloud API, seperti Google Maps Platform API. Untuk informasi tentang kunci API untuk Google Maps Platform API dan SDK.

Sebelum /, sebaiknya semua developer Google Cloud membaca topik [ringkasan Autentikasi](https://cloud.google.com/docs/authentication) terlebih dahulu untuk memahami cara kerja autentikasi di Google Cloud, termasuk [skenario dan strategi](https://cloud.google.com/docs/authentication#strategies) umum. Selain itu, sebelum menerapkan aplikasi ke lingkungan produksi, pastikan Anda telah membaca [Mengautentikasi sebagai akun layanan](https://cloud.google.com/docs/authentication/production).

Pranala luar: https://cloud.google.com/docs/authentication/getting-started

#### Membuat Akun Layanan
1. Di Cloud Console, buka halaman [Buat akun layanan](https://console.cloud.google.com/projectselector/iam-admin/serviceaccounts/create?supportedpurview=project&_ga=2.195113132.1099661839.1618978197-225386009.1576098262&_gac=1.60153567.1618885602.Cj0KCQjw1PSDBhDbARIsAPeTqre7UmOfExSg64W4U6pMDAdhxebknRc8NA0eGYBmqb5rj_XpOxHLFesaAgshEALw_wcB)
2. Pilih sebuah proyek
3. Di **Nama akun layanan**, masukkan nama. Cloud cConsole mengisi bidang **ID akun Layanan** berdasarkan nama ini.
4. Klik buat.
5. Klik bidang **Pilih peran** 
 Di bawah **Akses cepat**, klik **Dasar**, lalu klik **Pemilik**.
 > Catatan: Kolom **Peran** mempengaruhi resource mana yang dapat diakses akun layanan di project Anda. Anda dapat mencabut peran ini atau memberikan peran tambahan nanti. Dalam lingkungan produksi, jangan berikan peran Pemilik, Editor, atau Penampil. Untuk informasi lebih lanjut, lihat [Memberikan, mengubah, dan mencabut akses ke sumber daya.](https://cloud.google.com/iam/docs/granting-changing-revoking-access)
6. Kilk **Lanjutkan**
7. Klik **Selesai** untuk menyelesaikan pembuatan service account. Jangan tutup jendela browser Anda. Anda akan menggunakannya di langkah berikutnya.

#### Membuat Kunci Akun Layanan
1. Di Cloud Console, klik alamat email untuk akun layanan yang Anda buat.
2. Klik **Tombol**.
3. Klik **Tambahkan kunci**, lalu klik **Buat kunci baru**.
4. Klik **Buat**. File kunci JSON diunduh ke komputer Anda.
5. Klik **Tutup**.

### Panduan Teknis Google Apps Script
Google Apps Script adalah platform pengembangan aplikasi cepat yang mempercepat dan mempermudah pembuatan aplikasi bisnis yang terintegrasi dengan Google Workspace. Anda menulis kode dalam JavaScript modern dan memiliki akses ke perpustakaan bawaan untuk aplikasi Google Workspace favorit seperti Gmail, Kalender, Drive, dan banyak lagi.

#### Menyiapkan Script Untuk Impor Analisis
1. Masuk ke Akun Google Anda.
2. Kunjungi halaman https://script.google.com/home
3. Di kiri atas, klik **Proyek baru**.
4. Hapus kode apa pun di editor skrip dan tempelkan kode di bawah ini.
   https://github.com/OpenSID/OpenSID-Scripts/blob/main/GFormAnalisis.gs
5. Di bagian atas, klik simpan project.
6. Masukkan nama untuk script Anda dan klik **Ganti Nama**.
7. Langkah selanjutnya adalah mendeploy kode Apps Script. Klik **Deploy** -> **Manage Deployment**.
8. Kemudian tekan Create deployment.
9. Selanjutnya pilih tipe deployment. Pilih API Executable.
10. Isikan bagian Description. Kemudian klik **Change project type**.
11. Pada bagian bawah, kilk **Change Project**.
12. Masukkan GCP project number (terdapat pada dashboard project GCP). Kemudian tekan Set Project.
13. Deployment telah terhubung dengan Project GCP Baru Anda.
14. Kemudian kembali pada panel Deploy -> Manage Deployment.
15. Pilih Create Deployment kembali.
16. Pilih tipe deployment API Executable. Kemudian akan tampil modal berikut.
17. Isikan Description dan pilih hak akses dengan ‘Anyone with Google Account’. kemudian ketik Deploy.
18. Langkah selanjutnya adalah mengubah script ID yang ada pada menu pengaturan aplikasi OpenSID. Untuk mendapatkan script ID dari API yang baru di deploy, tekan Deploy -> Manage Deployment.
19. Pada bagian Deployment ID, tekan Copy.
20. Buka pengaturan aplikasi OpenSID Anda, kemudian tempelkan script ID pada variabel Api Gform id Script, lalu tekan simpan.
21. Selanjutnya kembali pada halaman GCP Project Anda. Tekan API & Services -> Credentials. Kemudian unduh OAuth 2.0 yang tadi sudah disesuaikan redirect url-nya.
22. Buka file dengan ektensi .json hasil download tersebut dengan text editor, copy seluruh isinya, kemudian paste di menu pengaturan aplikasi pada variable Api Gform Credential, setelah di copy klik simpan.

### Panduan Pengguna Impor Survei Google Form
1. Klik **Tambah Analisis Baru** kemudian klik **Impor dari Google Form** sesuai gambar <img src="https://user-images.githubusercontent.com/10989147/115686213-2c0c9f00-a383-11eb-891a-185312cea60f.png" width="80%">

2. Akan muncul dialog form untuk mengisi ID Google Form, kemudian Klik **Impor**. Di proses ini Anda akan diminta untuk login menggunakan akun Google Anda sebagai credential setelah selasai ikuti langkah selanjutnya.
   > Catatan: untuk mendapatakan ID Google Form lihat di [Panduan Mendapatkan id Google Form Untuk Impor Ananlisis](#panduan-mendapatkan-id-google-form-untuk-impor-analisis)
   <img src="https://user-images.githubusercontent.com/10989147/115686252-36c73400-a383-11eb-8451-eecb74f4f30d.png" width="80%">

3. Akan muncul modal form untuk mengisi pertanyaan dan data pendukung lainnya, isikan sesuai intruksi pada gambar kumudian klik **Lanjutkan** <img src="https://user-images.githubusercontent.com/10989147/115686258-39298e00-a383-11eb-996a-0a8211497fdf.png" width="80%">

4. Akan muncul modal form untuk mengisi jawaban, isikan data untuk entry nama analisis, tahun dan subjek analisis kemudian klik **Lanjutkan**. Sampai disini impor survei analisis dengan google form sudah selesai. <img src="https://user-images.githubusercontent.com/10989147/115686306-42b2f600-a383-11eb-84c1-5c00fed14842.png" width="80%">

5. Sinkronasi google form digunakan untuk mengsinkronasi ketika ada penambahan data dari google form bertujuan untuk tidak mengulangi proses dari 1-4. Untuk melakukan sinkronasi klik sesuai gambar. <img src="https://user-images.githubusercontent.com/10989147/115979293-40cd7a80-a5af-11eb-9d58-ffb6b274f9f5.png" width="80%">

### Panduan Mendapatkan id Google Form Untuk Impor Analisis
<p align="center">
   <a href="https://www.youtube.com/watch?v=5zelKvrkKAg">
      <img width="460" height="300" src="https://img.youtube.com/vi/5zelKvrkKAg/0.jpg">
   </a>
</p>

1. Anda dapat mendapatkan ID Google Form dari link URL Google Form Anda pada mode edit (bukan mode view/pratinjau). Selain itu, pastikan bahwa email yang Anda gunakan mendapatkan akses untuk mengedit Google Form tersebut. Sebagai contoh dapat digambarkan pada gambar berikut:
Gambar di bawah menunjukkan bahwa ID Google Form tersebut adalah **10LS50kT95xj_L4NxJaiIdFWCu-pUzAummP1OlhBlA48** <img src="https://user-images.githubusercontent.com/10989147/115256076-1c117700-a159-11eb-9ddc-c4b7f0423f36.png" width="80%">
2. Anda tidak dapat menggunakan ID Google Form pada mode view/pratinjau, seperti gambar di bawah ini. Kode **1FAIpQLSdBuc3X_qa91EKwhM7FEsVo2CBBjEKhevC2ZfkAOZW4czsMJA **bukan ID Google Form pada mode edit, sehingga kode tersebut tidak dapat digunakan. <img src="https://user-images.githubusercontent.com/10989147/115256043-1320a580-a159-11eb-9124-b614717a825b.png" width="80%">