## T: Setelah upload logo di halaman Identitas Desa, mengapa logo tidak tampil?

**J**: Yakinkan folder _desa/logo_ telah dibuat. Folder ini digunakan untuk tempat menyimpan berkas logo yang diunggah. Apabila folder ini tidak ada, berkas logo tidak akan tersimpan. 

Seperti dijelaskan di [Panduan Install OpenSID](Panduan-Install-OpenSID), folder _desa_ perlu dibuat. Struktur dan kegunaan folder desa dijelaskan di [Folder Desa](Folder-Desa). Panduan itu juga menjelaskan folder _desa-contoh_ yang dapat digunakan untuk membuat folder desa.

## T: Sesudah install, mengapa laman Database tidak bisa tampil?

<img src="https://cloud.githubusercontent.com/assets/249563/18076850/d4f9d6be-6eb3-11e6-8073-27ba40e81eb4.png", width="80%">

**J**: Kemungkinan besar ini disebabkan server SID memakai versi PHP yang tidak di-support OpenSID. Cek versi PHP dengan menampilkan http://localhost/OpenSID/info.php. Lebih aman memakai XAMPP 5.5 seperti yang ditunjukkan di [Panduan Install XAMPP](Panduan-Install-XAMPP).

Apabila masalah ini dialami di hosting cPanel, pilihan anda:

1. minta bantuan admin hosting untuk mengubah versi PHP di server anda, atau
1. pindah ke hosting yang mendukung versi PHP yang dibutuhkan.

## T: Sesudah upgrade, ada error database

<img src="https://cloud.githubusercontent.com/assets/249563/20457895/c505ee0a-aefa-11e6-9e3e-bc59b0f02307.jpg", width="80%">

Error seperti ini (tidak persis) disebabkan adanya migrasi yang belum dijalankan. Solusinya:

1. Pada rilis yang bersangkutan, impor file migrasi yang disediakan, misalnya _migrasi_1.3_ke_1.4.sql_,
1. Apabila masih error, kemungkinan ada migrasi yang terlewatkan dari versi-versi sebelumnya. Ini bisa terjadi apabila anda meng-upgrade dengan melompat versi, misalnya upgrade dari v1.1 ke v1.4. Dalam hal ini, lakukan langkah-langkah berikut:
    1. Pergi ke modul Administrasi: http://localhost/index.php/siteman. Navigasi ke _Database > Migrasi DB SID 3.04_.
    1. Jalankan _Migrasi Database SID 3.04 ke OpenSID_. Proses ini akan menjalankan semua migrasi, kalau dibutuhkan.

<img src="https://cloud.githubusercontent.com/assets/249563/20549936/8a34bb42-b195-11e6-818b-338268f3c826.jpg", width="80%">

## T: Saya memakai SID CRI asli dan mengikuti rilis OpenSID untuk mengambil perubahan yang saya perlukan. Untuk bug fix kenapa OpenSID tidak buat _patch_ saja daripada rilis penuh?

**J**: _Patch_ umumnya dipergunakan untuk perbaikan darurat di antara rilis penuh. Misalnya _patch_ digunakan pada operating system untuk memperbaiki kerawanan _security_ karena memang waktu di antara rilis operating system tidak cepat. Walaupun demikian, setiap _patch_ tetap kemudian akan masuk ke dalam rilis berikutnya.

Tetapi, di konteks SID, sangat jarang dibutuhkan penambalan darurat, karena cukup mudah untuk membuat rilis penuh. Pemakaian _patch_ juga memerlukan penguasaan teknis yang lebih tinggi, karena pengguna harus mengetahui file-file apa saja yang perlu diganti.

Penggunaan pola _patching_ yang selama ini memang umum dipakai oleh pegiat SID menimbulkan kerancuan kumpulan script yang dipergunakan. _Patch_ diperoleh dari berbagai sumber, sehingga apabila terjadi kesulitan, tidak mudah untuk melaporkan masalah yang dialami. Sumber masalah tidak jelas karena memakai script dari berbagai versi dan sumber, dan tidak jelas script apa saja yang ikut berperan dalam menimbulkan masalah tersebut. 

OpenSID muncul antara lain untuk mengatasi kerancuan versi SID tersebut. OpenSID sengaja menjaga keutuhan versi, dan sengaja dirancang agar mudah untuk meng-upgrade suatu versi secara penuh, sehingga akan sangat jarang memerlukan _patch_. OpenSID juga bertujuan untuk mengurangi sejauh mungkin tingkat penguasaan teknis yang diperlukan pengguna.

## T: Pada rilis OpenSID terakhir, script mana yang diubah? Takut kalau upgrade hasil editing saya hilang.

**J**: Untuk mengupgrade OpenSID, harus dilakukan secara keseluruhan, tidak bisa memilih file. Perubahan yang dilakukan biasanya mencakup beberapa file dan tidak akan jalan apabila hanya sebagian file saja yang diambil.

OpenSID dirancang supaya mudah diupgrade, asal perubahan yang dibuat oleh pengguna hanya dilakukan di folder _desa_. Pengguna dianjurkan tidak melakukan perubahan script di file SID inti (semua file selain yang di folder _desa_), karena akan hilang pada waktu mengupgrade, dan perlu diulangi lagi.

Sekiranya pengguna memerlukan perubahan pada script SID inti, sebaiknya membuat akun di http://github.com dan mendaftarkan perubahan yang diinginkan di [[https://github.com/eddieridwan/OpenSID/issues]] untuk ditambahkan oleh pegiat OpenSID pada rilis berikutnya. Kalau pengguna mempunyai script yang ingin ditambahkan, silakan dilampirkan juga.

Panduan mengupgrade OpenSID ada di [[Panduan-Update-OpenSID]].
