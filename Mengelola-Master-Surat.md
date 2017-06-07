## Tabel Master Surat

Daftar surat yang disediakan oleh SID dapat dilihat di laman _Master Surat_. Pergi ke laman _Master Surat_, dengan men-klik _Cetak Surat > Master Surat_.

Surat berlatar-belakang kuning adalah jenis surat _sistem_ yang disediakan oleh rilis OpenSID. Surat jenis sistem tidak bisa dihapus. Jenis surat yang dibuat pengguna tampil dengan latar belakang putih.

<img src="https://cloud.githubusercontent.com/assets/249563/24392055/3cc66db6-13cd-11e7-8ca5-a032937719f4.jpg" title="master-surat" width="80%">

## Menandai Surat Favorit

Supaya Manajemen Surat lebih efisien ada fasilitas di dalam OpenSID yang digunakan untuk menandai beberapa daftar surat menjadi surat favorit berdasarkan intensitas penggunaan daftar surat tersebut.

<img src="http://imagizer.imageshack.us/a/img922/313/vwG4WI.png" width="80%">

Untuk menjadikan surat favorit pergi ke laman _Master Surat_. Kemudian akan muncul daftar pilihan surat yang dan pilih surat yang ingin dijadikan surat favorit kemudian Klik pada icon Bintang.

<img src="http://imagizer.imageshack.us/a/img923/9800/UwiuJl.png" width="80%">

Kemudian akan muncul notifikasi "Ubah Surat Keterangan Pengantar dalam daftar surat Favorit?" kemudian pilih "ya".
<img src="http://imagizer.imageshack.us/a/img921/6353/j1SMk1.png" width="80%">

Untuk hasilnya ada pada tab _Cetak Surat_.
<img src="http://imagizer.imageshack.us/a/img922/4575/GqKeYg.png" width="80%">

## Aktif/non-aktifkan Surat
Untuk mengaktifkan/non-aktifkan Surat, pergi ke halaman _Cetak Surat > Master Surat_,

Gambar 1.

<img src="https://cloud.githubusercontent.com/assets/19701605/23367604/65094556-fd3d-11e6-9009-58981cd96e93.png" width="80%">

akan tampil gambar berikut

Gambar 2

<img src="https://cloud.githubusercontent.com/assets/19701605/23367607/656c7bb2-fd3d-11e6-8202-6ff755c4fef3.png" width="80%">

klik Ya tunggu beberapa saat, icon gembok akan terkunci

Gambar 3

<img src="https://cloud.githubusercontent.com/assets/19701605/23367605/655062a6-fd3d-11e6-8c6a-e06a6c045ecc.png" width="80%">

Kita cek efek dari non-aktif surat

Gambar 4

<img src="https://cloud.githubusercontent.com/assets/19701605/23367606/65619fb2-fd3d-11e6-9548-ee016c3ed77b.png" width="80%">


## Menambah Surat Baru

Apabila desa anda memerlukan jenis surat yang belum disediakan SID, anda dapat menambah jenis surat baru dengan menekan tombol _Tambah Surat Baru_.

<img src="https://cloud.githubusercontent.com/assets/249563/18462938/fb9f1b7a-79b8-11e6-9306-70dd062f83d1.jpg" width="80%">

### Form Surat Baru

Form isian untuk surat baru akan ditampilkan.

Isi _Kode/Klasifikasi Surat_ dengan kode klasifikasi surat yang menjelaskan kategori surat tersebut untuk memudahkan pengarsipan. Contoh daftar kode klasifikasi surat dapat ditemukan di
https://docs.google.com/file/d/0B5oOxjjjp5iDMFJJSy1Oa0c1ZE0/view.

Isi _Nama Layanan_ dengan nama surat yang harus unik, yang belum dipergunakan di tabel _Master Surat_. Nama surat ini akan digunakan oleh sistem untuk menghasilkan _url_surat_ yang nantinya dipakai untuk penamaan berkas yang berkaitan dengan surat tersebut (seperti berkas form isian, template cetak langsung dan template export doc).

Pilih apakah pemohon surat adalah warga desa atau penduduk dari luar desa. Pilihan ini akan menentukan template mana yang akan digunakan untuk berkas awal (form isian, template cetak langsung dan template export doc) untuk surat baru itu. Template untuk warga desa mengambil data dari data penduduk di database SID, sedangkan template untuk non-warga mengambil semua data dari isian pengguna.

Klik _Simpan_ untuk menyimpan surat baru itu.

<img width="80%" alt="form-surat-baru" src="https://cloud.githubusercontent.com/assets/249563/26624260/b2e70116-4633-11e7-9d6a-44d6a17880b2.png">

### Menyesuaikan Surat Baru

Setelah disimpan, surat baru itu akan tampil di laman _Cetak Surat_, siap untuk di-klik.

<img src="https://cloud.githubusercontent.com/assets/249563/18462936/fb333964-79b8-11e6-86b1-cdd0375918b0.jpg" width="80%">

Penambahan surat baru juga menghasilkan unsur-unsur surat lainnya, yang semuanya disimpan bersama-sama di folder khusus untuk surat itu, di folder _desa_, yang namanya adalah _url_surat_ yang dijelaskan di atas. Unsur untuk surat dengan _url_ <em>surat_baru</em> mencakup:

1. Form isian untuk surat baru itu, misalnya <em>desa/surat/surat_baru/surat_baru.php</em>
1. Template _Cetak_ untuk surat baru itu, misalnya <em>desa/surat/surat_baru/print_surat_baru.php</em> Jika surat _cetak langsung_ tidak diperlukan, hapus file ini. Setelah dihapus, tombol _Cetak_ tidak akan tampil di form isian untuk surat yang bersangkutan.
1. Template _Export Doc_ untuk surat baru itu, misalnya <em>desa/surat/surat_baru/surat_baru.rtf</em>
1. Contoh script untuk menyediakan data <em>drop-down</em> (seperti pilihan _pekerjaan_) bagi surat untuk pemohon non_warga, misalnya <em>desa/surat/surat_baru/data_form_surat_baru.php</em>

Setiap unsur surat tersebut di atas berisi contoh saja, dan perlu disesuaikan dengan isi dan penampilan yang diinginkan.

Untuk menyesuaikan template _Cetak_, ikuti [Panduan Mengubah Template Surat Cetak](Mengubah-Template-Surat-Cetak). Template yang diubah ada di folder _desa/surat/[url_surat]_ dengan nama file <em>print_[url_surat].php</em>. Untuk melakukan perubahan ini, dibutuhkan pengetahuan PHP, HTML dan CSS.

Untuk menyesuaikan template _Export Doc_, ikuti [Panduan Mengubah Template Surat Export Doc](Mengubah-Template-Surat-Export). Template yang diubah ada di folder _desa/surat/[url_surat]_ dengan nama file <em>[url_surat].rtf</em>.

Untuk menyesuaikan form isian surat, ubah file form isian yang ada di folder <em>desa/surat/[url_surat]</em> dengan nama file <em>[url_surat].php</em>. Untuk melakukan perubahan ini, dibutuhkan pengetahuan PHP, HTML dan CSS.

## Menghapus Surat

    Siapa yang dapat membantu?: Menulis petunjuk cara menghapus surat.