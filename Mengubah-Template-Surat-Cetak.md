## Surat Cetak

Pada laman Cetak Surat di modul Administrasi, disediakan tombol _Cetak_ untuk menampilkan suatu surat, misalnya Surat Keterangan, siap untuk dicetak.

<img src="https://cloud.githubusercontent.com/assets/249563/18460067/16794dd4-79a1-11e6-8c7c-3cdb22cc922a.jpg" width="80%">

Isi dan penampilan surat itu ditentukan oleh template yang disediakan oleh SID untuk surat tersebut. Template yang disediakan SID untuk surat cetak berupa script PHP yang tersimpan di file dengan awalan <em>print_</em>
di folder surat yang bersangkutan, yaitu file <em>surat/[nama_surat]/print_[nama_surat].php</em>. Sebagai contoh, script untuk menampilkan Surat Keterangan adalah file <em>surat/surat_ket_pengantar/print_surat_ket_pengantar.php</em>.

<img width="80%" alt="contoh-template-cetak-langsung" src="https://user-images.githubusercontent.com/249563/30898552-38f6c0b6-a39f-11e7-8845-6be9e55c2993.png">

## Mengubah Template

Walaupun penyuntingan template surat cetak dapat dilakukan dengan coba-coba, sebaiknya anda memiliki ketrampilan dasar dalam teknologi yang dipergunakan:

* PHP
* HTML
* CSS

Untuk mengubah template suatu surat, ikuti langkah-langkah berikut:

1. Salin script PHP untuk surat tersebut dari folder <em>surat/[nama_surat]</em> ke folder <em>desa/surat/[nama_surat]</em>. Sebagai contoh, apabila ingin mengubah penampilan Surat Keterangan, copy file <em>print_surat_ket_pengantar.php</em> ke folder <em>desa/surat/surat_ket_pengantar<em>.
1. Sunting file yang sudah disalin ke folder <em>desa/surat/[nama_surat]</em> mempergunakan perangkat PHP editor kesukaan anda. File yang telah disunting perlu tetap disimpan di folder <em>desa/surat/[nama_surat]</em>. Script yang ada di folder ini akan dikenali oleh SID secara otomatis, dan akan dipergunakan untuk menampilkan surat yang bersangkutan.

Semua file template surat cetak yang telah diubah disimpan di server di folder <em>desa/surat/[nama_surat]</em>. Untuk penjelasan struktur folder _desa_ lihat [Folder Desa](Folder-Desa).

File asli di folder <em>surat/[nama_surat]</em> masih ada and tidak diubah.

