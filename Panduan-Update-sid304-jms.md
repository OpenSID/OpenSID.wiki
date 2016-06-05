### Update SID CRI

CRI sewaktu-waktu akan mengeluarkan SID versi baru. SID 3.04-JMS akan menyerap dan menyesuaikan setiap release SID CRI. 

Pemakai SID 3.04-JMS sebaiknya menunggu versi yang telah menyerap release SID CRI yang baru tersebut, karena SID 3.04-JMS melakukan perubahan script SID yang agak banyak dan memerlukan pengetahuan PHP lumayan canggih untuk mengubahnya. 

Idealnya, perubahan yang telah dilakukan di SID 3.04-JMS, juga dilakukan oleh Tim CRI di source code SID CRI. Atau SID CRI menyediakan fasilitas serupa yang ditambahkan di SID 3.04-JMS. Kalau ini sampai terjadi, SID 3.04-JMS tidak perlu diteruskan dan bisa dihentikan. Sementara itu, pemakai SID 3.04-JMS sebaiknya selalu memakai release dari https://github.com/eddieridwan/sid304-jms/releases.

### Update SID 3.04-JMS

Langkah untuk mengupdate instalasi SID 3.04-JMS:

1. Backup database aplikasi SID, mempergunakan perangkat phpmyadmin yang ada di server.
1. Backup folder _desa_, yang berisi semua file khusus desa.
1. Unduh release SID 3.04-JMS dari https://github.com/eddieridwan/sid304-jms/releases. Ringkasan perubahan setiap release ada di https://github.com/eddieridwan/sid304-jms/wiki/Changelog.
1. Bongkar file unduhan .zip atau .tar.gz untuk menggantikan file yang ada di root directory server anda. Jika memakai server XAMPP, root directory yang perlu diganti adalah folder _htdocs_.
1. Apabila ada file migrasi, dengan nama berpola <em>migrasi_[versi-awal]_ke[versi_akhir].sql</em>, ini menunjukkan ada perubahan struktur database yang perlu dilakukan. Import file sql tersebut mempergunakan perangkat phpmyadmin.
1. Kadangkala ada tindakan khusus yang perlu dilakukan sebelum memakai suatu release. Kalau ada, release tersebut akan menyediakan petunjuk dalam file <em>catatan_release_[nomor_versi].txt</em>. Ikuti petunjuk dalam file tersebut.
1. Aplikasi siap dijalankan. 