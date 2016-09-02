Pada dasarnya database yang dipergunakan OpenSID dan SID CRI 3.04 sama. Yang berbeda hanya scriptnya dan lokasi file di server.

Dengan demikian instalasi SID CRI bisa dipindahkan mempergunakan OpenSID tanpa mempengaruhi data yang sudah terkumpul.

Langkah berikut berasumsi SID CRI yang anda pakai mempunyai database yang sama dengan versi SID CRI yang diperoleh dari Andi Anwar pada tanggal 30 Mei 2016. Versi ini dapat dilihat di https://github.com/eddieridwan/OpenSID/tree/v0.4.

Langkah untuk pindah dari SID CRI ke OpenSID (lakukan di server anda):

1. Backup database di server anda.
1. Database OpenSID menambahkan kolom dibeberapa tabel. Tambahkan kolom yang diperlukan pada database anda dengan mengimport script berikut mempergunakan perangkat phpmyadmin di server anda: 
    * https://github.com/eddieridwan/OpenSID/blob/v0.8.1/migrasi_0.8_ke_0.8.1.sql
    * https://github.com/eddieridwan/OpenSID/blob/v9.0/migrasi_0.8.2_ke_0.9.sql
1. Backup semua script di server anda.
1. Buat folder _desa_ di root directory dengan struktur seperti di gambar di bawah.
1. Pindahkan setting akses database yang ada di file _donjo-app/config/database.php_ ke file _desa/config/database.php_. Contoh file ini ada di https://github.com/eddieridwan/OpenSID/blob/master/desa-contoh/config/database.php.
1. Pindahkan file logo di folder _assets/files/logo_ ke folder _desa/logo_.
1. Pindahkan semua surat export unduhan yang ada di folder _surat/arsip_ ke folder _desa/arsip_.
1. Pindahkan semua gambar artikel di folder _assets/files/artikel_ ke folder _desa/upload/artikel_. 
1. Pindahkan semua file dokumen di folder _assets/files/dokumen_ ke folder _desa/upload/dokumen_. 
1. Pindahkan semua gambar galeri di folder _assets/files/galeri_ ke folder _desa/upload/galeri_. 
1. Pindahkan semua sub-folder dan  file foto peta di folder _assets/files/gis_ ke folder _desa/upload/gis_.
1. Pindahkan semua foto pengguna di folder _assets/files/user_pict_ ke folder _desa/upload/user_pict_.
1. Pindahkan semua template surat _Export Doc_ yang telah diubah sesuai kebutuhan desa dari sub-folder masing-masing jenis surat di folder _surat_ ke folder _desa/surat/export_. Hanya pindahkan file .rtf untuk setiap jenis surat yang telah diubah. Untuk keterangan lebih lanjut, lihat [Mengubah template surat export doc](Mengubah-Template-Surat-Export).
1. Pindahkan semua template surat _Cetak_ yang telah diubah sesuai kebutuhan desa dari folder _surat/print_ ke folder _desa/surat/print_. Untuk keterangan lebih lanjut lihat [Mengubah template surat cetak](Mengubah-Template-Surat-Cetak).
1. Apabila instalasi SID CRI anda mengandung oprekan penampilan web, masukkan semua perubahan yang dilakukan ke dalam file _desa-default.css_ dan _desa-web.css_ di folder _desa/css_. Contoh kedua file tersebut ada di https://github.com/eddieridwan/OpenSID/tree/master/desa-contoh/css. Untuk keterangan lebih lanjut lihat [Mengubah penampilan web](Mengubah-Penampilan-Web).
1. Delete semua script/file SID CRI di server, kecuali folder _desa_ yang baru dibuat.
1. Unduh script OpenSID dari https://github.com/eddieridwan/OpenSID/releases.
1. Bongkar isi unduhan OpenSID dan letakkan di root directory server.
1. Instalasi OpenSID anda siap digunakan.

### Migrasi Database

migrasi_0.8_ke_0.8.1.sql
migrasi_0.8.2_ke_0.9.sql

### Struktur Folder Desa

![Folder Desa](https://cloud.githubusercontent.com/assets/249563/16940193/a6715bf6-4dba-11e6-95cb-73db22a9612e.jpg)
