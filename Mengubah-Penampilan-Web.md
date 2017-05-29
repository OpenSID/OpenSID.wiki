## Folder _desa/css_

OpenSID menyediakan folder khusus _desa/css_ untuk menyimpan tema web yang berisi css yang mengubah penampilan web SID. Untuk penjelasan struktur folder _desa_ lihat [Folder Desa](Folder-Desa). 

Setting tema yang akan digunakan dijelaskan di [Panduan Konfigurasi Aplikasi](Panduan-Konfigurasi-Aplikasi), lihat bagian <em>Setting web_theme</em>. Jika setting ini dikosongkan, yang akan ditampilkan adalah tema _default_ yang tersimpan di folder _desa/css/default_.

Pada SID inti (asli rilis unduhan), ada dua file css utama yang menentukan penampilan situs web:
* _assets/front/css/default.css_
* _assets/front/css/first.css_

Untuk mengubah css di kedua file tersebut pada tema _default_, letakkan perubahan css yang diinginkan di folder _desa/css/default_ sebagai berikut:
* file _desa-default.css_ untuk mengubah styles yang diatur oleh _default.css_. Script css di dalam file _desa/css/default/desa-default.css_ secara otomatis akan menggantikan setting css yang sama di file _default.css_.
* file _desa-web.css_ mengubah styles yang diatur oleh _first.css_. Script css di dalam file _desa/css/default/desa-web.css_ secara otomatis akan menggantikan setting css yang sama di file _first.css_.

Script css yang dimasukkan ke dalam kedua file tersebut hanya perlu mencakup style yang akan diubah saja. Tidak perlu menyalin keseluruhan style yang ada di file _default.css_ ataupun _first.css_.

## Contoh CSS

Rilis OpenSID menyediakan contoh di folder _desa-contoh_. Apabila anda belum membuat folder _desa_, anda dapat men-copy keseluruhan folder _desa-contoh_ ke folder _desa_.

Di dalam folder _desa-contoh_ disediakan contoh perubahan css di folder _css/default_ yang mengikuti contoh theme.2 yang diperoleh dari http://tambahrejo.web.id/first/artikel/201. Tema ini disusun oleh Augush Harry & Dwi Asih Wahyu Saptoto.

Sebagai contoh, di file _desa-web.css_ pada contoh di atas, bisa ditemukan css berikut:

`body{`    
`  background: url(images/img1.jpg) no-repeat center center fixed;; /*warna background bodi web*/`    
`  background-size: cover;`      
`    -webkit-background-size: cover;`      
`    -moz-background-size: cover;`     
`    -o-background-size: cover;`    
`}`

Script css ini akan secara otomatis menggantikan setting css yang sama di file _first.css_. Penampilan situs web akan menampilkan latar belakang memakai gambar _img1.jpg_ (yang disimpan di folder _desa/css/images_) sesuai setting di atas.

Folder _desa-contoh_ juga menyediakan contoh perubahan css untuk tema _hadakewa_, di folder _desa/css/hadakewa_, yang disusun oleh Happy Agung. Ikuti petunjuk di [Panduan Konfigurasi Aplikasi](Panduan-Konfigurasi-Aplikasi) untuk mengaktifkan tema ini.
