Untuk melakukan _Import Data Awal_ ikuti langkah berikut:

Buka laman ini terlebih dahulu [http://localhost/phpmyadmin/](http://localhost/phpmyadmin/).

<img src="https://cloud.githubusercontent.com/assets/20512335/17802815/fbc43592-6624-11e6-8849-b54ff7738869.png" width="80%">

Selanjutnya buka database yang sudah dibuat > Klik Import > Pilih _Choose File_ (Chrome) atau _Browse_ (Firefox) > Pilih file _sid304_contoh_20160602.sql_ (atau contoh tanggal lain) yang ada difolder OpenSID > Klik _Open_ dan yang terakhir klik _GO_ untuk memulai proses import. Tampak seperti gambar berikut:

<img src="https://cloud.githubusercontent.com/assets/20512335/17802583/9e8075c2-6623-11e6-939b-49ebefadee7a.png" width="80%">

**gagal import data awal versi opensid 2019**
Jika mengalami kendala dalam import data awal pada phpmyadmin, dapat mengunakan data awal versi 2018 dapat di download [disini](https://github.com/OpenSID/OpenSID/archive/v18.06.zip). Apabila anda ingin berkontribusi mengembangkan opensid, dan anda melakukan instalasi baru (versi opensid 2019), anda perlu import data awal versi 2018. Selanjutnya sistem opensid akan melakukan migrasi otomatis ke versi database termutakhir saat proses instalasi.

Kemudian lakukan migrasi database pada modul pengaturan => database pada laman admin opensid
