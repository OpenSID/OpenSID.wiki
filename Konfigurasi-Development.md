Buat file `.env` sebagai berikut:
```php
<?php

  $_SERVER['CI_ENV'] = 'development';

?>
```

Sesuaikan isi file desa/config/config.php, tambahkan baris berikut:
```php
$config['server_layanan'] = "https://devlayanan.opendesa.id/"
$config['token_layanan'] = "isi token dari pengelola repo OpenSID"
```

### Untuk melakukan testing OpenSID Premium : 
Buka modul Info Desa > Identitas Desa, ubah dan gunakan contoh desa yang diberikan oleh pengelola repo OpenSID.

***


### Untuk melakukan testing Sinkronisasi OpenSID Premium ke OpenDK :
Buka modul Info Desa > Identitas Desa, sesuaikan dengan data desa yang terdaftar di OpenDK anda.