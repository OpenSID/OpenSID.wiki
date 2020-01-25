Pada Tema OpenSID yang ingin menampilan data APBDes di halaman muka dengan data yang otomatis diambil dari hasil impor data keuangan, perlu ada penyesuaian script di 2 file yg terkait.

### A. Tambahkan shortcode modul keuangan = $transparansi

Misalnya tema Cosmos di file themes/cosmos/partials/content.php

Dari :

```
<?php $this->load->view($folder_themes . '/partials/apdes.php') ?>
```

Diupdate menjadi :

```
<?php if (!is_null($transparansi)) $this->load->view($folder_themes. '/partials/apdes.php', $transparansi);?>
```

### B. Rubah template form dengan parameter ini :

```
$data_widget as $subdata = Data Uama
$subdata['laporan']      = Jenis Laporan (Pelaksanaan, Pendapatan, Belanja)
$subdata['judul']        = Nama Akun/Bidang/Kelompok
$subdata['realisasi']    = Jumlah realisasi
$subdata['anggaran']     = Jumlah Anggaran
$subdata['persen']       = Persentase
```

Nama dan letak 2 file tersebut pada setiap tema berbeda :

```
Cosmos :
themes/cosmos/partials/apdes.php
themes/cosmos/partials/content.php
Hakadewa :
themes/hakadewa/partials/apbdesa-tema.php
themes/hakadewa/template.php
Sered :
themes/sered_stdr/partials/apbdesa-tema.php
themes/sered_stdr/template.php
Natra :
themes/tema-natra/partials/apbdesa-contoh.php
themes/tema-natra/partials/footer_top.php
Khobor :
themes/khobor/partials/apdes.php
themes/khobor/footer.php
```

Contoh file2 tersebut diatas yg sudah disesuaikan -> [Tema APBDes](https://github.com/fusionid/files/raw/master/themes.zip)




