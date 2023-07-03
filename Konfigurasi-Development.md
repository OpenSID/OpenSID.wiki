Tambahkan pengaturan pada file `.htaccess` sebagai berikut:
```php
<IfModule mod_env.c>
    SetEnv CI_ENV development
</IfModule>
```
Referensi https://stackoverflow.com/questions/36051146/codeigniter3-why-would-serverci-env-ever-be-set-in-the-first-place

Sesuaikan isi file desa/config/config.php, tambahkan baris berikut:
```php
$config['server_layanan'] = "https://devlayanan.opendesa.id";
$config['token_layanan'] = "isi token dari pengelola repo OpenSID";
```

### Untuk melakukan testing OpenSID Premium : 
Buka modul Info Desa > Identitas Desa, ubah dan gunakan contoh desa yang diberikan oleh pengelola repo OpenSID.

***


### Untuk melakukan testing Sinkronisasi OpenSID Premium ke OpenDK :
Buka modul Info Desa > Identitas Desa, sesuaikan dengan data desa yang terdaftar di OpenDK anda.

### Pengaturan Mode SQL
Buka phpmyadmin atau lainnya, dan pastikan sudah menggunakan ```ONLY_FULL_GROUP_BY,STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION```

![sql_mode](https://user-images.githubusercontent.com/57283157/146628834-f78c2efb-11e1-45f8-a864-b2a62e7b26a6.png)

### Menambahkan font untuk TinyMCE menggunakan library Html2Pdf
pakai font https://id.allfont.net/download/bookman-old-style/#download
convert ke tcpdf font menggunakan https://www.edoardovignati.it/how-to-install-custom-fonts-in-html2pdf/