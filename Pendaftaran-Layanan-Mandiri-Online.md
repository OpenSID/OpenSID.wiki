_Layanan Mandiri_ memungkinkan warga untuk mengakses data mereka sendiri (seperti biodata dan kartu keluarga) dan mengirimkan laporan kepada kantor desa melalui web desa.

Petunjuk penggunaan _Layanan Mandiri_ oleh pengunjung web ada di [[Layanan Mandiri]].

Mulai v22.02, Layanan Mandiri dapat dilakukan pendaftaran layanan mandiri oleh warga secara online, dan panduan ini akan membahas bagaimana cara langkah-langkah untuk mengaktifkan layanan mandiri dan proses pendaftaran sampai verifikasi.

Pendaftaran Akun Layanan mandiri Online ada pada halaman admin dan halaman layanan mandiri, yang memiliki fungsi dan peran masing-masing.

**Pada halaman admin/operator tentang :**
1. [Pengaturan Pendaftaran Layanan Mandiri Online](https://github.com/OpenSID/OpenSID/wiki/Pendaftaran-Layanan-Mandiri-Online#pengaturan-pendaftaran-layanan-mandiri-online)
2. [Pengaturan Konfigurasi Telegram](https://github.com/OpenSID/OpenSID/wiki/Pendaftaran-Layanan-Mandiri-Online#pengaturan-konfigurasi-telegram)
3. [Pengaturan Konfigurasi Email](https://github.com/OpenSID/OpenSID/wiki/Pendaftaran-Layanan-Mandiri-Online#pengaturan-konfigurasi-email)
4. [Proses Verifikasi Akun Layananan Mandiri oleh Operator](https://github.com/OpenSID/OpenSID/wiki/Pendaftaran-Layanan-Mandiri-Online#proses-verifikasi-akun-layananan-mandiri-oleh-operator)

**Pada halaman layanan mandiri tentang :**
1. [Proses Pendaftaran Akun Layanan Mandiri](https://github.com/OpenSID/OpenSID/wiki/Pendaftaran-Layanan-Mandiri-Online#proses-pendaftaran-akun-layanan-mandiri)
2. [Gagal Daftar Akun Layanan Mandiri](https://github.com/OpenSID/OpenSID/wiki/Pendaftaran-Layanan-Mandiri-Online#gagal-daftar-akun-layanan-mandiri)
3. [Berhasil Daftar Akun Layanan Mandiri](https://github.com/OpenSID/OpenSID/wiki/Pendaftaran-Layanan-Mandiri-Online#berhasil-daftar-akun-layanan-mandiri)
4. [Sudah Terdaftar Akun Layanan Mandiri](https://github.com/OpenSID/OpenSID/wiki/Pendaftaran-Layanan-Mandiri-Online#sudah-terdaftar-akun-layanan-mandiri)
5. [Belum Mendapatkan Persetujuan](https://github.com/OpenSID/OpenSID/wiki/Pendaftaran-Layanan-Mandiri-Online#belum-mendapatkan-persetujuan)
6. [Verifikasi Akun Telegram](https://github.com/OpenSID/OpenSID/wiki/Pendaftaran-Layanan-Mandiri-Online#verifikasi-akun-telegram)
7. [Verifikasi Akun Email](https://github.com/OpenSID/OpenSID/wiki/Pendaftaran-Layanan-Mandiri-Online#verifikasi-akun-email)

## Pengaturan Pendaftaran Layanan Mandiri Online
Fitur pendaftaran layanan mandiri dapat diatur apakah akan digunakan oleh desa untuk mengaktifkannya atau tidak dengan cara memilih Ya/tidak pada Halaman Pengaturan Layanan Mandiri seperti tampilan di bawah ini :

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/150997664-d9aec4d5-9fe8-492b-a291-37cbbc59bb81.PNG">

## Pengaturan Konfigurasi Email
Melakukan konfigurasi telegram agar dapat melakukan pengiriman pesan berupa otp ketika verifikasi telegram pada saat pendaftaran, serta akan ada pemberitahuan pesan berhasil verifikasi akun layanan mandiri melalui telegram. Masukan token pada tampilan di bawah ini, dan untuk mendapatkan token dengan membuat [[Bot Notifikasi Telegram]].

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/151011517-7dc0c079-1168-4ab1-acac-9b7d3ac4264c.png">

## Pengaturan Konfigurasi Email
Melakukan konfigurasi email agar dapat melakukan pengiriman pesan berupa otp ketika verifikasi email pada saat pendaftaran, serta akan ada pemberitahuan pesan berhasil verifikasi akun layanan mandiri melalui email. Adapaun konfigurasi email lebih lengkapnya ada di [[Pengaturan Konfigurasi Email]].

## Proses Pendaftaran Akun Layanan Mandiri
Proses pendaftaran akun layanan mandiri dilakukan oleh warga dengan klik Daftar pada halaman dibawah ini: 
<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/150998081-70f3e9eb-ec8d-46a9-9321-06603cc92bc4.PNG">

Kemudian mengisi data yang dibutuhkan:
1. Nama pendaftar layanan mandiri sesuai dengan nama di KTP;
2. Nomor NIK;
3. Nomor KK;
4. Tanggal lahir;
5. PIN.

Warga yang akan mendaftar akun layanan mandiri wajib mengunggah persyaratan yang telah ditetapkan berupa **scan KTP, scan KK, dan foto selfie dengan membawa KTP** sebagai dokumen verifikasi oleh pihak operator desa bahwa yang melakukan pendaftaran layanan mandiri secara online benar pemilik KTP yang bersangkutan. Dokumen yang diunggah berupa file _**gif, jpg, jpeg, png dan ukuran maksimal 1024 kb.**_

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/150998088-ca3ded00-4a0a-45a5-ae1b-26b093630a40.PNG">

## Gagal Daftar Akun Layanan Mandiri
Apabila warga dalam melakukan pendaftaran akun layanan mandiri mengalami gagal atau tidak dapat mendaftar maka menghubungi operator desa untuk konfirmasi penyebab gagal atau dapat melakukan pendaftaran secara offline.
<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/150998092-eb01748b-953d-4439-a088-b650aaec8a80.PNG">

## Berhasil Daftar Akun Layanan Mandiri
Warga yang berhasil mendaftar akun layanan mandiri harus verifikasi terlebih dahulu agar akun dapat diaktifkan oleh operator. verifikasi Akun dapat dilakukan dengan dua cara yaitu [verifikasi akun telegram](https://github.com/OpenSID/OpenSID/wiki/Pendaftaran-Layanan-Mandiri-Online#verifikasi-akun-telegram) dan [verifikasi akun email](https://github.com/OpenSID/OpenSID/wiki/Pendaftaran-Layanan-Mandiri-Online#verifikasi-akun-email). Cara melakukan verifikasi yaitu dengan tekan tombol verifikasi.
<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/150998104-30a5ab2c-9371-4eb3-a5cf-0c378ca587f3.PNG">

## Sudah Terdaftar Akun Layanan Mandiri
Warga yang sudah terdaftar di layanan mandiri, apabila melakukan pendaftaran ulang maka akan muncul pesan sudah terdaftar dan diarahkan untuk masuk dengan menekan tombol Masuk.

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/151020184-919a220f-069d-4489-8bd0-b0d4f99f80fa.PNG">

## Belum Mendapatkan Persetujuan
Warga yang sudah mendaftar akun layanan mandiri dan masih proses verifikasi untuk mendapatkan persetujuan dari operator desa maka belum dapat masuk ke Layanan Mandiri.

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/150998107-bb99f839-ba30-48c5-ac2c-f3ba8fd9fa02.PNG">

## Verifikasi Akun Telegram
Pada verifikasi akun telegram terdapat 4 langkah dalam prosesnya diantaranya :

**1. Link Verifikasi**

Langkah ini merupakan langkah bagaimana mendapatkan id telegram, yaitu dengan cari klik link pada poin 1 (satu).

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/150998427-77561636-5bc7-47b4-945b-cf673339f5a8.PNG">

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/151185761-c6fbe9bd-62e7-44a7-a77c-cac90263ba27.PNG">

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/151185779-849032e0-f339-4651-888d-03ddea0bec88.PNG">

**2. Masukan User ID**

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/150998429-af2e1c27-2be5-49b9-ab7e-bb970454fc98.PNG">

Pada langkah ini apabila ID yang di masukan tidak sesuai seperti yang telah didapatkan pada langkah 1 maka sistem tidak dapat mengirim OTP ke telegram, seperti pada tampilan dibawah  ini

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/150998431-6233db23-a18b-4c1c-943c-a5e6b981db31.PNG">

pada langkah ini apabila berhasil maka akan muncul pesan dan diarahkan ke langkah 3 seperti tampilan dibawah ini

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/150998434-5fda606e-81d9-4525-9dc2-2063e975edb4.PNG">

Lihat pesan di telegram berupa OTP yang nantinya dimasukan pada langkah 3.

<img width="600" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/151186989-f5abb478-b3cd-4ee8-a7ce-39155f61670c.jpeg">

**3. OTP Verifikasi**

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/151078835-9604cca4-db7b-4fdd-881f-efc7fcd8dea8.PNG">

pada langkah ini pengiriman otp verifikasi terbatas waktu, dan apabila melebihi waktu yang ditetapkan serta otp yang dimasukan tidak sesuai dengan yang telah dikirim ke telegram maka akan muncul pesan tidak berhasil dan kembali ke lagkah 2 seperti tampilan dibawah ini 

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/150998419-d3080a09-dd14-4b6f-a5ee-5b5f9b7bf653.PNG">

Apabila berhasil verfikasi maka akan ada pesan dikirimkan ke Telegram dan langsung diteruskan ke langkah 4.

<img width="600" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/151187001-56da46d4-a5dd-465c-89fd-30b095106098.jpeg">

**4. Status Verifikasi**  

Status verifikasi merupakan pemberitahuan bahwa akun telegram sudah berhasil diverifikasi.

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/150998424-f622c9ba-a1c3-46c3-9885-a238fcf0c572.PNG">

## Verifikasi Akun Email
Pada verifikasi akun email terdapat 4 langkah dalam prosesnya diantaranya :

**1. Persiapkan Email**

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/150999098-eb52bbf0-2f4b-4fe0-b0c6-310e8ac5b543.PNG">

**2. Masukan Alamat Email**

pada langkah ini, sistem akan mengirim otp ke email sesuai dengan alamat yang dimasukan.

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/150999101-975efd9e-1a03-42a9-9dc8-8c14f1c9d939.PNG">

pada langkah ini apabila berhasil maka akan muncul pesan dan diarahkan ke langkah 3 seperti tampilan dibawah ini

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/150999114-4cecf8de-1057-4d0a-8e45-46d8e9ad6c34.PNG">

Lihat pesan di email berupa OTP yang nantinya dimasukan pada langkah 3.

<img width="600" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/151185889-3eb3338f-90a7-4ef5-aa1f-c7c625cc38e3.PNG">

**3. OTP Verifikasi**

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/151078864-e070f7f9-102b-4751-8487-ccaa113ac4c0.PNG">

pada langkah ini pengiriman otp verifikasi terbatas waktu, dan apabila melebihi waktu yang ditetapkan serta otp yang dimasukan tidak sesuai dengan yang telah dikirim ke email maka akan muncul pesan tidak berhasil seperti tampilan dibawah ini 

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/150999120-2e9da2eb-0d42-4fcd-815c-dfb24d1a53b9.PNG">

Apabila berhasil verfikasi maka akan ada pesan dikirimkan ke email dan langsung diteruskan ke langkah 4.

<img width="600" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/151185930-8337f193-01bc-47c9-985b-2afc574b461b.PNG">

**4. Status Verifikasi**

Status verifikasi merupakan pemberitahuan bahwa akun telegram sudah berhasil diverifikasi.

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/150999091-e7d64c1e-f7d5-4863-be3b-80558e6f1646.PNG">

## Proses Verifikasi Akun Layananan Mandiri oleh Operator
Proses verifikasi akun layanan mandiri oleh operator dapat dilakukan dengan langkah berikut:
1. Operator memantau jumlah pendaftar layanan mandiri yang perlu diverifikasi, kemudian klik lihat detail seperti pada tampilkan di bawah ini 

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/150997676-e68b4c7e-4e67-4944-b7e7-1b7bd1ae2857.PNG">

2. Pada kolom aksi terdapat tombol dengan icon mata, kemudian klik untuk melihat detail nama dan dokumen yang telah di unggah.

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/151085424-75462eda-ed2f-42e0-b696-139d3c359434.PNG">

3. Operator mengecek semua dokumen yang telah diunggah, pilih pemberitahuan berhasil verifikasi dan disetujui dengan memilih "kirim pemberitahuan verifikasi melalui:" email atau telegram, kemudian tekan tombol "**Verifikasi**".

<img width="960" alt="2020-12-29_09h15_30" src="https://user-images.githubusercontent.com/68048807/151084217-5ab4e3d5-24c8-4277-ba74-0ccd1251dc62.PNG">