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
Subject atau sasaran analisis merupakan salah satu inputan wajib ketika membuat analisis, inputan ini akan menjadi acuan dalam menentukan object analisis yang akan di input ketika proses analisis nantinya. adapun subject yang tersedia adalah :
1. Penduduk
2. Keluarga/ KK
3. Rumah Tangga
4. Kelompok Masyarakat

## Menambah analisis baru

Untuk menambahkan analisis baru klik _Tambah Analisis Baru_ seperti terlihat di gambar berikut.

![analisis data](https://user-images.githubusercontent.com/5483330/131608904-7a2ba36d-a7c1-451b-921f-7bb97f46e8aa.jpg)

Atau impor data spesifikasi analisis berbentuk Excel dengan menekan tombol Impor Analisis, seperti terlihat di gambar berikut.

![Screen Shot 2021-09-08 at 13 19 05](https://user-images.githubusercontent.com/5483330/132458502-1d1a176a-beba-48f1-a012-ec1415cae349.jpg)
![Screen Shot 2021-09-08 at 13 16 39](https://user-images.githubusercontent.com/5483330/132458486-06dd4314-6b9c-42b0-ad21-fe3188112409.jpg)




### Penjelasan form isian Master Analisis

![Screen Shot 2021-09-08 at 13 37 38](https://user-images.githubusercontent.com/5483330/132458749-cb25edaa-e8e8-47b9-a635-73a61f82b923.png)


Nama Analisis	:  diisi dengan nama pendataan cth : Pendataan DDK 2017

Unit Analisis 	: Pilih Salah satu sesuai dengan kebutuhan pendataan

Satus Analisis	: Pilih salah satunya Tidak Terkunci atau terkunci

Bilangan Pembagi : diisi dengan angka contoh : 1

## Menghapus analisis

Untuk menghapus data analisis klik _Hapus Data_ seperti gambar berikut.

![hapus data](https://user-images.githubusercontent.com/5483330/131609518-05dff335-49ae-46e2-9aff-89f7a0960af6.jpg)


## Mengubah data analisis

Data analisis yang telah di input dapat di ubah dengan cara klik _tombol ubah_. Seperti gambar di bawah.

![ubah data](https://user-images.githubusercontent.com/5483330/131609951-7e8fa1a4-a497-4bc4-ae76-3859a7fcc73c.jpg)

## Rincian analisis

Rincian analisis di gunakan untuk menampilkan data pengaturan analisis, input data analisis, dan laporan analisis. Untuk melihat rincian analisis silakan klik rincian analisis seperti gambar di bawah.

 ![riancian - Screen Shot 2021-09-08 at 13 19 05](https://user-images.githubusercontent.com/5483330/132459468-43e16361-8490-433f-b4a9-0e3a8948c571.jpg)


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

Fitur ini akan bermanfaat bagi desa untuk memasukkan data survei yang mengumpulkan data dari warga. Penggunaan Google Form memungkinkan pengisian data dilakukan secara mandiri oleh warga melalui Internet atau juga untuk fasilitasi pengisian data oleh petugas yang terjun ke lapangan. 

Contoh skenario penggunaan:

1. Buat google form untuk survei.
2. Petugas mendatangi warga membawa tablet (atau HP) , supaya petugas bisa langsung wawancara warga dan mengisikan data survei ke google form.
3. Setelah semua survei terisi, impor google form tersebut ke master analisis OpenSID.

Dengan skenario ini, penyiapan dan pengisian survei menggunakan kertas fisik bisa dihindari. Form kertas tetap bisa digunakan sebagai backup atau kalau arsip fisik diperlukan.

### Langkah Menggunakan Fitur Impor Google Form

1. Proses impor Google Form (struktur dan respons) menggunakan fasilitas Google API. Untuk itu diperlukan akun Google dan pemasangan Google App Script di akun tersebut. Sebaiknya desa membuat akun Google khusus untuk keperluan ini. Petunjuk menyiapkan akun Google untuk tujuan impor Google Form ada di tautan berikut: [[Menyiapkan Akun Google Untuk Impor Google Form]].

2. Setelah akun Google disiapkan, credentials/key untuk mengakses Google App Script yang telah dipasang perlu dimasukkan ke `Pengaturan > Aplikasi`. Cara memperoleh credentials tersebut dijelaskan di [[Memasang Credentials Google App Script]].

3. Setelah langkah (1) dan (2) berhasil dilakukan, fitur Impor Google Form siap digunakan. Sebelum digunakan tentunya Google Form yg akan digunakan perlu disiapkan dulu, disebarkan kepada responden dan ditunggu sampai isinya telah lengkap dan siap diimpor. 

4. Sebelum suatu Google Form dapat diimpor, diperlukan  ID dari Google Form tersebut. Untuk memperoleh ID Google Form, ikuti langkah di [[Memperoleh ID Google Form]].

5. Langkah (1) s/d (4) memerlukan keterampilan teknis dan sebaiknya dilakukan oleh petugas yg kompeten. Kalau langkah (1) s/d (4) telah dijalankan, Google Form di langkah (4) sudah siap diimpor. Petunjuk mengimpor Google Form yg telah siap dapat lihat di bawah.



### Panduan Pengguna Impor Survei Google Form

#### Buat analisis baru dengan cara impor Google Form

1. Klik **Tambah Analisis Baru** kemudian klik **Impor dari Google Form** sesuai gambar <img src="https://user-images.githubusercontent.com/10989147/115686213-2c0c9f00-a383-11eb-891a-185312cea60f.png" width="80%">

2. Akan muncul dialog form untuk mengisi ID Google Form, kemudian Klik **Impor**. Di proses ini Anda akan diminta untuk login menggunakan akun Google Anda sebagai credential setelah selasai ikuti langkah selanjutnya.
   > Catatan: untuk mendapatakan ID Google Form lihat di [Panduan Mendapatkan id Google Form Untuk Impor Ananlisis](#panduan-mendapatkan-id-google-form-untuk-impor-analisis)
   <img src="https://user-images.githubusercontent.com/10989147/115686252-36c73400-a383-11eb-8451-eecb74f4f30d.png" width="80%">

3. Akan muncul modal form untuk mengisi pertanyaan dan data pendukung lainnya, isikan sesuai intruksi pada gambar kumudian klik **Lanjutkan** <img src="https://user-images.githubusercontent.com/10989147/115686258-39298e00-a383-11eb-996a-0a8211497fdf.png" width="80%">

4. Akan muncul modal form untuk mengisi jawaban, isikan data untuk entry nama analisis, tahun dan subjek analisis kemudian klik **Lanjutkan**. Sampai disini impor survei analisis dengan google form sudah selesai. <img src="https://user-images.githubusercontent.com/10989147/115686306-42b2f600-a383-11eb-84c1-5c00fed14842.png" width="80%">

Setelah langkah ini, master analisis telah lengkap dan data respon sudah diimpor. Analisis tersebut sudah siap untuk digunakan menampilkan evaluasi data yang diperlukan.

#### Mengimpor Respon Susulan

Jika Google Form masih digunakan untuk mengumpulkan data survei susulan (misalnya ada warga yg terlambat mengisi), respon susulan tersebut tetap dapat diimpor ke master analisis yg dihasilkan mengikuti petunjuk di atas.

5. Sinkronasi google form digunakan untuk mengsinkronasi ketika ada penambahan data dari google form bertujuan untuk tidak mengulangi proses dari 1-4. Untuk melakukan sinkronasi klik sesuai gambar. <img src="https://user-images.githubusercontent.com/10989147/115979293-40cd7a80-a5af-11eb-9d58-ffb6b274f9f5.png" width="80%">

