Setelah tombol Tambah Data atau Ubah Data diklik di halaman modul data (lihat [[Struktur Halaman Modul]]), sistem akan menampilkan form isian di mana data yang bersangkutan dapat diisi atau diubah.

Ada dua bentuk form isian:

* Form Isian Biasa
* Form Isian Modal

Masing-masing bentuk dijelaskan berikut ini.

## Form Isian Biasa

Form Isian Biasa menggantikan tampilan halaman modul. Contoh form isian ini terlihat di gambar berikut. Gambar itu juga menunjukkan unsur yang umum ditemukan di form isian.

![form-isian-biasa](https://user-images.githubusercontent.com/249563/45581805-3cba2600-b8f9-11e8-92a2-0f513ec33f03.jpg)

Unsur Form Isian Biasa dijelaskan berikut ini:

* di bagian atas sering ditemukan tombol untuk kembali ke halaman daftar data terkait. Dalam contoh di gambar di atas, tombol itu akan navigasi ke halaman Daftar Staf Pemerintahan Desa
* kolom isian data adalah tempat mengisi atau mengubah data. Seperti terlihat di contoh di atas, kolom isian bisa terdiri dari satu atau lebih bagian.
* tombol _Batal_, di bagian bawah kiri, yang akan mengembalikan data ke bentuk semula sebelum dilakukan perubahan.
* tombol _Simpan_, di bagian bawah kanan, yang akan menyimpan perubahan data. Sesudah diklik, sistem akan navigasi ke halaman daftar data dari mana form isian ini dibuka. Pada contoh di gambar di atas, sesudah tombol _Simpan_ diklik, sistem akan menampilkan halaman Daftar Staf Pemerintahan Desa.

## Form Isian Modal

Form Isian Modal ditampilkan sebagai form _modal_ di atas halaman modul. Contoh form isian ini terlihat di gambar berikut. Gambar itu juga menunjukkan unsur yang umum ditemukan di form isian.

<img width="683" alt="image" src="https://github.com/OpenSID/OpenSID/assets/57283157/13f38f2d-ed1a-4a50-a354-12f0ce8145d6">

Unsur Form Isian Modal dijelaskan berikut ini:

* kolom isian data adalah tempat mengisi atau mengubah data.
* tombol _Simpan_, di bagian bawah kanan dengan warna biru, yang akan menyimpan perubahan data. Sesudah diklik, form isian akan ditutup, sehingga halaman data semula (yang ada di bawah form isian) akan terlihat kembali.
* tombol _Tutup_, di bagian bawah di sebelah kiri tombol _Simpan_ dengan warna biru, yang akan menutup form isian tanpa menyimpan perubahan data. Sesudah diklik, form isian akan ditutup, sehingga halaman data semula (yang ada di bawah form isian) akan terlihat kembali.
* tombol _Batal_, di bagian bawah di sebelah kiri dengan warna merah, yang akan mengembalikan data pada isian semula.
* tombol _x_, di bagian atas di sebelah atas dengan warna abu-abu, yang akan menutup form isian tanpa menyimpan perubahan data. Sesudah diklik, form isian akan ditutup dan dibersihkan dari input yang ada sebelumnya.

*catatan : **tombol batal hanya digunakan jika pada modal terdapat input data**

Contoh : 
- Modal menggunakan tombol batal. (benar)
<img width="305" alt="image" src="https://github.com/OpenSID/OpenSID/assets/57283157/91118c6f-1cda-4769-86a1-1dc32f859fd3">

- Modal menggunakan tombol tutup. (benar)
<img width="317" alt="image" src="https://github.com/OpenSID/OpenSID/assets/57283157/81ff0d6f-9499-4376-ad9e-050b86ee085a">

- Modal yang seharusnya menggunakan tombol batal namun yang digunakan adalah tombol tutup. (salah)
<img width="307" alt="image" src="https://github.com/OpenSID/OpenSID/assets/57283157/57748e46-a766-464e-b232-8852b526b9d1">

Jika hanya untuk menampilkan informasi semetara atau untuk melakukan konfirmasi, bisa menggunakan sweetallert.
Contoh : 
<img width="167" alt="image" src="https://github.com/OpenSID/OpenSID/assets/57283157/acfa1d41-21ed-4816-b6c1-8aaffee50470">
