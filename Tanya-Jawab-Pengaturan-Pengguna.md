### T: Bagaimana cara mengatasi lupa password administrator?

**J:** Di phpmyadmin buka tabel user. Di baris 'admin' ganti password menjadi edc64352387aa108dac115ec1493d5d4 untuk mengembalikan passwordnya menjadi 'sid304'. Demi keamanan data SID, sesudah bisa login lagi, sebaiknya password user 'admin' segera diganti lagi.

Untuk menghindari masalah lupa password administrator, bisa mengikuti langkah-langkah berikut:

* mempergunakan perangkat simpan password, seperti [KeePass](http://keepass.info/download.html)
* membuat akun administrator tambahan di SID. Akun administrator kedua ini bisa dipergunakan untuk masuk ke SID sebagai administrator untuk mengubah password akun dengan username 'admin'.