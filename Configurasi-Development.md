Buat file `.env` sebagai berikut:
```
<?php

  $_SERVER['CI_ENV'] = 'development';

?>
```

Sesuaikan isi file desa/config/config.php, tambahkan baris berikut:
```
$config['server_layanan'] = "https://devlayanan.opendesa.id/"
$config['token_layanan'] = "`isi token bisa di dapat dari pengelola repo OpenSID`"
```

### Untuk melakukan testing OpenSID Premium : 
Buka modul Info Desa > Identitas Desa, ubah/gunakan Desa Senggigi Kecamatan Batu Layar, Kabupaten Lombok Barat, Provinsi Nusa Tenggara Barat sebagai data contoh.

Buka modul Info Desa / Layanan Pelanggan, masukkan token yang diberikan oleh petugas/pegelola OpenSID.

***


### Untuk melakukan testing Sinkronisasi OpenSID Premium ke OpenDK :
Buka modul Info Desa > Identitas Desa, ubah/gunakan Desa Bedalewun Kecamatan Ile Boleng, Kabupaten FLORES TIMUR, Provinsi Nusa Tenggara Timur sebagai data contoh. Dan pastikan pada OpenDK desa tersebut tersedia, atau gunakan data contoh yg disediakan.

Buka modul Info Desa / Layanan Pelanggan, masukkan token yang diberikan oleh petugas/pegelola OpenSID.