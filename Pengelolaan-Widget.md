## Laman Widget

<img src="https://cloud.githubusercontent.com/assets/249563/17466325/f2903d9c-5d3f-11e6-840b-1f66d4e194de.jpg" width="80%">

Seperti terlihat di gambar di atas, _widget_ adalah tampilan persegi empat di _sidebar_ yang menyediakan fitur-fitur seperti _Layanan Mandiri_, _Arsip Artikel_, _Lokasi Kantor Desa_, dan sebagainya.

Pengelolaan _widget_ dilakukan di laman Widget. Untuk ke laman Widget, klik <em>Admin Web > Widget</em>, seperti terlihat di gambar berikut.

<img src="https://user-images.githubusercontent.com/51182125/68836288-95977100-06ec-11ea-9c14-a69f33d22687.jpg" width="80%">

Ada tiga jenis widget:

1. **Sistem**, widget yang disediakan sistem. Widget sistem tidak bisa diubah atau dihapus.
1. **Statis**, widget yang dibuat pengguna, yang penerapannya mempergunakan script PHP, seperti halnya widget sistem.
1. **Dinamis**, widget yang dibuat pengguna, yang penerapannya sebagai script HTML.

## Menambah Widget

Untuk menambah widget, klik tombol _Tambah Widget Baru_, seperti terlihat di gambar berikut.

<img src="https://user-images.githubusercontent.com/51182125/68836725-8fee5b00-06ed-11ea-99ba-e62a4453e542.jpg" width="80%">

### Widget Dinamis

Untuk menambahkan widget _dinamis_, pilih jenis widget _dinamis_ dan isi form yang ditampilkan dengan script HTML yang diperlukan. Klik _Simpan_ untuk menyimpan script yang telah diisi itu.

<img src="https://user-images.githubusercontent.com/51182125/68839889-35a4c880-06f4-11ea-92f7-992d3e5fadf0.jpg" width="80%">

Script HTML widget _dinamis_ disimpan di database SID. Di <em>contoh_data_awal_[tgl].sql</em> yang ada di rilis OpenSID, disediakan contoh widget _dinamis_. Pelajari widget itu untuk melihat contoh script HTMl untuk menampilkan widget.

### Widget Statis

Sebelum menambahkan widget _statis_ di laman Widget, file script PHP yang menampilkan widget itu perlu dibuat dulu. File script file itu perlu disimpan di folder _desa/widget_.

Setelah file script PHP untuk widget tersebut selesai disusun, masukkan nama file script tersebut ke form isian seperti terlihat di gambar berikut.

<img src="https://user-images.githubusercontent.com/51182125/68838492-430c8380-06f1-11ea-8619-612c5c1bb89c.jpg" width="80%">


Contoh script PHP widget _sistem_ (bentuknya serupa dengan widget _statis_) dapat dilihat di folder <em>donjo-app/views/widgets</em>.

## Aktifkan/Non-aktifkan Widget

Untuk meng-aktifkan atau non-aktifkan suatu widget, klik tombol seperti terlihat di gambar berikut.

<img src="https://user-images.githubusercontent.com/51182125/68839907-3b021300-06f4-11ea-98b1-21c5d2bd5f62.jpg" width="80%">

Widget yang aktif akan ditampilkan di _sidebar_ website desa.

## Mengubah Urutan Penampilan Widget

Widget yang aktif akan ditampilkan di _sidebar_ web dengan urutan seperti tampak di laman Widget. Masing-masing widget bisa dinaikkan atau diturunkan dalam urutan ini dengan menekan tombol seperti terlihat di gambar berikut.

<img src="https://user-images.githubusercontent.com/51182125/68839918-3f2e3080-06f4-11ea-8cda-4862f58e17a2.jpg" width="80%">

## Mengubah Widget

Untuk mengubah isi suatu widget, klik tombol seperti terlihat di gambar berikut.

<img src="https://user-images.githubusercontent.com/51182125/68839919-3fc6c700-06f4-11ea-916d-922425e3eefc.jpg" width="80%">

### Mengubah Widget Dinamis

