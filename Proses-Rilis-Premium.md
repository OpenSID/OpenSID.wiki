Panduan ini menjelaskan langkah-langkah untuk melakukan rilis OpenSID versi Premium. Proses rilis untuk versi Umum ada di [[Proses Rilis Umum]].

Perilisan OpenSID versi resmi dilakukan pada tanggal 1 setiap bulan. Tetapi perbaikan dan penambahan fitur dilakukan secara terus-menurus. Proses rilis berjalan dijelaskan di [[Proses Rilis Premium Berjalan]].

Semua pengembangan perlu dihentikan lima hari sebelum rilis, untuk memberi waktu khusus untuk testing dan persiapan rilis. Dalam lima hari tersebut, perubahan masih mungkin dilakukan, untuk memperbaiki masalah yang ditemukan saat testing.

Langkah-langkah membuat rilis:

Sistem penomoran versi OpenSID menggunakan [Calendar Versioning](https://calver.org) dengan format _vYY.MM-premium_, di mana v adalah inisial dari kata Versi, _YY_ adalah Dua digit terakhir tahun rilis, dan _MM_ adalah bulan rilis (contoh _v21.06-premium_ untuk rilis bulan Juni 2021). Tambahan `-premium` adalah untuk membedakan versi ini dari rilis Umum dengan versi yang sama.

_Lima hari sebelum rilis:_

1. Lakukan testing untuk memastikan semua perubahan bekerja sesuai yang diinginkan. Lima hari sebelum rilis, bekukan semua perubahan script, dan umumkan di https://www.facebook.com/groups/OpenSID/ mengajak seluruh komunitas untuk ikut melakukan testing. Hanya lakukan perbaikan apabila ada kesalahan fatal akibat perubahan sejak rilis sebelumnya. <br><br> Sebelum membuat posting, yakinkan https://berputar.opensid.or.id sudah memuat versi pra-rilis terbaru siap untuk digunakan untuk testing.
2. Periksa setiap tema sebelum rilis untuk menampilkan logo idcloud host dan ingatkan pembuat tema untuk menerapkan.


_Pada hari rilis:_

Lakukan menggunakan branch `rilis-dev`.
1. Gabungkan branch bug-fix ke rilis-dev.
1. Lakukan update tema dan package dengan menjalankan `composer update --no-dev`.
1. Ubah nomor versi (VERSION) sesuai format di atas pada file `opensid_helper.php`. Juga ubah VERSI_DATABASE menggunakan format YYYYMMDD<nomor-urut-dua-digit>. Nomor urut harap dimulai dari 71. Sebagai contoh untuk rilis pada tanggal 1 November 2020, ubah menjadi 2021070171. Versi database digunakan untuk memungkinkan migrasi otomatis. 
1. Lengkapi catatan rilis di file `catatan_rilis.md`.
1. Di array `$versionMigrate` di file `donjo-app/models/Database_model.php` ubah baris migrasi terakhir mengarahkan ke [versi baru] . Misalnya ubah dari baris<br>
`'21.05' => array('migrate' =>'migrasi_2105_ke_2106, 'nextVersion' => NULL)`
<br>menjadi <br>
`'21.05' => array('migrate' =>'migrasi_2105_ke_2106, 'nextVersion' =>'21.06'),`
<br>Tambahkan baris migrasi untuk [versi baru], seperti contoh berikut: <br>
`21.06' => array('migrate' => migrasi_2106_ke_2107, 'nextVersion' => NULL)`
1. Buat file migrasi baru, misalnya : 
`migrasi_2106_ke_2107.php` dan `migrasi_premium_2107.php` dan sesuaikan isi migrasinya.
1. Hapus dan install ulang folder `desa` menggunakan `desa-contoh`. Ini untuk menjamin contoh data awal nanti tidak berisi data tidak terduga. 
1. Lengkapi contoh data awal menggunakan langkah berikut:
    1. Restore database ke contoh data awal untuk [versi lama].
    1. Jalankan _Database > Migrasi DB_.
    1. Tambahkan contoh data untuk fitur baru yg ditambahkan di rilis ini https://github.com/OpenSID/OpenSID/wiki/Proses-Rilis-Premium/_edit#lengkapi-contoh-data-awal.
    1. Jalankan _Database > Backup_ untuk menghasilkan contoh data awal untuk [versi baru]. 
    1. Yakinkan restore database menggunakan contoh data awal baru berjalan sukses.
    1. Hapus file contoh data awal untuk [versi lama].
1. Kecuali folder `desa/config` salin semua subfolder `desa` ke `desa-contoh` untuk menggantikan semua subfolder lainnya. Dengan langkah ini, semua file unggahan terkait data contoh awal akan ikut masuk ke `git` dan akan tersedia bagi pengguna.
1. Lakukan testing install baru menggunakan contoh data awal. Lakukan testing upgrade dengan me-restore contoh data awal dari rilis sebelumnya dan kemudian menggunakan menu _Database > Migrasi DB_
1. Kirim semua perubahan sebagai `pull request` supaya bisa digabungkan ke branch `rilis-dev` oleh pengawas rilis.
1. Siapkan draft rilis di https://github.com/OpenSID/premium/releases, isi kolom tag dengan versi sesuai format di atas. Simpan sebagai draft. `Jangan dipublish`. Nanti dipublish terpisah pada langkah berikut setelah pull request telah digabung oleh pengawas rilis.
1. `Tunggu pemberitahuan dari pengawas rilis bahwa pull request persiapan rilis telah digabung`. Proses review oleh pengawas rilis ada di bawah (https://github.com/OpenSID/OpenSID/wiki/Proses-Rilis-Premium#review-sebelum-rilis).
1. Publish rilis. Langkah ini hanya dilakukan setelah ada konfirmasi dari pengawas rilis bahwa langkah 8 telah selesai. Yaitu pull request persiapan rilis telah digabung ke branch `rilis-dev` pada tanggal 1, dan telah diobfuscate ke branch `beta`.
1. Update situs demo https://berputar.opensid.or.id dengan rilis baru. Petunjuk mengupdate website demo ini ada di [[Memasang Demo di VPS]].
1. Umumkan rilis di Forum Pengguna dan Pegiat OpenSID di https://www.facebook.com/groups/OpenSID/
1. Lengkapi panduan untuk disesuaikan dengan perubahan di rilis baru. Akan lebih mudah melengkapi panduan sambil jalan, setelah setiap pull request digabung ke `master`.
1. Buat posting di https://www.facebook.com/groups/OpenSID/, mengajak pegiat membuat installer Windows untuk rilis baru.

## Lengkapi Contoh Data Awal

Contoh data awal perlu dilengkapi untuk membantu menjelaskan perbaikan atau fitur baru yang ditambahkan di rilis.

Cara untuk melengkapi data contoh awal (tidak perlu menyunting berkas .sql secara langsung):

1. Restore data contoh awal menggunakan menu _Database > Backup/Restore_
2. Kalau ada perubahan yg dilakukan melalui migrasi, jalankan _Database > Migrasi DB_
3. Ubah/tambah data yang diperlukan melalui fitur aplikasi biasa
4. Buat data contoh awal yang baru dengan melakukan backup melalui menu _Database > Backup/Restore_
5. Ubah nama berkas data contoh menggunakan tanggal waktu melakukan backup.

### Review sebelum rilis

Pull request yang dikirim pelaksana rilis perlu diperiksa oleh pengawas rilis sebelum digabung ke rilis. Proses review ini mencakup:
1. Memeriksa setiap file yg diubah.
2. Memasang dan menjalankan. Periksa migrasi berjalan semestinya dan versi yang ditampilkan benar.
3. Restore database menggunakan contoh data awal dan pastikan normal.
4. Impor contoh data awal menggunakan phpmyadmin and pastikan normal.

Setelah lolos pemeriksaan, gabung pull request tersebut ke branch `rilis-dev` dan push ke repo.

Kemudian beritahu pelaksana rilis, supaya proses rilis di atas dapat dilanjutkan.

## Rilis
Obfuscate branch `rilis-dev` ke branch `rilis`, menyiapkan branch yg rilis.
```
git checkout rilis-dev
git branch -D rilis
git checkout -b rilis
php make_obfuscate
git add .
git commit -m "Obfuscate"
git tag v[versi]-premium
git push -uf [remote] rilis
git push [remote] -uf v[versi]-premium
```

**# Catatan:** 
* unduh [make_obfuscate.php](https://gist.github.com/andifahruddinakas/49ca5e6a63802944c8d2ab21cad0b4ab)
* push tag yg diperlukan saja, jangan gunakan peritah `git push --tag`

## Sesudah Rilis
Buat branch `bug-fix` dari branch `rilis-dev`, untuk pengembangan rilis selanjutnya.
```
git checkout rilis-dev
git branch -D bug-fix
git checkout -b bug-fix
```
Sesudah proses rilis selesai, hapus branch `beta` dan `rilis-bug-fix` (krn belum digunakan) yang ada diopensid premium sehingga hanya ada branch `rilis`, `rilis-dev`, `bug-fix` dan branch tertentu.


## Lengkapi Panduan

Perbaiki atau lengkapi panduan di [Wiki OpenSID](https://github.com/OpenSID/OpenSID/wiki) sesuai dengan perubahan atau penambahan fitur yang dilakukan di rilis.

Petunjuk melengkapi panduan ada di [[Mengembangkan Panduan OpenSID]].

