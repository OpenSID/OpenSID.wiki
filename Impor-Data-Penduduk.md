## Fitur Import Excel

Data penduduk dapat diimpor secara massal melalui fitur _Import Excel_. Data penduduk yang ingin dimasukkan ke database SID dimasukkan dulu ke dalam file Excel dan kemudian diimport. Fitur _Import Excel_ ini umumnya dipakai untuk memasukkan data penduduk awal pada saat mulai menerapkan SID di desa.

Untuk menampilkan laman _Import Excel_ di modul Administrasi, klik _Database > Import Excel_, seperti gambar di bawah ini.

<img src="https://cloud.githubusercontent.com/assets/249563/17589493/bcd1a662-6007-11e6-9b5f-32730e811cd7.jpg", width="80%">

Laman itu menampilkan petunjuk pengisian data penduduk pada file Excel yang akan diimpor. Penjelesan itu juga memberikan tautan file Excel yang berisi urutan kolom pengisian data dan daftar kode yang perlu digunakan. Tautan itu ditunjukkan pada gambar di atas. 

File pada tautan itu dapat dipergunakan untuk mengisi data penduduk yang akan diimport. File Excel tersebut berisi fitur untuk menampilkan daftar kode pada waktu mengisi data penduduk, seperti terlihat di gambar berikut.

[screen shot menunjukkan penampilan kode di file Excel]

Setelah mengisi data pada file Excel sesuai dengan contoh format yang sudah ada, selanjutnya klik tombol "Choose File" untuk memulai proses mengimport file Excel yang telah anda siapkan. 

[screen shot tombol untuk memilih file yang akan diimport]
<img src="https://cloud.githubusercontent.com/assets/20571259/17045999/5cdfee5a-5001-11e6-82f3-cf71dbbc27e3.png", width="80%">

Setelah memilih file Excel yang akan diimport, maka akan muncul tampilan gambar seperti di bawah ini:

<img src="https://cloud.githubusercontent.com/assets/249563/17589492/bcd02cb0-6007-11e6-95fe-aa50366d051a.jpg", width="80%">

Apabila data penduduk yang ada dalam database SID ingin dihapus dulu sebelum mengimport yang baru, centang _checkbox_ yang ditunjukkan pada gambar di bawah. Jangan dicentang apabila data yang diimport akan ditambahkan pada data penduduk yang sudah ada.

<img src="https://cloud.githubusercontent.com/assets/249563/17589494/bcd5fa46-6007-11e6-8a3f-03d0f8e00603.jpg", width="80%">

Klik tombol "Import" untuk mengimport file pilihan anda. Lamanya proses import ini tergantung jumlah data yang diimport, kemampuan perangkat komputer serta kecepatan jaringan internet (apabila instalasi SID ada di server hosting). 

Berikut tampilan gambar proses import data setelah anda klik "Import":
<img src="https://cloud.githubusercontent.com/assets/20571259/17046538/17915400-5007-11e6-9e6e-e6e08a84a495.png", width="80%">

## Perhatian

Bila data yang diimport akan ditambahkan (yaitu data yang ada tidak dihapus dulu), maka ketentuan berikut berlaku:

* Apabila di database sudah ada penduduk dengan NIK sama, maka data penduduk tersebut akan di-update dengan data yang diimport
* Pada waktu mengupdate data penduduk yang sudah ada, kolom data (misalnya Nama Ayah) tidak akan diupdate apabila kolom data tersebut kosong di baris file Excel yang sedang diimport. Yaitu, hanya kolom data yang berisi yang akan diupdate.

Apabila anda mengalami masalah pada waktu _Import Excel_, coba lihat lihat laman [Error Import Excel](Error-Import-Excel). Laman itu menjelaskan error yang sering dialami dan cara menanganinya.






