Petunjuk ini menjelaskan cara membuat SMS Gateway dengan Gammu untuk OpenSID.

## Apa itu Gammu?

Gammu adalah sebuah aplikasi yang dapat digunakan untuk mengelola berbagai fungsi pada handphone, modem dan perangkat sejenis lain nya. Fungsi-fungsi yang dapat dikelola oleh Gammu antara lain adalah fungsi nomor kontak (Phonebook) dan fungsi SMS.

Gammu merupakan salah satu pustaka atau library opensource yang dibuat sebagai gateway atau penghubung antara handphone dengan perangkat komputer. 

Pada OpenSID, Gammu digunakan sebagai SMS Gateway.

Untuk penjelasan lebih lanjut, lihat:
* https://www.istanakecilku.com/gammu-sms-gateway/
* https://wammu.eu/gammu/

## Langkah-langkah Instalasi Gammu

### Unduh Gammu

Unduh Gammu dari http://wammu.eu/gammu/. Pilih Gammu sesuai dengan operating system (O/S) yang digunakan. Karena proses instalasi berbeda untuk setiap O/S, sebagai contoh di sini dijelaskan khusus untuk Windows.

Unduh aplikasi Gammu yang berformat .zip dan ekstrak pada direktori yang diinginkan (katakan _gammu_).

Masuk ke direktori C:\gammu\share\doc\gammu\examples\config. 

Cari file _gammurc_ dan _smsdrc_. Copy kedua file tersebut dan masukkan ke dalam direktori C:\gammu\bin.

### Setting port modem di Windows

Colokkan HP yang akan digunakan sebagai modem ke komputer.

Lakukan instalasi modem yang digunakan, dengan meliha lihat port yang terdapat pada modem pada _Device Manager_. _Device Manager_ dapat dilihat dengan cara melakukan: 
* klik kanan pada Computer atau mycomputer yang ada pada menu Start, 
* lalu pilih Manage, selanjutnya pilih _Device Manager_, dan 
* selanjutnya pilih node modem, 
* di sana pilih modem yang kita pergunakan tersebut.
 
