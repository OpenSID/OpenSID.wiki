Petunjuk ini menjelaskan cara membuat SMS Gateway dengan Gammu dan Mysql.

## Apa itu Gammu?

Gammu adalah sebuah aplikasi yang dapat digunakan untuk mengelola berbagai fungsi pada handphone, modem dan perangkat sejenis lain nya. Fungsi-fungsi yang dapat dikelola oleh Gammu antara lain adalah fungsi nomor kontak (Phonebook) dan fungsi SMS.

Gammu merupakan salah satu pustaka atau library opensource yang dibuat sebagai gateway atau penghubung antara handphone dengan perangkat komputer. 

Pada OpenSID, Gammu digunakan sebagai SMS Gateway.

Untuk penjelasan lebih lanjut, lihat:
* https://www.istanakecilku.com/gammu-sms-gateway/
* https://wammu.eu/gammu/

## Langkah-langkah Instalasi gammu

Gammu saat ini sudah memiliki versi yang lebih baru dengan seri gammu 1.36.2 yang dapat kita download pada website gammu tersebut atau kita dapat mendownload di http://wammu.eu/gammu/, pilih lah gammu dengan operating system yang sesuai dengan os yang anda miliki saat ini, namun dikarenakan saya saat ini menggunakan operating system windows maka saya sarankan anda memilih gammu yang dapat dipergunakan pada operating system windows sajah.

Proses intalasi smsgateway gammu sangat lah mudah, tidak sesulit yang kita bayangkan anda tidak akan tersesat hanya tinggal mengikuti langkah-langkah berikut ini.
1  anda dapat mendownload aplikasi xampp pada http://www.apachefriends.org
2. selanjutnya silahkan anda download aplikasi gammu yang beberbentuk .zip untuk operating system  windows dan aplikasi tersebut dapat anda download pada http://wammu.eu/download/gammu/win32/.
3. ekstrak file .zip gammu tersebut pada direktori yang kita inginkan lalu masuk ke direktori

C:\Gammu-1.32.0-Windows\share\doc\gammu\examples\config
Carilah file gammurc dan smsdrc, copy kedua file tersebut dan masukkan kedalam direktori 
C:\Gammu-1.32.0-Windows\bin
 lakukan lah instalasi modem yang anda pegunakan lalu lihat port yang terdapat pada modem pada device manager, device manager dapat anda lihat dengan cara melakukan klik kanan pada Computer atau mycomputer yang ada pada menu start lalu pilih manage selanjutnya pilih "Device Manager" dan selanjutnya pilih node modem, disana kita akan melihat modem yang kita pergunakan tersebut.
 

Klik 2x pada modem yang kita pergunakan, kebetulan saat ini saya menggunakan handphone nokia 2700 classic sebagai media mengiriman sms ini. selanjutnya pilih tab modem dan kita dapat menemukan port yang kita pergunakan tersebut.
 



Edit file "gammurc" bagian "device" disesuaikan dengan port yang kita pergunakan disini port yang saya gunakan adalah port com11, sedangkan untuk "connection" sesuaikan dengan modem/hp yang digunakan . misalnya pada modem yang kita pergunakan memiliki tipe koneksinya adalah "at", daftar tipe connecvtion dapat dilihat pada link "http://wammu.eu/phones/". isis file gammurc adalah sebagai berikut
[gammu]
device = com11:
connection = at
Selanjutnya masuk ke dalam command promt, kemudian masuk ke direktori bin yang ada pada hasil ekstrak file .zip gammu dan ketikan perintah "gammu --identify", untuk masuk ke direktori gammu anda dapat mengetikan perintah berikut ini pada cmd sesuaikan denngan nama forlder yang anda pergunakan
 


baca juga Cara membuat script iklan tampil bergantian ala google adsense

Selanjutnya untuk melakukan pengecekan apkah modem yang pakai telah sesuai dengan setingan yang kita pergunakan maka kita dapat mengetikan perintah berikut ini pada direktori bin "gammu --identify" dan aplikasi gammu akan memberitahukan jika settingan kita benar.
 

