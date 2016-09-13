## Surat Cetak

Pada laman Cetak Surat di modul Administrasi, disediakan tombol _Cetak_ untuk menampilkan suatu surat, misalnya Surat Keterangan, siap untuk dicetak.

<img src="https://cloud.githubusercontent.com/assets/249563/18460067/16794dd4-79a1-11e6-8c7c-3cdb22cc922a.jpg", width="80%">

Isi dan penampilan surat itu ditentukan oleh template yang disediakan oleh SID untuk surat tersebut. Template yang disediakan SID untuk surat cetak berupa script PHP yang tersimpan di folder _donjo-app/views/surat/print_. Sebagai contoh, script untuk menampilkan Surat Keterangan adalah file <em>print_surat_ket_pengantar.php</em>.

<img src="https://cloud.githubusercontent.com/assets/249563/18460215/308da3ae-79a2-11e6-83e8-ab49511efeb3.jpg", width="50%">

## Mengubah Template

Walaupun penyuntingan template surat cetak dapat dilakukan dengan coba-coba, sebaiknya anda memiliki ketrampilan dasar dalam teknologi yang dipergunakan:

* PHP
* HTML
* CSS

Untuk mengubah template suatu surat, ikuti langkah-langkah berikut:

1. Salin script PHP untuk surat tersebut dari folder _donjo-app/views/surat/print_ ke folder _desa/surat/print_. Sebagai contoh, apabila ingin mengubah penampilan Surat Keterangan, copy file <em>print_surat_ket_pengantar.php</em> ke folder _desa_ tersebut. 
1. Sunting file yang sudah disalin ke folder _desa/surat/print_ mempergunakan perangkat PHP editor kesukaan anda. File yang telah disunting tetap disimpan di folder _desa/surat/print_. Script yang ada di folder ini akan dikenali oleh SID secara otomatis, dan akan dipergunakan untuk menampilkan surat yang bersangkutan. 

Semua file template surat cetak yang telah diubah disimpan di server di folder _desa/surat/print_. Untuk penjelasan struktur folder _desa_ lihat [Folder Desa](Folder-Desa).

File asli di folder _donjo-app/views/surat/print_ masih ada and tidak diubah.

