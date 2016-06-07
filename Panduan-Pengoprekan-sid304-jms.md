## Folder _desa_

Sejak sid304-jms v0.3, secara bertahap, semua file oprekan untuk keperluan desa, disimpan di folder khusus di luar file release SID inti. Folder yang dipakai, folder _desa_, tidak berisi file SID inti, dan tidak akan ditimpa sewaktu menyerap release baru SID. Dengan demikian, pegiat SID desa akan:
* tahu secara jelas, file apa saja yang telah diubah
* tidak mengubah file asli release SID, sehingga mengurangi kemungkinan merusak script
* mudah melakukan backup file khusus desa
* lebih mudah menyerap release baru SID

Untuk penjelasan struktur folder _desa_ lihat [Folder Desa](Folder-Desa).

## Pengetahuan Yang Diperlukan

Untuk melakukan pengoprekan SID sederhana, seperti perubahan surat atau penampilan web, bisa dilakukan dengan coba-coba. Tetapi sebaiknya mempelajari dan mendalami ketrampilan dalam teknologi yang dipergunakan oleh SID:
* PHP
* HTML
* CSS
* Pengoperasian server anda, misalnya XAMPP, termasuk:
    * phymyadmin
    * menjalankan Apache
    * menjalankan Mysql

Apabila ingin melakukan pengoprekan yang lebih canggih, ada baiknya juga menguasai:
* SQL versi Mysql
* Javascript
* debugger PHP, seperti xdebug

## Pengoprekan Yang Umum Dilakukan

Untuk petunjuk pengoprekan yang umum dilakukan, ikutilah tautan berikut:

* [Mengubah surat cetak](Mengubah-Template-Surat-Cetak)
* [Mengubah surat export](Mengubah-Template-Surat-Export)
* [Mengubah penampilan web](Mengubah-Penampilan-Web)