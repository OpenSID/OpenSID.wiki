### Memutakhirkan OpenSID

Langkah untuk memutakhirkan instalasi OpenSID:

1. Walaupun tidak akan tertimpa, untuk menjaga keamanan data dan perubahan yang telah dilakukan pada SID anda, sebaiknya lakukan backup sebagai berikut:
    1. Backup database aplikasi SID, mempergunakan perangkat phpmyadmin yang ada di server.
    1. Backup folder _desa_, yang berisi semua file khusus desa.
1. Unduh release OpenSID terbaru dari https://github.com/eddieridwan/OpenSID/releases.
1. Bongkar (_extract_) file unduhan .zip atau .tar.gz untuk menggantikan file yang ada di root directory server anda. Jika memakai server XAMPP, root directory yang perlu diganti adalah folder _htdocs_.
1. Apabila ada file migrasi, dengan nama berpola <em>migrasi_[versi-awal]_ke[versi_akhir].sql</em>, ini menunjukkan ada perubahan struktur database yang perlu dilakukan. Import file sql tersebut mempergunakan perangkat phpmyadmin.
1. Kadangkala ada tindakan khusus yang perlu dilakukan sebelum memakai suatu release. Kalau ada, release tersebut akan menyediakan petunjuk dalam file <em>catatan_release_[nomor_versi].txt</em>. Ikuti petunjuk dalam file tersebut.
1. Aplikasi siap dijalankan. 

### Update SID CRI

CRI sewaktu-waktu akan mengeluarkan SID versi baru. OpenSID akan menyerap dan menyesuaikan setiap release SID CRI. 

Pemakai OpenSID sebaiknya menunggu versi yang telah menyerap release SID CRI yang baru tersebut, karena OpenSID melakukan perubahan script SID yang agak banyak dan memerlukan pengetahuan PHP lumayan canggih untuk mengubahnya. 

Idealnya, perubahan yang telah dilakukan di OpenSID, juga dilakukan oleh Tim CRI di source code SID CRI. Atau SID CRI menyediakan fasilitas serupa yang ditambahkan di OpenSID. Kalau ini sampai terjadi, OpenSID tidak perlu diteruskan dan bisa dihentikan. Sementara itu, pemakai OpenSID sebaiknya selalu memakai release dari https://github.com/eddieridwan/OpenSID/releases.

