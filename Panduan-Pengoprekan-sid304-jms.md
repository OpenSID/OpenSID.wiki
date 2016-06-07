## Folder _desa_

Sejak sid304-jms v0.3, secara bertahap, semua file oprekan untuk keperluan desa, disimpan di folder khusus di luar file release SID inti. Folder yang dipakai, folder _desa_, tidak berisi file SID inti, dan tidak akan ditimpa sewaktu menyerap release baru SID. Dengan demikian, pegiat SID desa akan:
* tahu secara jelas, file apa saja yang telah diubah
* tidak mengubah file asli release SID, sehingga mengurangi kemungkinan merusak script
* mudah melakukan backup file khusus desa
* lebih mudah menyerap release baru SID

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

## Mengubah Penampilan Web

Sejak sid304-jms v0.4.1, perubahan css penampilan situs web dapat dilakukan memakai file css yang diletakkan di folder _desa_. Tidak perlu lagi mengubah file css asli yang disediakan oleh release SID. Juga hanya perubahan styles saja yang perlu ditambahkan, tidak keseluruhan file css asli.

Ada dua file css utama yang dapat diubah untuk mengubah penampilan situs web:
* default.css
* first.css

Letakkan perubahan css yang diinginkan di file css desa sebagai berikut:
* file desa/css/desa-default.css mengubah styles yang diatur oleh default.css
* file desa/css/desa-web.css mengubah styles yang diatur oleh first.css

Release sid304-jms menyediakan contoh di folder _desa-contoh_. Apabila anda belum membuat folder _desa_, anda dapat men-copy keseluruhan folder _desa-contoh_ ke folder _desa_.

Di dalam folder _desa-contoh_ disediakan contoh perubahan css di folder _css_ yang mengikuti contoh theme.2 yang diperoleh dari http://tambahrejo.web.id/first/artikel/201. Tema ini disusun oleh Augush Harry & Dwi Asih Wahyu Saptoto.

### Contoh

Sebagai contoh, di file desa-web.css pada contoh di atas, bisa ditemukan css berikut:

`body{`    
`  background: url(images/img1.jpg) no-repeat center center fixed;; /*warna background bodi web*/`    
`  background-size: cover;`      
`    -webkit-background-size: cover;`      
`    -moz-background-size: cover;`     
`    -o-background-size: cover;`    
`}`

css ini akan secara otomatis menggantikan setting css yang sama di file first.css. Penampilan situs web akan menampilkan latar belakang memakai gambar img1.jpg (yang disimpan di folder _desa/css/images_) sesuai setting di atas.

## Pengoprekan Yang Umum Dilakukan

Untuk petunjuk pengoprekan yang umum dilakukan, ikutilah tautan berikut:

* [Mengubah surat cetak](Mengubah-Template-Surat-Cetak)
* [Mengubah surat export](Mengubah-Template-Surat-Export)
