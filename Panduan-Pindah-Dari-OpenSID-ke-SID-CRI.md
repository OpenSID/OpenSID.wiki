Database yang dipergunakan OpenSID dan SID CRI 3.04 persis sama. Yang berbeda hanya scriptnya dan lokasi file di server.

Dengan demikian instalasi OpenSID bisa dipindahkan mempergunakan SID CRI tanpa mempengaruhi data yang sudah terkumpul.

Langkah untuk pindah dari OpenSID ke SID CRI (lakukan di server anda):

1. Backup semua script di server anda.
1. Delete semua script/file OpenSID di server, kecuali folder _desa_ yang berisi data ubahan desa (lihat gambar di bawah).
1. Unduh script SID CRI dari [http://sid.web.id](http://sid.web.id) atau peroleh variasi script SID CRI dari sumber lain.
1. Bongkar isi unduhan SID CRI dan letakkan di root directory server.
1. Pindahkan setting akses database yang ada di file _desa/config/database.php_ ke file _donjo-app/config/database.php_. Contoh file _desa/config/database.php_ ada di https://github.com/eddieridwan/OpenSID/blob/master/desa-contoh/config/database.php.
1. Pindahkan file logo di folder _desa/logo_ ke folder _assets/files/logo_.
1. Pindahkan semua surat export unduhan yang ada di folder _desa/arsip_ ke folder _surat/arsip_.
1. Pindahkan semua gambar artikel di folder _desa/upload/artikel_ ke folder _assets/files/artikel_. 
1. Pindahkan semua file dokumen di folder _desa/upload/dokumen_ ke folder _assets/files/dokumen_. 
1. Pindahkan semua gambar galeri di folder _desa/upload/galeri_ ke folder _assets/files/galeri_. 
1. Pindahkan semua sub-folder dan  file foto peta di folder _desa/upload/gis_ ke folder _assets/files/gis_.
1. Pindahkan semua foto pengguna di folder _desa/upload/user_pict_ ke folder _assets/files/user_pict_.
1. Pindahkan semua template surat _Export Doc_ yang telah diubah sesuai kebutuhan desa dari folder _desa/surat/export_ ke sub-folder masing-masing jenis surat di folder _surat_. Hanya pindahkan file .rtf untuk setiap jenis surat yang telah diubah. Untuk keterangan lebih lanjut, lihat [Mengubah template surat export doc](Mengubah-Template-Surat-Export).
1. Pindahkan semua template surat _Cetak_ yang telah diubah sesuai kebutuhan desa dari folder _desa/surat/print_ ke folder _surat/print_. Untuk keterangan lebih lanjut lihat [Mengubah template surat cetak](Mengubah-Template-Surat-Cetak).
1. Apabila instalasi SID CRI anda mengandung oprekan penampilan web, masukkan semua perubahan yang dilakukan di file _desa/css/desa-default.css_ ke ujung file _assets/front/css/default.css_, dan yang dilakukan di file _desa/css/desa-web.css_ ke ujung file _assets/front/css/first.css_. Contoh kedua file tersebut ada di https://github.com/eddieridwan/OpenSID/tree/master/desa-contoh/css. Untuk keterangan lebih lanjut lihat [Mengubah penampilan web](Mengubah-Penampilan-Web).
1. Instalasi SID CRI anda siap digunakan.

### Struktur Folder Desa

![Folder Desa](https://cloud.githubusercontent.com/assets/249563/16940193/a6715bf6-4dba-11e6-95cb-73db22a9612e.jpg)
