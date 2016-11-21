OpenSID menyediakan berbagai setting konfigurasi untuk menyesuaikan aplikasi dengan kebutuhan desa. Misalnya, ada setting untuk menggantikan sebutan _desa_ dengan kata lain, misalnya _kampung_. Setiap setting dijelaskan di laman ini.

## Berkas Konfigurasi

Setting konfigurasi aplikasi OpenSID perlu dimasukkan di berkas _desa/config/config.php_. Contoh setting dapat dilihat di berkas _desa-contoh/config/config.php_. Edit berkas _desa/config/config.php_ dan masukkan setting yang diperlukan.

[tampilan config.php dari desa-contoh]

## Setting Konfigurasi Aplikasi

|Setting|Keterangan|Default|
| ---   | ---      | ---   |
|google_key|Masukkan Google API Key yang diperoleh dari Google. API Key ini diperlukan untuk menampilkan peta di modul web. Panduan memperoleh Google API Key ada di [Panduan Memasang Google API Key](Memasang-Google-API-Key)||
|libreoffice_path|Apabila server SID memakai sistem operasi Windows dan LibreOffice terpasang, masukkan di sini path ke program LibreOffice di server SID. LibreOffice dibutuhkan untuk menampilkan surat dalam format PDF, bukun RTF. Petunjuk lebih lanjut ada di [Panduan Mencetak Surat](Panduan-Mencetak-Surat).||
|website_title||Website Desa nama-desa|
|login_title||OpenSID|
|admin_title||Sistem Informasi Desa|
|sebutan_desa||desa|
