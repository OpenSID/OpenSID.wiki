<h1 align="center">Website OpenSID Demo Mode</h1>

![Demo](https://user-images.githubusercontent.com/57283157/147029226-d3b088f2-23cf-4f35-83f8-38d84e398595.png)

### Website OpenSID Demo Mode
Website OpenSID Demo Mode hanya digunakan untuk uji coba ke pengguna untuk melihat fitur-fitur yang ada di OpenSID. Website demo pada OpenSID ada 2 versi, yakni versi premium (https://berputar.opensi.or.id/) atau umum (https://demo.opensi.or.id/).

### Pengaturan Mode Demo
Langkah-langkah sbb:
1. Buka file `desa/config/config.php`
2. Pada bagian `$config['demo_mode'] = true;` hapus komentar yang ada sebelumnya.

![Demo 1](https://user-images.githubusercontent.com/57283157/147029126-4263b429-b524-4b63-8693-f689b4528e85.png)

### Perbedaan Dengan atau Tampa Mengaktifkan Mode Demo
![Demo 2](https://user-images.githubusercontent.com/57283157/147029231-988ec118-2193-4028-9f9f-78fc1b763b04.png)
1. Beberapa fitur yg dibatasi seperti impor data penduduk, backup/restore database, dll.
2. Notifikan mode demo akan selalu tampil disetiap halaman yang menandakan bahwa websie tsb hanya digunakan untuk tahap ujicoba saja.

### Pulihkan Website Demo
1. Manual dengan hapus folder desa dan database kemudian pasang ulang layaknya baru yg dilakukan scr langsung lewa hosting.
2. Menggunakan CronJob, dgn langka sbb :
> > Contoh penggunaan Cron Job https://www.glennstovall.com/writing-cron-job-in-codeigniter/ <br/>
> > Perintah yang dapat digunakan `php /home/berputar.opensid.or.id/index.php job/restore/[nama_database]`