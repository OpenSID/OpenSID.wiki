## Langkah untuk pindah dari SID 3.04 ke OpenSID

Untuk memindahkan instalasi SID 3.04 ke OpenSID, ikuti langkah-langkah berikut:

1. Backup database SID 3.04
1. Backup semua file instalasi SID 3.04 
1. Siapkan server OpenSID
1. Migrasi database SID 3.04 ke struktur OpenSID
1. Pindahkan file dari folder SID 3.04 ke folder OpenSID
1. Ulangi perubahan penampilan web

Langkah-langkah ini dijelaskan di bawah. Langkah-langkah ini berasumsi instalasi SID 3.04 masih operasional, dan memakai XAMPP. 

## Siapkan server OpenSID

1. Di XAMPP di komputer desa, buat sub-folder baru di _htdocs_, katakan _opensid_.
1. Unduh versi terakhir OpenSID dari https://github.com/eddieridwan/OpenSID/releases, dan install di sub-folder _opensid_.
1. Buat folder _desa_ di _opensid_ dengan menyalin semua isi folder _desa-contoh_.
1. Ubah setting akses database yang ada di file _desa/config/database.php_ sesuai dengan setting akses ke database SID 3.04 yang akan dimigrasi ke OpenSID. 
1. Kalau anda sudah memperoleh Google API Key, masukkan ke file _desa/config/config.php_.
1. Akses OpenSID dengan membuka URL **http://localhost/opensid/index.php/siteman** pada _browser_ anda (misalnya Chrome atau Firefox)

## Migrasi database dari SID 3.04 ke struktur OpenSID

Pada dasarnya database yang dipergunakan OpenSID dan SID 3.04 sama. Namun pada kenyataannya, ada berbagai versi SID 3.04 dan pegiat SID banyak yang mengubah database SID untuk kebutuhan desa masing-masing. 

Proses yang dijelaskan di bawah telah diuji untuk migrasi database SID 3.04 yang lebih tua dari yang diperoleh dari Andi Anwar pada tanggal 30 Mei 2016. Bahkan pada versi SID 3.04 sebelum disediakannya fitur sub-menu atau mengaktifkan/non-aktifkan menu.

Apabila database SID 3.04 anda berbeda, proses migrasi yang disediakan OpenSID masih mungkin bisa berhasil. Namun, apabila sesudah melakukan migrasi, anda mengalami error, silakan melaporkannya di https://github.com/eddieridwan/OpenSID/issues atau di https://www.facebook.com/groups/OpenSID/. 

Proses _Migrasi DB SID 3.04_ yang disediakan tidak akan mengganggu data yang sudah ada. Data penduduk dan data lainnya yang sudah terkumpulkan akan tetap aman.

Langkah untuk migrasi database dari SID 3.04 ke OpenSID adalah sebagai berikut:

1. Backup database SID 3.04 yang akan dimigrasi.
1. Siapkan server OpenSID seperti dijelaskan di atas. Pastikan database yang dipakai pada langkah (4) di atas adalah database SID 3.04 yang akan dimigrasi.
1. Buka modul Administrasi SID di **http://localhost/opensid/index.php/siteman**. Tampilkan laman migrasi di OpenSID dengan menekan tombol _Database > Migrasi DB SID 3.04_. 
1. Klik tombol _Migrasi Database SID 3.04 ke OpenSID_, seperti terlihat pada gambar berikut.

<img src="https://cloud.githubusercontent.com/assets/249563/19690649/9390128c-9afb-11e6-84dc-4542cd3a079b.jpg", width="80%">

## Pindahkan file dari folder SID 3.04 ke folder OpenSID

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


