## Folder _desa/css_

Sejak v0.4.1, sid304-jms telah menyediakan folder khusus _desa/css_ untuk menyimpan css yang mengubah penampilan web SID. Untuk penjelasan struktur folder _desa_ lihat [Folder Desa](Folder-Desa).

Pada SID inti (asli unduhan), ada dua file css utama yang menentukan penampilan situs web:
* _assets/front/css/default.css_
* _assets/front/css/first.css_

Untuk mengubah css di kedua file tersebut, letakkan perubahan css yang diinginkan di folder _desa/css_ sebagai berikut:
* file _desa-default.css_ untuk mengubah styles yang diatur oleh _default.css_. Script css di dalam file _desa/css/desa-default.css_ secara otomatis akan menggantikan setting css yang sama di file _default.css_.
* file _desa-web.css_ mengubah styles yang diatur oleh _first.css_. Script css di dalam file _desa/css/desa-web.css_ secara otomatis akan menggantikan setting css yang sama di file _first.css_.

Script css yang dimasukkan ke dalam kedua file tersebut hanya perlu mencakup style yang akan diubah saja. Tidak perlu menyalin keseluruhan style yang ada di file _default.css_ ataupun _first.css_.

## Contoh CSS

Release sid304-jms menyediakan contoh di folder _desa-contoh_. Apabila anda belum membuat folder _desa_, anda dapat men-copy keseluruhan folder _desa-contoh_ ke folder _desa_.

Di dalam folder _desa-contoh_ disediakan contoh perubahan css di folder _css_ yang mengikuti contoh theme.2 yang diperoleh dari http://tambahrejo.web.id/first/artikel/201. Tema ini disusun oleh Augush Harry & Dwi Asih Wahyu Saptoto.

Sebagai contoh, di file _desa-web.css_ pada contoh di atas, bisa ditemukan css berikut:

`body{`    
`  background: url(images/img1.jpg) no-repeat center center fixed;; /*warna background bodi web*/`    
`  background-size: cover;`      
`    -webkit-background-size: cover;`      
`    -moz-background-size: cover;`     
`    -o-background-size: cover;`    
`}`

Script css ini akan secara otomatis menggantikan setting css yang sama di file _first.css_. Penampilan situs web akan menampilkan latar belakang memakai gambar _img1.jpg_ (yang disimpan di folder _desa/css/images_) sesuai setting di atas.
