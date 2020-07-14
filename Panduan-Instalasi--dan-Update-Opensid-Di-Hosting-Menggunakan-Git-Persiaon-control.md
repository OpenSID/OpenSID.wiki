Para pejuang desa desa yang saya banggakan disini saya akan share bagaimana proses instalasi opensid di hosting hanya perlu waktu kurang dari 2 menit menggunakan Git Version Control yang ada di hosting kita, baik langsung aja kita praktekan, Perlu di perhatikan untuk bisa update menggunakan git istalasi awalnya juga harus menggunakan git version control yang ada di Cpanel

PROSES INSTALASI

1. Pertama kita login ke hosting kita lalu masuk ke Cpanel jangan lupa backup dulu folder desa dan database sebelum melakukan instalasi  menggunakan git Version Control

![](https://desakalibuaya.com/desa/upload/media/Screenshot_35.jpg)

2. Di Opensid terbaru di sediakan fasilitas backup database folder desa

![](https://desakalibuaya.com/desa/upload/media/Screenshot_37.jpg)

3. Selanjutanya masuk file manager=> publck_html dan Hapus semua folder yang ada di situ jika kita sebelumnya sudah instalasi opensid jika belum abaikan aja

![](https://desakalibuaya.com/desa/upload/media/Screenshot_38.jpg)

4. Selanjutnya  kembali ke Cpanel dan cari Git Version Control => create

dan ikuti langkah-langkah seperti gambar di bawah ini

Clone url :

https://github.com/opensid/opensid.git


repository path :

public_html

repository name :
opensid

Setelah semua terisi jangn lupa centang create another dan klik creat tunggu sampai insatalasi selesai biasanya ada pemberitahuan di pojok kanan monitor

![](https://desakalibuaya.com/desa/upload/media/Screenshot_39.jpg)

![](https://desakalibuaya.com/desa/upload/media/Screenshot_40.jpg)

![](https://desakalibuaya.com/desa/upload/media/Screenshot_41.jpg)

6. proses instalasi selesai dan di direktori publik_html sudah folder-folder opensid dan selanjutnya kembalikan folder desa yang kita backup tadi ke direktori publik html sampai disini proses instalasi opensid mengnakan git version control sudah selesai cukup mudah kan

PROSES UPDATE

Selanjutnya Dalam Proses update ikuti langkah-langkah sebagai berikut

Git Version Control => List Repository => Manage => Pull or deploy => Update from Remote

Tunggu sampai proses update selesai dan ada pemberitahuan di pojok kanan monitor dan proses update pun selesai, cukup mudah dan menghemat waktu, semoga bermanfaat

![](https://desakalibuaya.com/desa/upload/media/Screenshot_42.jpg)

![](https://desakalibuaya.com/desa/upload/media/Screenshot_43.jpg)

![](https://desakalibuaya.com/desa/upload/media/Screenshot_44.jpg)



