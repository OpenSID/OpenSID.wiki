Menu Keluarga digunakan untuk mengelola data keluarga, Tambah KK Baru, Tambah KK, Cetak KK, Status KK, Penyaringan data penduduk menurut alamat / jenis kelamin, dan Cari Penduduk.

Halaman panduan di bawah ini menjelaskan tampilan, tombol dan fitur di Menu Keluarga.

Penanganan beberapa kasus perubahan Keluarga dijelaskan di [[Tanya-jawab Keluarga]].

![kk1](https://user-images.githubusercontent.com/51182125/93002190-4665db00-f55f-11ea-80a7-24d580b03895.png)


### Daftar panduan yang ada yaitu : 

* [Tambah KK Baru](https://github.com/OpenSID/OpenSID/wiki/Keluarga#tambah-kk-baru)
* [Alur Kepala Keluarga Meninggal](https://github.com/OpenSID/OpenSID/wiki/Keluarga#alur-kepala-keluarga-meninggal)
* [Cetak KK](https://github.com/OpenSID/OpenSID/wiki/Keluarga#cetak-kk)
* [Unduh KK](https://github.com/OpenSID/OpenSID/wiki/Keluarga#unduh-kk)
* [Aksi Data Terpilih](https://github.com/OpenSID/OpenSID/wiki/Keluarga#aksi-data-terpilih)
* [Status KK](https://github.com/OpenSID/OpenSID/wiki/Keluarga#status-kk)
* [Saring KK](https://github.com/OpenSID/OpenSID/wiki/Keluarga#saring-kk)
* [Urutan KK](https://github.com/OpenSID/OpenSID/wiki/Keluarga#urutan-kk)
* [Cari Kepala Keluarga Penduduk](https://github.com/OpenSID/OpenSID/wiki/Keluarga#cari-kepala-keluarga-penduduk)
* [Cari Kumpulan KK](https://github.com/OpenSID/OpenSID/wiki/Keluarga#cari-kumpulan-kk)
* [Ubah Alamat Keluarga](https://github.com/OpenSID/OpenSID/wiki/Keluarga#ubah-alamat-keluarga)
* [Rincian Anggota Keluarga](https://github.com/OpenSID/OpenSID/wiki/Keluarga#rincian-anggota-keluarga)
* [Kartu Keluarga](https://github.com/OpenSID/OpenSID/wiki/Keluarga#kartu-keluarga)

## Tambah KK Baru

Tambah KK Baru berfungsi Untuk (Kepala) Keluarga Penduduk yang belum masuk pada database desa / penduduk Pindah datang dari luar desa, maka perlu dibuatkan KK baru, terdapat dua pilihan tambah KK
1. Tambah Penduduk Baru

![kk baru](https://user-images.githubusercontent.com/51182125/92997741-8ddc6f00-f53f-11ea-9c3a-3ad5d5fa17ad.png)

isi data Kepala Keluarga KK Baru
![kk3](https://user-images.githubusercontent.com/51182125/93001697-321fdf00-f55b-11ea-9c5b-b70c4600a005.png)
2. Tambah dari penduduk yang Sudah ada
Pilih dari penduduk yang sudah ada, kemudian isi nomor kartu keluarga

![pilih kepala keluarga baru](https://user-images.githubusercontent.com/35319600/52049988-c81f1580-2581-11e9-93f5-228476462102.png)
Catatan : Jika calon Kepala Keluarga baru tidak muncul, lakukan Pecah KK dari KK lama dari calon Kepala Keluarga Baru

data KK baru penduduk berhasil dibuat
![tmbhkk](https://user-images.githubusercontent.com/51182125/93002294-339fd600-f560-11ea-929a-220ae8cebf5c.png)

3. Tambah Anggota Keluarga
 
![2020-09-24_22h42_16](https://user-images.githubusercontent.com/48144047/94168895-531bf480-feb8-11ea-8cb2-57a0c12d9e11.png)

![2020-09-24_22h09_33](https://user-images.githubusercontent.com/48144047/94169773-67acbc80-feb9-11ea-8353-acbbd941d4c0.png)

jika semua kolom sudah terisi klik simpan

4. Pecah KK

Kependudukan > Keluarga > Pilih KK Penduduk > daftar Anggota Keluarga
![pecah kk](https://user-images.githubusercontent.com/35319600/52050441-226ca600-2583-11e9-8205-5c86923ee16c.png)
![pilih kepala keluarga baru](https://user-images.githubusercontent.com/35319600/52050761-2b11ac00-2584-11e9-866a-a7656c83afde.png)

[kembali ke daftar panduan](https://github.com/OpenSID/OpenSID/wiki/Keluarga#daftar-panduan-yang-ada-yaitu-)

## Alur Kepala Keluarga Meninggal
Kalau kepala keluarga meninggal, cara pengelolaan yg konsiten dengan ketentuan Dukcapil adalah sebagai berikut:

1. Di halaman Penduduk, ganti status dasar penduduk (kepala keluarga) yang bersangkutan menjadi mati.
2. Di halaman Keluarga, gunakan tombol aksi untuk pecah semua anggota keluarga yg ditinggal ke keluarga baru menggunakan No KK Sementera, dan pilihan kepala keluarga dari anggota
3. Nanti kalau keluarga baru tersebut sudah memperoleh Kartu Keluarga baru, ganti Nomor KK Sementara menjadi no KK baru

![image](https://user-images.githubusercontent.com/249563/156877829-6b6141de-9c5f-43fa-bfd1-0f71ab5fce71.png)

Perhatikan bahwa ketentuan Dukcapil mengatakan bahwa Nomor KK melekat pada Kepala Keluarga dan tidak bisa digunakan lagi jika Kepala Keluarga meninggal. Yaitu akan melanggar ketentuan jika kepala keluarga pada Nomor KK tersebut diganti misalnya dengan istri. Untuk dasar hukumnya, bisa lihat artikel https://disdukcapil.palangkaraya.go.id/penerbitan-kartu-keluarga-baru-karena-penggantian-kepala-keluarga/. 

[kembali ke daftar panduan](https://github.com/OpenSID/OpenSID/wiki/Keluarga#daftar-panduan-yang-ada-yaitu-)

## Cetak KK
Fungsi Cetak KK seluruh database Penduduk desa
![cetak kk](https://user-images.githubusercontent.com/35319600/52050892-86439e80-2584-11e9-9536-afffb2f451ec.png)
Ketika akan mencetak KK, terdapat checkbox apakah ingin menampilkan NIK dan KK, atau dilakukan _Sensor_ pada NIK dan KK.
![sensor nik](https://user-images.githubusercontent.com/51182125/93717757-15f6f000-fba2-11ea-8803-84c623469d54.png)

Print out
![hasilkk](https://user-images.githubusercontent.com/51182125/93717748-0aa3c480-fba2-11ea-92a8-c15e8b9a0565.png)

[kembali ke daftar panduan](https://github.com/OpenSID/OpenSID/wiki/Keluarga#daftar-panduan-yang-ada-yaitu-)

## Unduh KK
Fungsi Unduh KK untuk mengunduh data KK desa kedalam format excel
![unduh kk](https://user-images.githubusercontent.com/35319600/52051026-ec302600-2584-11e9-8873-147acc029cac.png)

[kembali ke daftar panduan](https://github.com/OpenSID/OpenSID/wiki/Keluarga#daftar-panduan-yang-ada-yaitu-)

## Aksi Data Terpilih
fungsi aksi data terpilih digunakan untuk menghapus / mencetak / mengunduh data KK yang dipilih
![aksi ganda](https://user-images.githubusercontent.com/35319600/52051335-e850d380-2585-11e9-845d-58a97f77f89e.png)

[kembali ke daftar panduan](https://github.com/OpenSID/OpenSID/wiki/Keluarga#daftar-panduan-yang-ada-yaitu-)

## Status KK
Status KK berfungsi untuk memilah data keluarga yang ingin ditampilkan berdasarkan : KK Aktif, KK hilang/ pindah / Mati, dan KK Kosong 
![pilah kk](https://user-images.githubusercontent.com/35319600/52051657-c441c200-2586-11e9-82ca-b8e910d2659d.png)

[kembali ke daftar panduan](https://github.com/OpenSID/OpenSID/wiki/Keluarga#daftar-panduan-yang-ada-yaitu-)

## Saring KK 
fungsi saring KK digunakan untuk mengetahui Kepala Keluarga KK di alamat tertentu (saring menurut dusun >> menurut RW >> menurut RT) dan jenis Kelamin (menyaring Kepala Keluarga KK sesuai jenis kelamin)
![pilah kk](https://user-images.githubusercontent.com/35319600/52051949-a2950a80-2587-11e9-9488-88fae2a38e4e.png)

[kembali ke daftar panduan](https://github.com/OpenSID/OpenSID/wiki/Keluarga#daftar-panduan-yang-ada-yaitu-)

## Urutan KK
untuk mengurutkan KK dari yang terbesar / dari yang terkecil
![pilah kk](https://user-images.githubusercontent.com/35319600/52052116-23540680-2588-11e9-833d-ab77d0af841a.png)

[kembali ke daftar panduan](https://github.com/OpenSID/OpenSID/wiki/Keluarga#daftar-panduan-yang-ada-yaitu-)

## Cari Kepala Keluarga Penduduk
di menu keluarga terdapat menu pencarian data penduduk yang berstatus kepala keluarga pada kk, 
![cari](https://user-images.githubusercontent.com/35319600/52053677-9a8b9980-258c-11e9-9afb-db95c7fd1a7c.png)

[kembali ke daftar panduan](https://github.com/OpenSID/OpenSID/wiki/Keluarga#daftar-panduan-yang-ada-yaitu-)

## Cari Kumpulan KK
![2020-09-24_23h16_13](https://user-images.githubusercontent.com/48144047/94173811-a42ee700-febe-11ea-82e8-6b6b5ffba827.png)

![2020-09-24_23h22_20](https://user-images.githubusercontent.com/48144047/94173974-d80a0c80-febe-11ea-9e79-9ba286f3e2ae.png)

Untuk mencari Kumpulan KK 
- Pilih Aksi Lainnya
- Pilih Kumpulan KK
- setelah menu cari kumpulan KK tampil, masukkan KK yang dicari maksimal 20 KK dengan pemisah koma (,)

[kembali ke daftar panduan](https://github.com/OpenSID/OpenSID/wiki/Keluarga#daftar-panduan-yang-ada-yaitu-)

## Ubah Alamat Keluarga
Perubahan nama alamat/lokasi penduduk dilakukan pada keluarga dan Perubahan ini berpengaruh pada setiap anggota keluarga. Berikut adalah langkah-langkah untuk mengubah alamat keluarga:

<img width="1280" alt="image" src="https://user-images.githubusercontent.com/249563/163321594-bdc5cb9f-cc75-44a7-9a32-7575c5538292.png">

<img width="1280" alt="image" src="https://user-images.githubusercontent.com/249563/163321760-72f0ffd2-2bbc-4d3d-b3a5-12c7f3d37f20.png">

[kembali ke daftar panduan](https://github.com/OpenSID/OpenSID/wiki/Keluarga#daftar-panduan-yang-ada-yaitu-)

## Rincian Anggota Keluarga
untuk melihat data anggota keluarga
![rincian kk](https://user-images.githubusercontent.com/35319600/52052545-5fd43200-2589-11e9-8713-b06ffaa50cbd.png)
didalam menu rincian Anggota Keluarga Terdapat beberapa fungsi - fungsi yaitu :
- Tambah Anggota Keluarga > digunakan untuk menambah anggota keluarga dari data penduduk
- Hapus Data Terpilih > digunakan untuk menghapus data yang dipilih
- Kartu Keluarga > tampilan KK dalam format Kartu keluarga
- Ubah Biodata Penduduk > digunakan untuk mengubah biodata Penduduk
- Pecah KK > digunakan untuk memecah / melepas penduduk dari KK lama
- Ubah status Hubungan Keluarga > untuk mengubah status hubungan keluarga dalam KK

![rincian kk](https://user-images.githubusercontent.com/35319600/52053239-66fc3f80-258b-11e9-8902-3b160f99071d.png)

[kembali ke daftar panduan](https://github.com/OpenSID/OpenSID/wiki/Keluarga#daftar-panduan-yang-ada-yaitu-)

## Kartu Keluarga
pada menu kartu keluarga ditampilkan mengikuti format kartu keluarga
didalam menu kartu keluarga terdapat fungsi fungsi yaitu :
- Tambah Anggota > digunakan untuk menambah anggota keluarga baru yang belum masuk database
- cetak > untuk mencetak Kartu Keluarga
- unduh > untuk mengunduh Kartu Keluarga dalam format word (.rtf)
- Daftar Anggota Keluarga > melihat rincian anggota keluarga
![kartu keluarga](https://user-images.githubusercontent.com/35319600/52054464-2dc5ce80-258f-11e9-81e1-42b6ca60917d.png)

[kembali ke daftar panduan](https://github.com/OpenSID/OpenSID/wiki/Keluarga#daftar-panduan-yang-ada-yaitu-)

## Video Tutorial
Video tutorial OpenSID Modul Kependudukan > Keluarga: https://youtu.be/svxQrttaMRs