![windows-modem-setting](https://user-images.githubusercontent.com/249563/37241937-410dbb5a-24b5-11e8-9c98-54ed90ad0d82.png)

Klik 2x pada modem yang kita pergunakan. Misalnya, di gambar di atas pilih Nokia 2700 Classic sebagai media mengiriman SMS. Selanjutnya pilih tab modem dan di situ temukan port yang akan dipergunakan.
 
![windows-port-setting](https://user-images.githubusercontent.com/249563/37241938-4144a516-24b5-11e8-8765-6b7351a70a92.png)

### Edit file _gammurc_

Edit file _gammurc_ bagian _device_ dan sesuaikan dengan port yang ditemukan sebelumnya untuk modem. Dalam contoh berikut port yang digunakan adalah port com11. Untuk setting _connection_, sesuaikan dengan modem/hp yang digunakan. Daftar tipe _connection_ dapat dilihat pada tautan http://wammu.eu/phones/. Misalnya pada contoh berikut modem yang dipergunakan memiliki tipe koneksi _at_. Contoh pengisian file _gammurc_ dapat dilihat berikut ini.

```
[gammu]
device = com11:
connection = at
```
### Cek modem sesuai setting

Selanjutnya masuk ke dalam command promt, kemudian masuk ke direktori bin yang ada pada hasil ekstrak file .zip gammu dan ketikan perintah "gammu --identify", untuk masuk ke direktori gammu anda dapat mengetikan perintah berikut ini pada cmd sesuaikan denngan nama forlder yang anda pergunakan
 
![gammu-identify](https://user-images.githubusercontent.com/249563/37241930-4025bda0-24b5-11e8-8105-f29a0a9b6697.png)

Selanjutnya untuk melakukan pengecekan apkah modem yang pakai telah sesuai dengan setingan yang kita pergunakan maka kita dapat mengetikan perintah berikut ini pada direktori bin "gammu --identify" dan aplikasi gammu akan memberitahukan jika settingan kita benar.

![gammu-identify-hasil](https://user-images.githubusercontent.com/249563/37242000-1a184398-24b6-11e8-94b4-233d6300c584.png)

 
### Buat database untuk Gammu

Pada tahap selanjutnya buat database dengan menggunakan nama "sms" pada mysql dan import file database gammu yang ada dalam direktori hasil ekstrak file.zip gammu yang bernama "mysql.sql". file database tersebut berada pada direktori
D:\Gammu-1.32.0-Windows\share\doc\gammu\examples\sql
 Selanjutnya edir file "smsdrc" pada bagian "device" dan "port" sesuaikan dengan "UI Interface" seperti pada fil gammurc, begitu juga pada bagian "connection". kita dapat sesuaikan dengan modem/hp yang digunakan seperti pada setingan yang terdapat pada gammurc. isi file smsdrc adalah sebagai berikut:

```
[gammu]
device = com11:
connection = at
[smsd]
port = com11:
connection = at
PIN = 1234
debuglevel = 0
commtimeout = 30
sendtimeout = 30
service = mysql
checksecurity = 0
user = root
password =
pc = localhost
database = sms
driver = native_mysql
```

Pastikan kita menjalankan sevice Mysql dengan mencentang pada bagain modul svc yang terdapat pada control panel xampp

![service-mysql](https://user-images.githubusercontent.com/249563/37241935-40d59dba-24b5-11e8-9bb2-301a2be0bc9a.png)

### Buat service Gammu

Tahap selanjutnya masuk ke command promt sebagai administrator, kemudian masuk ke dalam direktori bin hasil dari ektrakan gammu yang kita download tadi lalu ketikkan perintah "gammu-smsd -c smsdrc -i". perintah yang kita ketikan tadi bertujuan untuk membuat service gammu pada komputer yang kita pergunakan.
 
![service-gammu](https://user-images.githubusercontent.com/249563/37241932-409dd6f0-24b5-11e8-9221-0b7fff1b6250.png)
 

Untuk melihat service gammu tersebut terlah terinstall dengan baik, kita dapat melakukan pengecekan terlebih dahulu pada "Control Panel > Administrative Tools > service" atau kita dapat mengetikan "services" pada form yang ada pada start jika anda menggunakan windows 7.

![cek-service-gammu](https://user-images.githubusercontent.com/249563/37241999-19de3338-24b6-11e8-8bac-fa2dd62f6e04.png)
 
### Tes pengiriman SMS

Pada tahap berikutnya kita akan mencoba mengirimkan sms dengan menggunakan perintah berikut ini. sebelumnya kita masuk ke command promp. lalu masuk ke bin pada gammu dengan menggunakan command promp lalu kita ketikan perintah berikut ini "gammu --sendsms text 089732xxxxxxxx". kemudian masukkan pesan . Setelah pesan yang kita ketikkan selesai kita selanjutnya tekan "enter". kemudian tekan "Ctrl+z" dan ketikan simbol titik dua ":"  kemudian tekan "enter". kita dapat melihat contoh berikut ini.

![kirim-sms](https://user-images.githubusercontent.com/249563/37241931-40647acc-24b5-11e8-89a5-268923244075.png)
 
### Tes pengiriman SMS melalui OpenSID

Jika pengiriman sms tersebut berhasil, maka tahap selanjutnya kita dapat mencoba untuk mengirimkan sms melalui database mysql yang telah kita buat tadi. kita dapat mengetikan perintah berikut ini pada mysqlfront atau aplikasi fron end datatabese tersebut.
insert into outbox (DestinationNumber, TextDecoded, CreatorID) values ‘0857696xxxxx’,’Coba sms pake Database’,’Gammu’);
Maka dengan kita memasukkan data tersebut ke database, sms akan otomatis terkirim ke nomor tujuan yang ada pada database yang telah kita masukkan. kita dapat melakukan pengecekan dengan melihat pada tabel "senditems" jika sms yang kita telah kirim tersebut berhasil sampat pada nomor tujuan, 

baca juga Cara Menggunakan Aplikasi E-Faktur
Kesimpulan
Dalam penggunaan aplikasi ini sangat tidak disarankan menggunakan handphone yang sama dengan milik saya, hal ini dikarenakan handphone yang saya pergunakan tidak dapat dibaca oleh gammu pada saat sms diterima, jadi saya sarankan anda menggunakan modem yang memang telah kompatibel dengan aplikasi gammu tersebut.

Setelah kita berhasil melakukan setting pada gammu dan setting pada MySQL gammu maka tahap selanjutnya kita bisa membuat sms gateway dengan mempergunakan bahasa pemrograman apapun termasuk juga bahasa pemrograman Visual Basic .NET (VB .NET) atau pemrogrmaan web dengan mempergunakan bahasa pemrograman PHP.

Asalkan kita memasukkan data ke database MySQL gammu maka kita akan dapat mengirimkan dan menerima sms dan menampilkan nya pada aplikasi yang telah kita buat dengan bahasa pemrograman apapun.
Sekian penjelasan saya Cara membuat SMS Gateway dengan gammu dan mysql untuk membantu membuat aplikasi sms gateway dengan menggunakan berbagai bahasa pemrograman yang kita pergunakan. salam newbie code news