Pada tahap selanjutnya buat database dengan menggunakan nama "sms" pada mysql dan import file database gammu yang ada dalam direktori hasil ekstrak file.zip gammu yang bernama "mysql.sql". file database tersebut berada pada direktori
D:\Gammu-1.32.0-Windows\share\doc\gammu\examples\sql
 Selanjutnya edir file "smsdrc" pada bagian "device" dan "port" sesuaikan dengan "UI Interface" seperti pada fil gammurc, begitu juga pada bagian "connection". kita dapat sesuaikan dengan modem/hp yang digunakan seperti pada setingan yang terdapat pada gammurc. isi file smsdrc adalah sebagai berikut:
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
Pastikan kita menjalankan sevice Mysql dengan mencentang pada bagain modul svc yang terdapat pada control panel xampp
 

Tahap selanjutnya masuk ke command promt sebagai administrator, kemudian masuk ke dalam direktori bin hasil dari ektrakan gammu yang kita download tadi lalu ketikkan perintah "gammu-smsd -c smsdrc -i". perintah yang kita ketikan tadi bertujuan untuk membuat service gammu pada komputer yang kita pergunakan.
 

Untuk melihat service gammu tersebut terlah terinstall dengan baik, kita dapat melakukan pengecekan terlebih dahulu pada "Control Panel > Administrative Tools > service" atau kita dapat mengetikan "services" pada form yang ada pada start jika anda menggunakan windows 7.
 

Pada tahap berikutnya kita akan mencoba mengirimkan sms dengan menggunakan perintah berikut ini. sebelumnya kita masuk ke command promp. lalu masuk ke bin pada gammu dengan menggunakan command promp lalu kita ketikan perintah berikut ini "gammu --sendsms text 089732xxxxxxxx". kemudian masukkan pesan . Setelah pesan yang kita ketikkan selesai kita selanjutnya tekan "enter". kemudian tekan "Ctrl+z" dan ketikan simbol titik dua ":"  kemudian tekan "enter". kita dapat melihat contoh berikut ini.
 

Jika pengiriman sms tersebut berhasil, maka tahap selanjutnya kita dapat mencoba untuk mengirimkan sms melalui database mysql yang telah kita buat tadi. kita dapat mengetikan perintah berikut ini pada mysqlfront atau aplikasi fron end datatabese tersebut.
insert into outbox (DestinationNumber, TextDecoded, CreatorID) values ‘0857696xxxxx’,’Coba sms pake Database’,’Gammu’);
Maka dengan kita memasukkan data tersebut ke database, sms akan otomatis terkirim ke nomor tujuan yang ada pada database yang telah kita masukkan. kita dapat melakukan pengecekan dengan melihat pada tabel "senditems" jika sms yang kita telah kirim tersebut berhasil sampat pada nomor tujuan, 

baca juga Cara Menggunakan Aplikasi E-Faktur
Kesimpulan
Dalam penggunaan aplikasi ini sangat tidak disarankan menggunakan handphone yang sama dengan milik saya, hal ini dikarenakan handphone yang saya pergunakan tidak dapat dibaca oleh gammu pada saat sms diterima, jadi saya sarankan anda menggunakan modem yang memang telah kompatibel dengan aplikasi gammu tersebut.

Setelah kita berhasil melakukan setting pada gammu dan setting pada MySQL gammu maka tahap selanjutnya kita bisa membuat sms gateway dengan mempergunakan bahasa pemrograman apapun termasuk juga bahasa pemrograman Visual Basic .NET (VB .NET) atau pemrogrmaan web dengan mempergunakan bahasa pemrograman PHP.

Asalkan kita memasukkan data ke database MySQL gammu maka kita akan dapat mengirimkan dan menerima sms dan menampilkan nya pada aplikasi yang telah kita buat dengan bahasa pemrograman apapun.
Sekian penjelasan saya Cara membuat SMS Gateway dengan gammu dan mysql untuk membantu membuat aplikasi sms gateway dengan menggunakan berbagai bahasa pemrograman yang kita pergunakan. salam newbie code news

