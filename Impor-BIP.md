## Fitur Impor BIP

Buku Induk Penduduk (BIP) yang diperoleh dari Disdukcapil dalam format Excel dapat diimpor langsung ke dalam database SID melalui fitur _Impor BIP_. Fitur _Impor BIP_ ini dipakai untuk memasukkan data penduduk awal dan tidak dapat digunakan lagi apabila sudah terdapat data penduduk.

Perlu diperhatikan, bahwa data BIP hanya berisi data layanan pada Disdukcapil, dan belum tentu mencerminkan keadaan penduduk terkini di desa. Misalnya, data BIP tidak akan berisi penduduk yang belum memiliki KTP atau NIK.

Fitur _Impor BIP_ dapat mengimpor data penduduk dalam format:

1. BIP 2012
2. BIP 2016
3. BIP E-KTP
4. BIP 2016 Luwu Timur
5. Data SIAK

## 
1. BIP 2012
<img src="https://cloud.githubusercontent.com/assets/249563/20334057/1a4c15b0-ac1c-11e6-9c5a-8c51d5f20951.jpg" width="80%">

## 
2. BIP 2016
<img src="https://cloud.githubusercontent.com/assets/249563/20334111/7ed48f94-ac1c-11e6-942d-114065812793.jpg" width="80%">

## 
3. BIP E-KTP
<img src="https://user-images.githubusercontent.com/51182125/61580262-16c56980-ab3a-11e9-95fb-93b0b22b7caa.png" width="80%">

## 
4. BIP 2016 Luwu Timur
<img src="https://user-images.githubusercontent.com/51182125/61580259-162cd300-ab3a-11e9-99b7-9f74bf6a4a46.png" width="80%">

## 
5. Data SIAK
<img src="https://user-images.githubusercontent.com/51182125/61580261-162cd300-ab3a-11e9-989b-68bbcf798a5f.png" width="80%">

## 
Untuk menampilkan laman _Impor BIP_ di modul Penduduk, klik tombol _Impor / Ekspor > Impor BIP_, seperti gambar di bawah ini.
<img src="https://user-images.githubusercontent.com/14155050/161415858-dfa57954-ddf3-44ef-97ab-08f739e15c58.png" width="80%">

<img src="https://user-images.githubusercontent.com/14155050/161415859-81299af0-928f-42a0-acbf-5de993f72ae3.png" width="80%">

## Syarat Data

Laman itu menampilkan petunjuk pengisian data penduduk pada file BIP yang akan diimpor. Penjelasan itu juga memberikan tautan contoh berkas BIP 2012 dan BIP 2016. Tautan itu ditunjukkan pada gambar di atas.

> **Fitur _Impor BIP_ hanya mengenal Excel format 2003 (Excel 97-2004 Workbook, berakhiran .xls). Apabila berkas BIP yang akan diimpor tidak dalam format itu, maka perlu disimpan (_Save As_) dulu ke dalam format itu.**

> **Format semua cell tanggal, seperti tanggal lahir, di berkas Excel BIP perlu diubah menjadi dd/mm/yyyy (misalnya 23/07/1964). Apabila dibiarkan dalam format dd/mm/yy (misalnya 23/07/64), tanggal tersebut tidak akan terimpor dengan benar.**

## Proses Impor

Setelah berkas selesai disiapkan, klik tombol _Choose File_ untuk memilih berkas BIP yang akan diimpor.

<img src="https://user-images.githubusercontent.com/14155050/161415860-f07d741a-34db-4f13-900f-03b09ab8be3c.png" width="80%">

Setelah memilih berkas BIP yang akan diimpor, hapus data penduduk contoh yang ada dalam database SID sebelum mengimpor yang baru, centang _checkbox_ yang ditunjukkan pada gambar di bawah. Maka akan muncul tampilan seperti gambar di bawah ini:

<img src="https://user-images.githubusercontent.com/14155050/161415861-1878cc51-db33-4437-90b7-4ea5008ec254.png" width="80%">


Klik tombol _Impor_ untuk mengimpor berkas pilihan anda. Lamanya proses impor ini tergantung jumlah data yang diimpor, kemampuan perangkat komputer serta kecepatan jaringan internet (apabila instalasi SID ada di server hosting).

Apabila anda mengalami masalah pada waktu _Impor BIP_, coba lihat lihat laman [Error Impor Excel](Error-Import-Excel). Laman itu menjelaskan error yang sering dialami dan cara menanganinya.

