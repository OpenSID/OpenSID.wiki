OpenSID API senantiasa dikembangkan berdasarkan permintaan komunitas OpenDesa, dan tidak menutup kemungkinan disetiap bulannya ada perubahan fitur baru, sehingga perlu adanya Update OpenSID API agar tidak tertinggal dari versi yang terus dikembangkan. 

### Cara Update Di Server Local
1. Buka repo opensid-laravel pada github yaitu pada link https://github.com/OpenSID/opensid-laravel
2. Buka folder opensid-laravel lokal menggunakan editor (editor yang digunakan oleh penulis menggunakan [Visual Studio Code](https://code.visualstudio.com/)).
3. Buka Terminal  
4. Pastikan bahwa remote sudah diarahkan ke repo opensid-laravel. untuk cek remote pada terminal dengan cara ketik "git remote -v", hasilnya seperti berikut:
```
origin  https://github.com/OpenSID/opensid-laravel.git (fetch)
origin  https://github.com/OpenSID/opensid-laravel.git (push) 
```
5. Pastikan bahwa ada pada branch "main". untuk cek remote pada terminal dengan cara ketik "git branch".
6. Apabila belum ada pada branch "main", maka perlu pindah branch dengan cara ketik "git checkout main". 
7. Ketikan "git pull origin main", tunggu sampai proses update selesai.  
8. Ketik "php artisan serve" untuk menjalankannya.

### Cara Update Pada Share Hosting
untuk melakukan update ke sharehosting, silahkan ikuti langkah2 berikut ini :
1. Buka halaman File Manager pada Cpanel Anda.
2. Backup terlebih dahulu file opensid-laravel yang berada di cpanel.
3. Compress semua Source code opensid-laravel yang telah diupdate dari github (kecuali folder public dan file .env).
4. Upload opensid-laravel.zip ke cpanel hosting Anda.
5. Extract file opensid-laravel.zip

