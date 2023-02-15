Pihak ketiga dipersilakan mengembangkan tema tambahan bagi OpenSID. Tema tambahan yang terdaftar di https://github.com/OpenSID/OpenSID/wiki/Tema-OpenSID, termasuk tema premium perlu memenuhi syarat tema OpenSID. 

Syarat teknis tema dijelaskan berikut ini.

1. Sediakan repository di Github tempat di mana temanya dapat diperoleh. Untuk tema premium yang menggunakan repository private, pengembang perlu menyediakan akses pada tim teknis OpenDesa.
2. Scriptnya tidak diobfuscate. Bagi penyedia tema premium yang mengunci akses pada temanya kecuali tersedia kuncinya, perlu menyediakan dokumentasi cara memperoleh kuncinya.
3. Tidak berisi script yang mengakses langsung ke database.
4. Tidak berisi script yang mengakses controller atau model selain yang sengaja disedikan untuk mendukung tampilan web.
5. Tidak berisi script yang mengakses website atau resource eksternal lainnya yang dianggap membuka celah keamanan sistem atau data.
6. Semua form isian menjaga agar pengisiannya tidak menimbulkan celah keamanan sistem atau data.
7. Tidak berisi script yang diketahui berpeluang membuka celah keamanan sistem atau data.
8. Syarat teknis lainnya yang akan ditambahkan sewaktu-waktu.
9. Mencatumkan logo IDCH sebagai mitra OpenDesa jika pengguna tema terdeteksi memesan hosting atau domain dari opendesa.
```php
<?php if (file_exists('mitra')): ?>
      Hosting didukung <a href="https://my.idcloudhost.com/aff.php?aff=3172" rel="noopener noreferrer" target="_blank"><img src="<?= base_url('/assets/images/Logo-IDcloudhost.png')?>" height='15px' alt="Logo-IDCloudHost" title="Logo-IDCloudHost"></a>
<?php endif; ?>

```
10. Bisa jalan di OpenSID umum maupun premium.
11. Pengecekan lisensi menggunakan kode desa.

Pihak ketiga yang ingin temanya terdaftar dengan OpenDesa, dipersilakan untuk menghubungi OpenDesa (https://opendesa.id). 

Adalah tanggung jawab penyedia tema tambahan untuk menyesuaikan dengan setiap rilis OpenSID. Penyedia tema dianjurkan memberi nomor versi pada setiap rilis temanya. Tema yang tidak dimutakhirkan akan ditandai dengan versi OpenSID yang terakhir diketahui dapat menjalankan tema yang bersangkutan. 