Di form yang ditampilkan, lakukan perubahan yang diinginkan dan klik _Simpan_ untuk menyimpan perubahan tersebut.

<img src="https://user-images.githubusercontent.com/51182125/68840905-2fafe700-06f6-11ea-9f5e-faf992c30ec6.jpg" width="80%">

### Mengubah Widget Statis

Perubahan penampilan widget statis dilakukan di file script PHP untuk widget yang bersangkutan. Widgetnya disimpan di folder _desa/widget_. Apabila nama file scriptnya berubah, perubahan itu perlu dilakukan juga di form berikut. Klik _Simpan_ untuk menyimpan perubahan tersebut.

<img src="https://user-images.githubusercontent.com/51182125/68841941-17d96280-06f8-11ea-9005-e2a9efabf0b7.jpg" width="80%">

### Mengubah Widget Sistem

Widget sistem tidak untuk diubah (tidak ada menu ubah untuk widget sistem di Admin Web > Widget).

Perhatikan bahwa semua widget sistem jenis statis, yaitu ada script php-nya. Apabila anda ingin menyesuaikan widget yang disediakan sistem, misalnya widget _Komentar_, caranya dengan membuat salinannya:

1. Copy _views/widgets/komentar.php_ ke _desa/widgets/komentar.php_
1. Ubah file _desa/widgets/komentar.php_ sesuai kebutuhan
1. Buat widget statis baru, mengikuti panduan di atas, dengan memasukkan nama file widget 'komentar.php'
1. Non-aktifkan widget sistem _Komentar_
1. Aktifkan widget baru anda dan sesuaikan urutannya menurut kebutuhan

## Menghapus Widget

Untuk menghapus suatu widget, klik tombol seperti terlihat di gambar berikut. Di dialog yang ditampilkan, klik _Ya_ untuk konfirmasi widget akan dihapus. Widget sistem tidak bisa dihapus.

<img src="https://user-images.githubusercontent.com/51182125/68841941-17d96280-06f8-11ea-9005-e2a9efabf0b7.jpg" width="80%">

Beberapa widget dapat dihapus sekaligus, dengan mencentang widget yang akan dihapus, dan kemudian menekan tombol _Hapus_, seperti terlihat di gambar berikut. Di dialog yang tampil, klik _Ya_ untuk konfirmasi. Widget sistem tidak akan terhapus.

<img src="https://user-images.githubusercontent.com/51182125/68846593-ec5a7600-06ff-11ea-802d-7861bb942330.jpg" width="80%">

## Mencari Widget

Untuk mencari widget berdasarkan judul dan isinya, masukkan kata yang dicari ke dalam kotak isian seperti terlihat di gambar berikut, dan klik _Cari_. Widget yang judul atau isinya berisi kata yang dicari akan ditampilkan.

<img src="(https://user-images.githubusercontent.com/51182125/68847756-c33ae500-0701-11ea-9369-a85d367152d4.jpg" width="80%">

## Memilah Widget

Daftar widget bisa dipilah berdasarkan status aktif atau tidak aktif. Untuk memilah daftar widget, pilih status yang diinginkan seperti terlihat di gambar berikut. Widget dengan status yang dipilih akan ditampilkan.

<img src="https://user-images.githubusercontent.com/51182125/68848173-74da1600-0702-11ea-8954-644d54821c42.jpg" width="80%">

## Pengaturan Widget

Bagi widget sistem yang dapat diubah settingnya oleh pengguna, kolom _Aksi_ di halaman Widget menampilkan tombol _Admin_ yang bila di-klik akan membuka halaman pengaturan widget yang bersangkutan.

<img width="80%" alt="tombol-setting-widget" src="https://user-images.githubusercontent.com/51182125/68848522-02b60100-0703-11ea-8f85-36c4835761d6.jpg">

<p>&nbsp;</p>

Sebagai contoh, pada widget _Media Sosial_, tombol _Admin_ akan membuka halaman pengaturan tautan untuk masing-masing jenis media sosial yang akan tampil di widget _Media Sosial_.

Contoh lainnya, untuk widget _Sinergi Program_, petunjuk halaman pengaturannya ada di [[Pengaturan Sinergi Program]].

