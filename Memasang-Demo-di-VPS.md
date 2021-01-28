Aplikasi tambahan yang diperlukan untuk melakukan proses update dari GIT, yaitu PUTTY. Bisa di diunduh melalui : https://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html, setelah terpasang/terinstall, langsung kita jalankan.

Saat PUTTY dijalankan, akan mencul jendela baru yang harus kita isi, yaitu HOSTNAME dan PORT, seperti pada gambar berikut : 

![](https://user-images.githubusercontent.com/45786885/104056136-90678080-5222-11eb-9594-6cf581e55638.png)

Setelah klik OPEN, akan muncul jendela utama PUTTY yang berupa command shell, pada isian LOGIN AS, kita ketik username untuk SSH yaitu : `demoo2325`, sedangkan untuk password, seperti yang sudah di bagikan pada grup Telegram Tim Rilis.

![](https://user-images.githubusercontent.com/45786885/104056713-7d08e500-5223-11eb-81c0-14b322d31c20.png)

Setelah kita masuk, langsung saja kita ketik perintah berikut. <br>
**Contoh 1 (UMUM) :** untuk demo.opensid.or.id dengan repo yg digunakan adalah repo umum. Lakukan update dalam satu baris perintah saja, yaitu : <br>
**`/bin/sh -c 'cd public_html && git checkout . && git pull'`** ---> [ENTER]
Tunggu hingga proses GIT PULL Selesai. <br>
**`EXIT`** ----> [ENTER] (untuk keluar dari PUTTY). <br>
![umum](https://user-images.githubusercontent.com/45786885/104058500-66b05880-5226-11eb-9dd9-8bd939054aaf.png)

**Contoh 2 (PREMIUM) :** untuk berputar.opensid.or.id dengan repo yg digunakan adalah repo premium. Lakukan update dengan perintah berikut, yaitu : <br>
**`'cd public_html'`** ---> [ENTER] <br>
**`'git fetch origin rilis'`** ---> [ENTER] (anda akan diminta memasukkan user dan password github anda). <br>
**`'git reset --hard FETCH_HEAD'`** ---> [ENTER] <br>
Tunggu hingga proses GIT PULL Selesai. <br>
**`EXIT`** ----> [ENTER] (untuk keluar dari PUTTY). <br>
![premium](https://user-images.githubusercontent.com/57283157/106180373-c7500700-61ce-11eb-8eec-b1f0fffb062e.JPG)
