## Backup

Proses _backup_ adalah proses membuat salinan data untuk menjaga kejadian kerusakan pada data SID. Kantor desa perlu menugaskan seorang staf untuk melakukan _backup_ secara rutin. Dianjurkan _backup_ dilakukan sedikitnya setiap minggu. File hasil _backup_ sebaiknya disimpan terpisah dari server SID, seperti di server cadangan. Ini untuk menjaga terjadinya kerusakan _hard drive_ di server SID.

_Backup_ yang perlu dilakukan secara rutin adalah:

1. Membuat salinan seluruh database SID, yang berisi data penduduk, daftar surat keluar, komentar web, analisis dsbnya
1. Membuat salinan folder _desa_, yang berisi semua file ubahan desa, termasuk template surat, gambar galeri, arsip surat, dsbnya

Berikut ini dijelaskan cara untuk membuat salinan seluruh database SID.

Untuk melakukan _Backup_ masuk ke laman tersebut dengan menekan _Database_ > _Backup/Restore_ > _Download_. Tampak seperti gambar berikut:

<img src="https://user-images.githubusercontent.com/51182125/61541119-3b9ddc00-aa69-11e9-97a4-880ceff82d2c.png" width="80%">

<img src="https://user-images.githubusercontent.com/51182125/61541123-3e003600-aa69-11e9-90d2-7d3bdee0630a.jpg" width="80%">

## Restore

Lakukan _restore_ database SID apabila terjadi kerusakan pada database SID yang ada, sehingga perlu dikembalikan ke status pada saat dilakukan _backup_ terakhir.

_Restore_ ini berfungsi untuk mengembalikan data _backup_ database SID ke dalam bentuk dan format aslinya. _Restore_ menggantikan seluruh isi database, sehingga data yang ada sebelumnya akan terhapus.

Untuk melakukan _Restore_, klik tombol _Browse_ setelah itu cari data yang sudah di _backup_ sebelumnya, lalu pilih data tersebut dan klik _Open_. Tampak seperti gambar berikut:

<img src="https://user-images.githubusercontent.com/51182125/61541122-3d679f80-aa69-11e9-9aa4-c78a68124c21.jpg" width="80%">


Apabila data _Backup_ sudah masuk ke sistem, selanjutnya klik tombol _Restore_.

<img src="https://user-images.githubusercontent.com/51182125/61541120-3b9ddc00-aa69-11e9-8cfd-11fcf264d669.png" width="80%">


_Catatan_:
* _Backup_ Data sebaiknya dilakukan 1 kali seminggu.
* Data yang di _Restore_ berformat _sql_.
