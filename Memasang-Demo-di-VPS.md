Aplikasi tambahan yang diperlukan untuk melakukan proses update dari GIT, yaitu PUTTY. Bisa di diunduh melalui : https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html, setelah terpasang/terinstall, langsung kita jalankan.

Saat PUTTY dijalankan, akan mencul jendela baru yang harus kita isi, yaitu HOSTNAME dan PORT, seperti pada gambar berikut : 

![](https://user-images.githubusercontent.com/45786885/104056136-90678080-5222-11eb-9594-6cf581e55638.png)

Setelah klik OPEN, akan muncul jendela utama PUTTY yang berupa command shell, pada isian LOGIN AS, kita ketik username untuk SSH yaitu : `demoo2325`, sedangkan untuk password, seperti yang sudah di bagikan pada grup Telegram Tim Rilis.

![](https://user-images.githubusercontent.com/45786885/104056713-7d08e500-5223-11eb-81c0-14b322d31c20.png)

Setelah kita masuk, langsung saja kita ketik perintah untuk melakukan GIT PULL dalam satu baris perintah saja, yaitu :

**`/bin/sh -c 'cd public_html && git checkout . && git pull'`** ---> [ENTER]

![](https://user-images.githubusercontent.com/45786885/104058500-66b05880-5226-11eb-9dd9-8bd939054aaf.png)

Tunggu hingga proses GIT PULL Selesai.

Kemudian setelah selesai, jangan lupa kita ketik **`EXIT`** ----> [ENTER], untuk keluar dari PUTTY