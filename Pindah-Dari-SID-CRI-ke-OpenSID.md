Database yang dipergunakan OpenSID dan SID CRI 3.04 persis sama. Yang berbeda hanya scriptnya dan lokasi file di server.

Jadi pengguna SID CRI bisa pindah ke OpenSID tanpa mempengaruhi data yang sudah terkumpul.

Langkah untuk pindah dari SID CRI ke OpenSID (lakukan di server anda):

1. Backup semua script di server anda.
1. Buat folder desa dengan struktur seperti di gambar di bawah.
1. Pindahkan semua surat export unduhan yang ada di folder _surat/arsip_ ke folder _desa/arsip_.
1. Pindahkan setting akses database yang ada di file donjo-app/config/database.php ke file _desa/config/database.php_. Contoh file ini ada di https://github.com/eddieridwan/OpenSID/blob/master/desa-contoh/config/database.php.
1. Apabila instalasi SID CRI anda mengandung oprekan penampilan web, masukkan semua perubahan yang dilakukan ke dalam file _desa-default.css_ dan _desa-web.css_ di folder _desa/css_. Contoh kedua file tersebut ada di https://github.com/eddieridwan/OpenSID/tree/master/desa-contoh/css. Untuk keterangan lebih lanjut lihat [Mengubah penampilan web](Mengubah-Penampilan-Web).
1. Pindahkan file logo di folder _assets/files/logo_ ke folder _desa/logo_.
1. Pindahkan semua template surat _Export Doc_ yang telah diubah sesuai kebutuhan desa dari sub-folder masing-masing jenis surat di folder _surat_ ke folder _desa/surat/export_. Hanya pindahkan file .rtf untuk setiap jenis surat yang telah diubah. Untuk keterangan lebih lanjut, lihat [Mengubah template surat export doc](Mengubah-Template-Surat-Export).
1. Pindahkan semua template surat _Cetak_ yang telah diubah sesuai kebutuhan desa dari folder _surat/print_ ke folder _desa/surat/print_. Untuk keterangan lebih lanjut lihat [Mengubah template surat cetak](Mengubah-Template-Surat-Cetak).
* folder _desa/upload/artikel_ : dipakai oleh sistem untuk menyimpan, secara otomatis, file gambar artikel yang diunggah oleh pengguna
* folder _desa/upload/dokumen_ : dipakai oleh sistem untuk menyimpan, secara otomatis, file dokumen lampiran artikel yang diunggah oleh pengguna
* folder _desa/upload/galeri_ : dipakai oleh sistem untuk menyimpan, secara otomatis, file gambar galeri yang diunggah oleh pengguna
* folder _desa/upload/gis/area_ : dipakai oleh sistem untuk menyimpan, secara otomatis, file gambar area peta yang diunggah oleh pengguna
* folder _desa/upload/gis/garis_ : dipakai oleh sistem untuk menyimpan, secara otomatis, file gambar obyek garis peta yang diunggah oleh pengguna
* folder _desa/upload/gis/lokasi_ : dipakai oleh sistem untuk menyimpan, secara otomatis, file gambar lokasi peta yang diunggah oleh pengguna
* folder _desa/upload/user_pict_ : dipakai oleh sistem untuk menyimpan, secara otomatis, file gambar pengguna yang diunggah oleh pengguna

![Folder Desa](https://github.com/eddieridwan/sid304-jms-wiki-images/blob/master/folder%20desa.jpg)
