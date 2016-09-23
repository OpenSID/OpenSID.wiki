## Langkah untuk pindah dari SID CRI ke OpenSID

Untuk memindahkan instalasi SID CRI ke OpenSID, ikuti langkah-langkah berikut:

1. Pindahkan database ke struktur OpenSID
1. Siapkan server OpenSID
1. Pindahkan file
1. Ulangi perubahan penampilan web

Langkah-langkah ini dijelaskan di bawah.

## Pindahkan database

Pada dasarnya database yang dipergunakan OpenSID dan SID CRI 3.04 sama. Namun pada kenyataannya, ada berbagai versi SID CRI 3.04 dan pegiat SID banyak yang mengubah database SID untuk kebutuhan desa masing-masing. 

Dengan demikian memindahkan data dari instalasi SID CRI ke OpenSID memerlukan proses yang cermat dan hati-hati. 

Proses yang dijelaskan di bawah adalah khusus untuk kasus di mana struktur database SID CRI anda persis sama dengan yang diperoleh dari Andi Anwar pada tanggal 30 Mei 2016. Versi ini dapat dilihat di https://github.com/eddieridwan/OpenSID/tree/v0.4.

Apabila database anda berbeda, maka proses berikut tidak bisa diikuti persis. Anda perlu meneliti perbedaan antara struktur database anda dengan database OpenSID dan melakukan proses pemindahan data yang disesuaikan.

Langkah berikut berasumsi SID CRI yang anda pakai mempunyai database yang sama dengan versi SID CRI yang diperoleh dari Andi Anwar pada tanggal 30 Mei 2016. Versi ini dapat dilihat di https://github.com/eddieridwan/OpenSID/tree/v0.4.

Langkah untuk memindahkan database dari SID CRI ke OpenSID adalah sebagai berikut. Lakukan mempergunakan phpmyadmin di server anda.

1. Buat backup database SID CRI.
1. Buat database baru, katakan _opensid_.
1. Impor hasil backup SID CRI ke database _opensid_.
1. Ubah database _opensid_ ke struktur yang dibutuhkan OpenSID dengan mengimport semua script migrasi mempergunakan perangkat phpmyadmin, secara berurutan sampai migrasi terakhir yang diperlukan versi OpenSID yang dipergunakan. Urutan berikut ini adalah migrasi yang perlu diimport untuk OpenSID v1.0:
    1. https://github.com/eddieridwan/OpenSID/blob/v0.8.1/migrasi_0.8_ke_0.8.1.sql
    1. https://github.com/eddieridwan/OpenSID/blob/v9.0/migrasi_0.8.2_ke_0.9.sql
    1. https://github.com/eddieridwan/OpenSID/blob/v0.10/migrasi_0.9.2_ke_0.10.sql
    1. https://github.com/eddieridwan/OpenSID/blob/v1.0/migrasi_0.10_ke_1.0.sql

## Siapkan server OpenSID

1. Di XAMPP, buat sub-folder baru di _htdocs_, katakan _opensid_.
1. Unduh versi terakhir OpenSID dari https://github.com/eddieridwan/OpenSID/releases, dan install di sub-folder _opensid_.
1. Buat folder _desa_ di _opensid_ dengan menyalin semua isi folder _desa-contoh_.
1. Ubah setting akses database yang ada di file _desa/config/database.php_ sesuai dengan setting akses untuk database _opensid_ yang baru dibuat. 
1. Kalau anda sudah memperoleh Google API Key, masukkan ke file _desa/config/config.php_.

## Pindahkan file

OpenSID menyediakan folder _desa_ sebagai tempat khusus untuk menyimpan file yang telah diubah atau diunggah untuk kebutuhan desa. Struktur folder _desa_ dijelaskan di [Folder Desa](Folder-Desa). 

Pindahkan file di instalasi SID CRI yang telah diunggah/diubah ke lokasi di folder _desa_ di _opensid_ sebagai berikut:

1. Pindahkan file logo dari folder _assets/files/logo_ ke folder _desa/logo_.
1. Pindahkan semua surat export unduhan yang ada di folder _surat/arsip_ ke folder _desa/arsip_.
1. Pindahkan semua gambar artikel di folder _assets/files/artikel_ ke folder _desa/upload/artikel_. 
1. Pindahkan semua file dokumen di folder _assets/files/dokumen_ ke folder _desa/upload/dokumen_. 
1. Pindahkan semua gambar galeri di folder _assets/files/galeri_ ke folder _desa/upload/galeri_. 
1. Pindahkan semua sub-folder dan  file foto peta di folder _assets/files/gis_ ke folder _desa/upload/gis_.
1. Pindahkan semua foto pengguna di folder _assets/files/user_pict_ ke folder _desa/upload/user_pict_.
1. Pindahkan semua template surat _Export Doc_ yang telah diubah sesuai kebutuhan desa dari sub-folder masing-masing jenis surat di folder _surat_ ke folder _desa/surat/export_. Hanya pindahkan file .rtf untuk setiap jenis surat yang telah diubah. Untuk keterangan lebih lanjut, lihat [Mengubah template surat export doc](Mengubah-Template-Surat-Export).
1. Pindahkan semua template surat _Cetak_ yang telah diubah sesuai kebutuhan desa dari folder _surat/print_ ke folder _desa/surat/print_. Untuk keterangan lebih lanjut lihat [Mengubah template surat cetak](Mengubah-Template-Surat-Cetak).

## Ulangi perubahan penampilan web

Apabila instalasi SID CRI anda mengandung oprekan penampilan web, masukkan semua perubahan yang dilakukan ke dalam file _desa-default.css_ dan _desa-web.css_ di folder _desa/css_. Contoh kedua file tersebut ada di https://github.com/eddieridwan/OpenSID/tree/master/desa-contoh/css. Untuk keterangan lebih lanjut lihat [Mengubah penampilan web](Mengubah-Penampilan-Web).

## Tampilkan OpenSID

Setelah mengikuti langkah-langkah di atas, aplikasi OpenSID dapat diakses mempergunakan url:

`http://localhost/opensid`


