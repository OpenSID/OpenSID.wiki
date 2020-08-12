> Halaman ini JANGAN diubah. Semua isi halaman ini sedang dalam proses dipindahkan ke halaman lain sesuai struktur panduan yang baru. Isi yang masih ada di halaman ini perlu dipindahkan ke halaman yg baku.



## Menghilangkan index.php dari URL OpenSID

Di folder root (biasanya _htdocs_) disediakan berkas _htaccess.txt_. Jika server SID mengizinkan penggunaan _.htaccess_, ubah nama file _htaccess.txt_ menjadi _.htaccess_ untuk menghilangkan _index.php_ dari URL OpenSID. Setelah itu, misalnya, modul Web yang biasanya diakses menggunakan URL  _http://localhost/index.php/first_ sekarang bisa diakses dengan URL _http://localhost/first_. 

    Apabila server SID tidak mengizinkan penggunaan .htaccess, perubahan nama 
    berkas htaccess.txt menjadi .htaccess akan menyebabkan terjadinya error.

    Perhatian: pada hosting, ada kalanya .htaccess tidak berfungsi, tetapi file .htaccess 
    tetap disediakan oleh hosting secara default (walaupun mungkin tidak tampak di 
    File Manager CPanel). Dalam hal ini, anda akan mengalami error di mana
    halaman yang anda tuju, misalnya http://mulyajaya.next/index.php/surat, tidak ditemukan, 
    sedangkan yang muncul di address bar browser anda adalah http://mulyajaya.next/surat
    (yaitu, tidak ada 'index.php'). Jika ini terjadi, anda perlu hapus file .htaccess tersebut.
    Biasanya pada File Manager CPanel, anda perlu mengaktifkan dulu setting untuk menampilkan 
    'hidden' (yang mulai dengan titik, seperti .htaccess) file, supaya bisa hapus.
    

<img src="https://cloud.githubusercontent.com/assets/249563/24393059/92578b12-13d1-11e7-95e0-e1cfa76641d7.jpg" title="htaccess" width="80%">