Kalau perubahan yang dilakukan memerlukan perubahan database, perubahan tersebut perlu dimasukkan ke dalam script migrasi di berkas `donjo-app/models/database_model.php`. Sesudah dimasukkan ke berkas ini, perubahan database itu bisa dilakukan melalui menu _Database > Migrasi DB_.

Langkah-langkah menambah script migrasi database dijelaskan berikut ini.

1. Cari setting variabel `$versionMigrate`. Cek apakah sudah ada migrasi ke versi berikutnya. Kalau belum ada, tambahkan, seperti terlihat di gambar berikut.

<img width="1280" alt="migrasi-1" src="https://user-images.githubusercontent.com/249563/77907625-acbeb000-72d5-11ea-8818-553a00b39d7c.png">

2. Cari method `_migrasi_db_cri()`. Di akhir method ini, cek apakah sudah ada panggilan ke migrasi versi berikutnya. Kalau belum ada, tambahkan, seperti terlihat di gambar berikut.

<img width="1280" alt="migrasi-2" src="https://user-images.githubusercontent.com/249563/77907642-b1836400-72d5-11ea-9b6a-f258acfdec70.png">

3. Cari file untuk migrasi ke versi berikutnya (ada di folder `donjo-app/models/migrations`). Kalau belum ada, tambahkan, seperti terlihat di gambar berikut.

<img width="1280" alt="migrasi-3" src="https://user-images.githubusercontent.com/249563/77907646-b21bfa80-72d5-11ea-8d1b-a4a7a8dc352c.png">

4. Di dalam file itu pastikan ada method `up()`. Di method itu masukkan perubahan database yang diperlukan. Pastikan script perubahan database itu bisa dijalankan berulang-ulang dengan aman. Lihat contoh lainnya di berkas `database_model.php` atau di file migrasi lainnya.

5. Buka file `donjo-app/helpers/opensid_helper.php`, dan naikkan nilai constant `VERSI_DATABASE`. VERSI_DATABASE disimpan di tabel `migrasi`. Kalau `VERSI_DATABASE` itu belum tercatat di tabel `migrasi`, maka Migrasi DB akan dijalankan secara otomatis pada waktu membuka OpenSID, untuk menjalankan perubahan database di langkah (4) di atas. 

<img width="1280" alt="migrasi-4" src="https://user-images.githubusercontent.com/249563/77908230-d2988480-72d6-11ea-96bd-2e521c3cca65.png">

6. Kalau perubahan yang dilakukan termasuk menambah `foreign key constraint` pada tabel, maka tabel tersebut perlu ditambahkan ke method `public function backup()` di file `donjo-app/models/Export_model.php`. Lihat gambar berikut. Perubahan ini diperlukan supaya hasil backup berisi urutan pembuatan tabel yang betul buat proses `restore` atau untuk diimpor melalui phpmyadmin.

<img width="1280" alt="petunjuk-migrasi" src="https://user-images.githubusercontent.com/249563/80769492-bcf5d380-8b90-11ea-9c64-1cba0e06ecfb.png">

