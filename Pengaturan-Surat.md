## Pengaturan Surat

Daftar surat yang disediakan oleh OpenSID dapat dilihat di laman _Pengaturan Surat_. Pergi ke laman _Pengaturan Surat_, dengan men-klik _Layanan Surat > Pengaturan Surat_.

Surat berlatar-belakang putih adalah jenis surat _sistem_ yang disediakan oleh rilis OpenSID. Surat jenis sistem tidak bisa dihapus. Jenis surat yang dibuat pengguna tampil dengan latar belakang oranye, dan bisa dihapus.

<img src="https://user-images.githubusercontent.com/33612251/58298705-ffeee900-7e0e-11e9-9d93-e75524f66deb.png" title="pengaturan-surat" width="80%">

## Menandai Surat Favorit

Supaya Manajemen Surat lebih efisien ada fasilitas di dalam OpenSID yang digunakan untuk menandai beberapa daftar surat menjadi surat favorit berdasarkan intensitas penggunaan daftar surat tersebut.

<img src="https://user-images.githubusercontent.com/33612251/58298847-9e7b4a00-7e0f-11e9-88d4-ff8f6365a81e.png" width="80%">

Untuk menjadikan surat favorit pergi ke laman _Pengaturan Surat_. Kemudian akan muncul daftar pilihan surat yang dan pilih surat yang ingin dijadikan surat favorit kemudian Klik pada icon Bintang.

<img src="https://user-images.githubusercontent.com/33612251/58299097-8b1cae80-7e10-11e9-93ed-136f4fae8147.png" width="80%">

Untuk hasilnya ada pada tab _Cetak Surat_.
<img src="https://user-images.githubusercontent.com/33612251/58299186-e5b60a80-7e10-11e9-98f3-5a89b1597d27.png" width="80%">

## Aktif/non-aktifkan Surat
Untuk mengaktifkan/non-aktifkan Surat, pergi ke halaman _Layanan Surat > Pengaturan Surat_,

<img src="https://user-images.githubusercontent.com/33612251/58299317-6ffe6e80-7e11-11e9-900c-ca9ba5bf79b6.png" width="80%">

Tunggu beberapa saat, ikon gembok akan menjadi terkunci dan ikon bintang disebelahnya akan menghilang.
<img src="https://user-images.githubusercontent.com/33612251/58299375-96bca500-7e11-11e9-852d-21da6ad35178.png" width="80%">

Kita cek efek dari non-aktif surat

<img src="https://user-images.githubusercontent.com/33612251/58299560-24989000-7e12-11e9-90d5-aac856308278.png" width="80%">

## Mengubah Data Surat

Untuk mengubah data surat (kode surat, judul surat), klik tombol seperti terlihat di gambar berikut. Setelah data diubah, klik _Simpan_ untuk menyimpan perubahan tersebut.

<img width="80%" alt="tombol-ubah-surat" src="https://user-images.githubusercontent.com/33612251/58299768-c8823b80-7e12-11e9-8fad-c150909ea856.png">

Tombol batal dan simpan untuk perubahan surat:
![](https://user-images.githubusercontent.com/33612251/58299836-fb2c3400-7e12-11e9-9d97-3f09f85b8e63.png) 

## Menghapus Surat

Surat bawaan sistem tidak bisa dihapus. Tapi surat yang ditambahkan desa dapat dihapus. Untuk menghapus surat, klik tombol seperti terlihat di gambar berikut. Setelah dikonfirmasi, surat tersebut akan terhapus.

<img width="80%" alt="tombol-hapus-surat" src="https://user-images.githubusercontent.com/33612251/58299936-52ca9f80-7e13-11e9-95db-091380b7acea.png">

Konfirmasi penghapusan surat:

![](https://user-images.githubusercontent.com/33612251/58300142-10559280-7e14-11e9-80ae-9dc6b03ef22b.png)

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

Penambahan surat baru akan menghasilkan unsur-unsur surat yang diperlukan, yang semuanya disimpan bersama-sama di folder khusus untuk surat itu, di folder _desa/surat_. Nama subfolder itu sama dengan _url_surat_ yang dijelaskan di atas. Unsur untuk suatu surat dijelaskan di [[Berbagi Surat]].

Setiap unsur surat tersebut berisi contoh saja, dan perlu disesuaikan dengan isi dan penampilan yang diinginkan.

Untuk menyesuaikan template _Cetak_, ikuti [Panduan Mengubah Template Surat Cetak](Mengubah-Template-Surat-Cetak). Template yang diubah ada di folder _desa/surat/[url_surat]_ dengan nama file <em>print_[url_surat].php</em>. Untuk melakukan perubahan ini, dibutuhkan pengetahuan PHP, HTML dan CSS.

Untuk menyesuaikan template _Export Doc_, ikuti [Panduan Mengubah Template Surat Export Doc](Mengubah-Template-Surat-Export). Template yang diubah ada di folder _desa/surat/[url_surat]_ dengan nama file <em>[url_surat].rtf</em>.

Untuk menyesuaikan form isian surat, ubah file form isian yang ada di folder <em>desa/surat/[url_surat]</em> dengan nama file <em>[url_surat].php</em>. Untuk melakukan perubahan ini, dibutuhkan pengetahuan PHP, HTML dan CSS.

