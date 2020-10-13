Gunakan modul _Wilayah Administratif_ untuk mengelola data Dusun, RW dan RT. Data wilayah ini digunakan untuk menentukan tempat tinggal Keluarga dan Penduduk.
![dusun](https://user-images.githubusercontent.com/51182125/90317425-ac0c7a80-df53-11ea-9f64-341df4d491ba.png)

Struktur wilayah yang digunakan OpenSID adalah sebagai berikut:

* desa terdiri dari beberapa dusun
* dusun terdiri dari beberapa RW
* RW terdiri dari beberapa RT

Data wilayah ini akan terisi secara otomatis pada waktu mengimpor data penduduk menggunakan fitur di modul [[Database]].

Modul _Wilayah Administratif_ ini bisa digunakan untuk mengubah data wilayah atau untuk menambahnya satu per satu.

Sebutan untuk wilayah dusun dapat diubah di modul Pengaturan [[Aplikasi]] sesuai dengan sebutan yang digunakan di desa Anda. 

## Mengisi Data Dusun

Untuk menambah dusun, klik tombol _Tambah Dusun_ seperti di gambar berikut ini.

![tmbahdusun](https://user-images.githubusercontent.com/51182125/90532718-c5a30180-e1a1-11ea-9d97-68a99a84a86c.png)

Pada form yang ditampilkan, isi data yang diperlukan dan klik tombol _Simpan_ untuk menyimpan data isian.

![form-isian-dusun](https://user-images.githubusercontent.com/249563/45415647-339b4000-b6d2-11e8-84f6-329224a8b1bb.jpg)

## Mengisi Peta Dusun

Untuk menambah peta dusun, klik tombol _peta_ seperti di gambar berikut ini.

![peta dusun](https://user-images.githubusercontent.com/51182125/90317672-402b1180-df55-11ea-8855-ced6e0056811.png)

terdapat dua pilihan peta yaitu _peta lokasi kantor dusun_ dan _peta wilayah kantor dusun_, kedua peta ini akan ditampilkan pada petaSID baik di admin maupun di Website

Pada peta yang ditampilkan, ubah peta dan klik tombol _Simpan_ untuk menyimpan data isian.

atau bisa menggunakan Import file GPX KML ke Peta, panduannya ada di [[Import file GPX KML ke Peta]]
![petadusun](https://user-images.githubusercontent.com/51182125/90318095-3f47af00-df58-11ea-8ce8-5ff41e610e1d.png)


## Mengisi Data RW


Untuk menambah data RW tekan rincian pada Dusun yang akan ditambahkan data RW. 

Kalau desa Anda tidak memiliki RW, tidak perlu menambah data RW. _RW kosong_ yang disediakan, dengan tampilan '-', dapat digunakan untuk menambah RT.

![rw](https://user-images.githubusercontent.com/51182125/90528199-8d4cf480-e19c-11ea-84b7-53641f7226eb.png)

Di halaman rincian dusun, tekan tombol _Tambah RW_ seperti terlihat di gambar di atas.

Di form isian yang ditampilkan, isi data RW dan tekan _Simpan_ untuk menyimpan data isian.

![form-isian-rw](https://user-images.githubusercontent.com/249563/45415651-339b4000-b6d2-11e8-98f6-17e80a3fa75f.jpg)

## Mengisi Data RT

Untuk menambah data RT tekan rincian pada RW yang akan ditambahkan data RT.  

![rt](https://user-images.githubusercontent.com/51182125/90531736-a061c380-e1a0-11ea-8dff-9724e82c8e05.png)

Di halaman rincian RW, tekan tombol _Tambah RT_ seperti terlihat di gambar di atas.

Di form isian yang ditampilkan, isi data RT dan tekan _Simpan_ untuk menyimpan data isian.

![form-isian-rt](https://user-images.githubusercontent.com/249563/45415648-339b4000-b6d2-11e8-84c5-237c7ec9d4e3.jpg)

## Cetak Peta Wilayah Administratif (Premium)
* Menampilkan Legenda Wilayah Desa/Dusun/RW/RT
* Warna Wilayah di peta bisa di kustomisasi sesuai pilihan warna
* Fitur Cetak peta tersedia di semua halaman admin dan web
