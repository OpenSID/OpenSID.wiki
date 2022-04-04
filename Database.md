![Database](https://user-images.githubusercontent.com/57283157/161460885-86d15fc8-0d80-485a-9d1a-e10ab99fc1a1.png)

Modul Database menyediakan fitur terkait administrasi database SID, termasuk backup/restore, Kosongkan DB dan Migrasi DB. Penjelasan fitur yang tersedia di Modul Database dijelaskan berikut ini.


### Backup / Restore

![database](https://user-images.githubusercontent.com/57283157/161460967-72aaa8ca-580d-4079-82b0-8d693ae30b0b.png)

**Backup** adalah fitur untuk membuat salinan data utama agar suatu waktu dibutuhkan bisa digunakan kembali. Backup terdiri dari 2 bagian, yakni : 
1. Backup Database (.sql)
![backup db](https://user-images.githubusercontent.com/57283157/161461466-72b5793b-4a23-4b52-9a8f-a2539ac6400e.png)
2. Backup Folder Desa
![backup folder desa](https://user-images.githubusercontent.com/57283157/161461500-8395e69e-ad59-4c07-aa54-2f5d5dff2294.png)


**Restore** adalah mengembalikan data backup ke dalam bentuk dan format aslinya.
![restore](https://user-images.githubusercontent.com/57283157/161461660-39d889ab-f13d-4d60-b8e4-f27642b77529.png)


**Catatan**
Untuk amannya data baik itu database maupun folder desa, sebelum melakukan update / melakukan migrasi sebaiknya lakukan backup terlebih dahulu. Atau mungkin lakukan backup rutin berdasarkan waktu tertentu.


### Kosongkan DB
![kosongkan db](https://user-images.githubusercontent.com/57283157/161461739-d3bf2683-7c77-4070-8813-5d37ab9ce069.png)
Biasanya pada saat menginstall SID, desa mengimpor data awal yang merupakan contoh yang disediakan agar pengguna dapat mempelajari fitur SID. Data awal tersebut tentunya mengandung data contoh yang bukan data desa.

Sebelum memasukkan data desa yang sebenarnya ke dalam database SID, data contoh tersebut perlu dikosongkan dulu. Pengosongan ini dapat dilakukan dengan mudah di laman Backup/Restore, seperti terlihat di gambar berikut. Fitur ini akan menghapus semua data contoh, termasuk data penduduk, data analisis, program bantuan, menu web, artikel dsbnya.

Untuk mengosongkan database dapat dilakukan dengan cara menekan tombol kosongkan DB (merah). Disamping tombol kosongkan DB tersedia pilihan untuk mengosongkan juga contoh menu statis dan dinamis.
![kosongkan db 2](https://user-images.githubusercontent.com/57283157/161461850-18f1580f-38ac-4efb-b646-2bf97a85923f.png)

## Migrasi DB
![migrasi db](https://user-images.githubusercontent.com/57283157/161462157-ba42b6d0-c0d8-420c-ad45-752ad792d622.png)

Fitur ini melakukan migrasi database SID ke struktur database OpenSID terkini. Jalankan migrasi setelah melakukan upgrade ke versi OpenSID baru, apabila catatan rilis tersebut menyatakan adanya perubahan struktur database. Catatan setiap rilis disediakan pada setiap rilis di https://github.com/OpenSID/OpenSID/releases.

Fitur ini juga dapat digunakan untuk membantu pengguna SID CRI (3.04, 3.10) memindahkan database mereka ke format OpenSID, tanpa kehilangan data. Petunjuk pindah dari SID CRI ada di [Panduan Pindah Dari SID CRI ke OpenSID](Panduan-Pindah-Dari-SID-CRI-ke-OpenSID).

Migrasi Database (Migrasi DB) ini juga berfungsi untuk mendeteksi adanya **web_theme** baru yang ditambahkan di dalam folder _/desa/themes_ agar nantinya bisa tampil di pilihan Pengaturan>Aplikasi. Selain itu, fitur _Migrasi DB_ juga diperlukan untuk mendeteksi surat ubahan desa yang ditambahkan ke folder _desa/surat_ supaya bisa muncul di Layanan Surat.

Pada versi OpenSID terbaru, migrasi dilakukan secara otomatis setelah melakukan upgrade sistem OpenSID. Jika terjadi gagal migrasi, bisa melakukan migrasi secara menual dengan menekan tombol migrasi yang sudah disediakan.
![melakukan migarasi](https://user-images.githubusercontent.com/57283157/161462328-1ba76202-b43f-425b-9a15-321194d4cd85.png)

Maka akan muncul permberitahuan bahwa proses migrasi sedengan dilakukan. Silahkan tunggu hingga selesai proses migrasi tersebut.
![proses migrasi](https://user-images.githubusercontent.com/57283157/161462381-405c3545-b392-460b-bf85-3dc0d9c830d1.png)

