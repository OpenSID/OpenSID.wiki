Pada versi Premium, sesudah rilis resmi pada tgl 1 setiap bulan, perubahan dikelola menggunakan dua branch, sbb:
1. Branch `bug-fix` untuk perbaikan bugs/error yang ditemukan pada rilis resmi sebelumnya. Branch ini di-obfuscate ke branch `rilis-bug-fix`. Branch `rilis-bug-fix` ini yang diberikan kepada pelanggan Fitur Premium;
2. Branch `rilis-dev` untuk penambahan fitur baru. Semua perbaikan di `bug-fix` juga di-merge ke branch `rilis-dev`. Branch ini di-obfuscate ke branch `beta`. Branch `beta` ini disediakan bagi para tester untuk diujicoba dan dipasang di https://berputar.opensid.or.id.

Rincian kedua proses ini diberikan di bawah ini.

## Perbaikan Error/Bugs

Proses berikut adalah untuk memperbaiki error yg ditemukan di rilis resmi pada tgl 1 setiap bulan. Yaitu bukan untuk error yg ditemukan terkait penambahan fitur baru. 

Lakukan perbaikan di branch sendiri, katakan branch `perbaikan`. Sesudah siap, kirim sebagai pull request ke branch `bug-fix`. Minta programmer yg bukan anda untuk melakukan review. Setelah lolos review, programmer yg melakukan review perlu menggabungkan ke rilis. Proses penggabungan adalah sebagai berikut:

1. Pastikan nomor versi sudah benar di `donjo-app/helpers/opensid_helper.php`. Nomor versi yg benar menggunakan format `v[versi]-premium-rev[nn]`, di mana [nn] adalah nomor urut dua digit 01, 02, dstnya. Contoh tag `v21.07-premium-rev01`. Gunakan nomor urut pada bug-fix sebelumnya plus 1. Kalau ini perbaikan pertama setelah rilis resmi pada tgl 1, gunakan nomor urut 01. 

1. Kalau perbaikannya menambah migrasi baru, pastikan versi database di `donjo-app/helpers/opensid_helper.php` sudah benar, dan penamaan method terkait di file migrasi menggunakan versi database tersebut. Versi database menggunakan format `[yyyymmdd][nomor urut dua digit]`. Nomor urut rilis bug-fix mulai dari 41. Naikkan nomor urut setiap kali mengubah struktur database.

1. Merge branch `perbaikan` ke branch `bug-fix`
    ```
    git checkout bug-fix
    git pull
    git merge perbaikan
    git push
    ```

## Fitur baru

Proses berikut adalah untuk menambah fitur baru di rilis resmi pada tgl 1 setiap bulan. Juga gunakan proses ini untuk error yg ditemukan terkait penambahan fitur baru tersebut.

Lakukan perbaikan di branch sendiri, katakan branch `perbaikan`. Sesudah siap, kirim sebagai pull request ke branch `rilis-dev`. Minta programmer yg bukan anda untuk melakukan review. Setelah lolos review, programmer yg melakukan review perlu menggabungkan ke rilis. Proses penggabungan adalah sebagai berikut:

1. Pastikan nomor versi sudah benar di `donjo-app/helpers/opensid_helper.php`. Nomor versi yg benar menggunakan format `v[versi]-premium-beta[nn]`, di mana [nn] adalah nomor urut dua digit 01, 02, dstnya. Contoh tag `v21.07-premium-beta01`. Gunakan nomor urut pada bug-fix sebelumnya plus 1. Kalau ini penambahan fitur pertama setelah rilis resmi pada tgl 1, gunakan nomor urut 01. 

1. Kalau perbaikannya menambah migrasi baru, pastikan versi database di `donjo-app/helpers/opensid_helper.php` sudah benar, dan penamaan method terkait di file migrasi menggunakan versi database tersebut. Versi database menggunakan format `[yyyymmdd][nomor urut dua digit]`. Nomor urut rilis rilis-dev mulai dari 71. Naikkan nomor urut setiap kali mengubah struktur database.

1. Merge branch `perbaikan` ke branch `rilis-dev`
    ```
    git checkout rilis-dev
    git pull
    git merge perbaikan
    git push
    ```

## Rilis Beta dan Rilis Bug-Fix
Proses rilis beta dan rilis bug-fix dilakukan 1 kali dalam seminggu (tgl 7, 14, 21) jika ada perubahan di branch rilis-dev dan bug-fix. Sehingga akan ada 3 rilis susulan baik itu rilis beta maupun rilis bug-fix. Namun kasus tertentu, jika setelah dirilis terdapat error yang sangat mendesak dan tdk bisa menunggu, maka bisa langsung membuat perbaikan secepat mungkin.
### - Rilis Beta (untuk pengguna tester)
1. Hapus branch `rilis-bug-fix` di lokal anda
    ```
    git branch -D rilis-bug-fix
    ```
1. Buat ulang branch `rilis-bug-fix` menggunakan branch `bug-fix` terbaru (lakukan pull terlebih dahulu)
    ```
    git checkout -b rilis-bug-fix
    ```
1. Obfuscate branch `rilis-bug-fix`
    ```
    php make_obfuscate.php
    git add .
    git commit -m "Obfuscate"
    git push -uf premium rilis-bug-fix
    ```
1. Beri tag pada branch `rilis-bug-fix` dengan nama tag `v[versi]-premium-rev[nn]`, di mana [nn] adalah nomor urut dua digit 01, 02, dstnya. Contoh tag `v21.07-premium-rev01`.
    ```
    git tag -a v21.07-premium-rev01
    git push --tags
    ```

### - Rilis Bug-Fix
1. Hapus branch `beta` di lokal anda
    ```
    git branch -D beta
    ```
1. Buat ulang branch `beta` menggunakan branch `rilis-dev` terbaru (lakukan pull terlebih dahulu)
    ```
    git checkout -b beta
    ```
1. Obfuscate branch `beta`
    ```
    php make_obfuscate.php
    git add .
    git commit -m "Obfuscate"
    git push -uf premium beta
    ```
1. Beri tag pada branch `beta` dengan nama tag `v[versi]-premium-beta[nn]`, di mana [nn] adalah nomor urut dua digit 01, 02, dstnya. Contoh tag `v21.07-premium-beta01`.
    ```
    git tag -a v21.07-premium-beta01
    git push --tags
    ```