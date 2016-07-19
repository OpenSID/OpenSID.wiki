## Tujuan Folder Desa

Sejak OpenSID v0.3, secara bertahap, semua file oprekan untuk keperluan desa, disimpan di folder khusus di luar file release SID inti. Folder yang dipakai, folder desa, tidak berisi file SID inti, dan tidak akan ditimpa sewaktu menyerap release baru SID. Dengan demikian, pegiat SID desa akan:

* tahu secara jelas, file apa saja yang telah diubah
* tidak mengubah file asli release SID, sehingga mengurangi kemungkinan merusak script
* mudah melakukan backup file khusus desa
* lebih mudah menyerap release baru SID

## Struktur Folder Desa

Struktur folder _desa_ dapat dilihat pada gamber di bawah:
* folder _desa/arsip_ : dipakai oleh sistem untuk menyimpan, secara otomatis, semua surat yang telah diunduh mempergunakan fitur _Export Doc_ di modul Administrasi > Cetak Surat
* folder _desa/config_ : tempat menyimpan file _database.php_ yang berisi konfigurasi akses database yang dipergunakan SID (lihat bagian _Siapkan file konfigurasi database_ di [Panduan install OpenSID](Panduan-Install-OpenSID))
* folder _desa/css : tempat menyimpan file berisi script untuk mengubah penampilan situs web desa (lihat [Mengubah penampilan web](Mengubah-Penampilan-Web))
* folder _desa/logo_ : dipakai oleh sistem untuk menyimpan, secara otomatis, file logo desa yang diunggah oleh pengguna mempergunakan fitur _Identitas Desa_ di modul Administrasi > SID Home
* folder _desa/surat/export_ : tempat menyimpan template surat _Export Doc_ yang telah diubah sesuai kebutuhan desa (lihat [Mengubah template surat export doc](Mengubah-Template-Surat-Export))
* folder _desa/surat/print_ : tempat menyimpan template surat _Cetak_ yang telah diubah sesuai kebutuhan desa (lihat [Mengubah template surat cetak](Mengubah-Template-Surat-Cetak))
* folder _desa/upload/artikel_ : dipakai oleh sistem untuk menyimpan, secara otomatis, file gambar artikel yang diunggah oleh pengguna
* folder _desa/upload/dokumen_ : dipakai oleh sistem untuk menyimpan, secara otomatis, file dokumen lampiran artikel yang diunggah oleh pengguna
* folder _desa/upload/galeri_ : dipakai oleh sistem untuk menyimpan, secara otomatis, file gambar galeri yang diunggah oleh pengguna
* folder _desa/upload/gis/area_ : dipakai oleh sistem untuk menyimpan, secara otomatis, file gambar area peta yang diunggah oleh pengguna
* folder _desa/upload/gis/garis_ : dipakai oleh sistem untuk menyimpan, secara otomatis, file gambar obyek garis peta yang diunggah oleh pengguna
* folder _desa/upload/gis/lokasi_ : dipakai oleh sistem untuk menyimpan, secara otomatis, file gambar lokasi peta yang diunggah oleh pengguna
* folder _desa/upload/user_pict_ : dipakai oleh sistem untuk menyimpan, secara otomatis, file gambar pengguna yang diunggah oleh pengguna

[[images/folder%20desa.jpg]]

![Folder Desa](https://github.com/eddieridwan/sid304-jms-wiki-images/blob/master/folder%20desa.jpg)

## Contoh Folder Desa

File release OpenSID menyediakan contoh folder desa bernama <em>desa-contoh</em>, yang dapat ditemukan di direktori root di instalasi SID anda (_htdocs_ kalau memakai XAMPP). Pada proses install OpenSID, buat folder _desa_ dan copy semua isi _desa-contoh_ ke folder _desa_.

Struktur folder <em>desa-contoh</em> dapat dilihat di gambar berikut. Selain folder _desa/config_ dan _desa/css_, folder yang lain hanya berisi keterangan isi folder dalam file <em>baca-ini.txt</em>:
* folder _desa/config_ : berisi contoh konfigurasi akses database
* folder _desa/css_ : berisi contoh file CSS yang mengubah penampilan situs web desa. Contoh yang tersedia dijelaskan di [Mengubah penampilan web](Mengubah-Penampilan-Web).

![Folder desa-contoh](https://github.com/eddieridwan/sid304-jms-wiki-images/blob/master/folder%20desa-contoh.png)

