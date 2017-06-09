Pada template (tema) Hadakewa terdapat icon Sosial Media pada menu atas, namun saat ini pengguna OpenSID yang tidak memiliki pemahaman mengenai PHP dan HTML akan kesulitan untuk mengubah link dibalik icon Sosial Media tersebut.
Langka pertama adalah pemahaman lokasi folder-folder OpenSID.
Gambar dibawah ini adalah struktur folder-folder OpenSID
![](http://www.opensid.info/gambar_1.jpg)

Gambar 1 – Struktur folder-folder OpenSID

![](http://www.opensid.info/gambar_2.jpg)

Gambar 2 – Struktur Folder Tema Hadakewa

Setelah paham mengenai struktur folder OpenSID sekarang mulai dengan melakukan perubahan link akun Sosial Media pada menu atas.

Untuk menu diatas scriptnya berada didalam file menu.tpl.php yang terdapat didalam folder “themes\hadakewa\partials”

Buka file tersebut dengan menggunakan notepad, (disini saya biasanya menggunakan Notepad++).

![](http://www.opensid.info/gambar_3.jpg)

Gambar 3 – Tampilan isi file menu.tpl.php

![](http://www.opensid.info/gambar_3_1.jpg)

Gambar 4 – Perubahan dilakukan pada script yang diberi tanda merah

Pada script tersebut terdapat URL link 

![](http://www.opensid.info/gambar_4_1.jpg)

![](http://www.opensid.info/gambar_4.jpg)

![](http://www.opensid.info/gambar_4_2.jpg)

![](http://www.opensid.info/gambar_4_3.jpg)

Gambar 5 – Script yang akan dibuah

URL tersebut harus diubah sesuai dengan URL social media anda, misal menjadi

<a href=”https://www.facebook.com/groups/OpenSID/” target=”_blank”>

Dari mana mendapatkan URL tersebut dan mengapa ada perintah target=”_blank”

Untuk mendapatkan URL Sosial Media adalah dengan cara (perhatikan gambar dibawah ini yang diberi tanda merah)

![](http://www.opensid.info/gambar_5.jpg)

Gambar 6 – URL Sosial Media

Dari gambar diatas telah dijelaskan bagian URL Sosial Media yang dipakai. Copy URL tersebut dan masukan pada script seperti gambar dan penjelasan diatas.

Mengapa ada target=”_blank” perintah tersebut untuk membuat icon social media membuka halaman baru saat diakses.

Setelah semua URL Sosial Media diganti simpan (Save) file tersebut dan lakukan refresh halaman web anda.

Terimakasih. 


Salam

Happy Agung

