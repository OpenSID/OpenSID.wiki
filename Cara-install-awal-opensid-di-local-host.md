maklum saya pemula dan sebelumnya saya bisa install WP.
sudah saya buat folder desa di htdoc dan saya copy seluruh file di folder desa-contoh dan saya ubah konfigurasi mysql tetap tidak bisa yaa.
pada saat saya import data mysql dari file contoh_data_awal_20190731 tapi tetap tidak bisa di import dengan keterangan = Fatal error: Maximum execution time of 300 seconds exceeded in D:\WEB\xampp02\phpMyAdmin\libraries\classes\Dbi\DbiMysqli.php on line 213

mohon arahannya apakah ada cara lain untuk buat struktur database awal?
kemudian apa ada file index.php dan lainnya yang wajib di copy ke dalam folder desa? karena kalau sudah bisa saya install di local host rencana saya install nanti di domain desa untuk desa Bak Buloh di Kabupaten Aceh Besa Prov. Aceh.
thanks

> _**JAWAB :**_
> 
> Silakan edit file D:\WEB\xampp02\phpMyAdmin\libraries\config.default.php 
> Cari baris $cfg['ExecTimeLimit'] = 300;
> Ubah 300 menjadi 3600, save, lalu restart apache dan mySQL