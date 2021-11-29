### Update OpenSID


    Persiapan
    ---------
    Walaupun tidak akan tertimpa, untuk menjaga keamanan data dan perubahan yang telah
    dilakukan pada SID anda, sebaiknya lakukan backup sebagai berikut:

        1. Backup database aplikasi SID, mempergunakan perangkat phpmyadmin yang ada di server.
        2. Backup folder desa, yang berisi semua file khusus desa.

    Sebelum upadate cek atau lihat terlebih dahulu Perangkat lunak yang digunakan:
        1. Mulai OpenSID v20.05-pasca, minimal PHP 7.2
        2. Apache 2.x
        3. Aktifkan cURL
        4. Minimal MySQL 5.6.5 (2012-04-10, Milestone 8); diperlukan untuk memungkinkan adanya beberapa kolom berisi
           TIMESTAMP pada suatu tabel


Untuk pengguna linux, install: php-gd

Umumnya, untuk memudahkan, kebanyakan pengguna SID memakai XAMPP untuk menyiapkan server yang dibutuhkan.



Langkah untuk memutakhirkan instalasi OpenSID:

1. Unduh rilis OpenSID terbaru dari https://github.com/OpenSID/OpenSID/releases untuk pengguna rilis umum, sedangkan untuk pengguna rilis premium file dapat di unduh pada group telegram yang dibagikan oleh pelaksana (gunakan versi paling akhir). Jangan lupa membaca keterangan rilis itu. 
1. Unggah file unduhan .zip atau .tar.gz tersebut ke server anda.
2. Hapus semua file dan folder di root directory server anda KECUALI folder `cache`, `desa` dan file .zip / .tar.gz yang baru diunggah (dan file `.htaccess` kalau menggunakan). Jika memakai server XAMPP, root directory yang perlu diganti isinya adalah folder _htdocs_.
3. Bongkar (_extract_) file unduhan .zip atau .tar.gz untuk menggantikan file yang sudah dihapus di root directory server anda. 

Langkah tambahan (kalau perlu):

1. Apabila keterangan rilis mengatakan ada perubahan struktur database, lakukan perubahan yang diperlukan untuk rilis tersebut dengan menjalankan menu _Migrasi DB_:
    1. Pergi ke modul Administrasi: http://localhost/index.php/siteman. Navigasi ke _Database > Migrasi DB_.
    1. Jalankan _Migrasi Database ke OpenSID [versi-terkini]_. Proses ini akan menjalankan semua migrasi, kalau dibutuhkan.<br><br><img src="https://user-images.githubusercontent.com/51182125/59740346-077ca300-9292-11e9-8727-5c55c7f735d9.png" width="80%">

1. Kadangkala ada tindakan khusus yang perlu dilakukan sebelum memakai suatu release. Kalau ada, release tersebut akan menyediakan petunjuk dalam file <em>catatan_release_[nomor_versi].txt</em>. Ikuti petunjuk dalam file tersebut.

**Itu saja! Aplikasi siap dijalankan.**

>
Apabila anda mengalami masalah sesudah proses ini, silakan melihat tanya-jawab di [Tanya-Jawab Install dan Update](Tanya-Jawab-Install-dan-Update).

### Melihat daftar file yang diubah pada rilis OpenSID

Semua perubahan yang dilakukan untuk setiap rilis dapat dilihat di github.

Untuk melihat perubahan yang dilakukan untuk rilis tertentu, ikuti langkah-langkah berikut.

1. Di https://github.com/OpenSID/OpenSID/releases, cari rilis yang ingin diperiksa. Sebagai contoh, di gambar berikut, yang akan diperiksa adalah rilis _v1.1.1._ Klik tautan rilis _v.1.1.1_ untuk melihat isi versi itu.<br><br><img src="https://cloud.githubusercontent.com/assets/249563/19220949/e0aa7d06-8e6b-11e6-969e-da486368a2f5.jpg" width="80%">

1. Isi rilis itu akan ditampilkan. Untuk melihat daftar _commit_ untuk rilis itu, klik tautan seperti terlihat di gambar berikut.<br><br><img src="https://cloud.githubusercontent.com/assets/249563/19220841/409170d8-8e69-11e6-9bea-9c8cd772c154.jpg" width="80%">

1. Semua _commit_ sampai dengan rilis _v1.1.1_ akan ditampilkan. Gambar berikut menunjukkan _semua_ commit sejak rilis sebelumnya. Kita dapat mengetahui _commit_ mana yang merupakan bagian dari rilis sebelumnya dengan mengikuti kedua langkah di atas untuk rilis sebelumnya.<br><br>Untuk melihat perubahan yang dilakukan pada suatu commit, klik tautan pada commit itu, seperti diperlihatkan pada gambar berikut. <br><br><img src="https://cloud.githubusercontent.com/assets/249563/19220839/40685fd6-8e69-11e6-975c-ee97f5ec64e4.jpg" width="80%">

1. Daftar perubahan dalam _commit_ itu akan ditampilkan. Sebagai contoh, gambar berikut menunjukkan ada dua file yang diubah, dan juga menunjukkan perubahan yang dilakukan di file tersebut.<br><br><img src="https://cloud.githubusercontent.com/assets/249563/19220838/4038cd48-8e69-11e6-8aac-41e8b5471704.jpg" width="80%">



