Sebelum membahas lebih lanjut mengenai penggunaan fitur peta dalam OpenSID, kita perlu memahami pengertian _peta_. Secara sederhana peta merupakan gambaran permukaan bumi yang diwakili oleh 3 tipologi. Tipologi peta tersebut meliputi ;
1. point (titik) biasanya mewakili informasi suatu tempat misal : kantor kelurahan, sekolah , tempat ibadah. 
2. polyline (garis) merupakan titik-titik yang saling terhubung membentuk suatu garis, mewakili informasi : jalan, sungai, batas wilayah dll
3. polygon ( luasan ) bentuk dari garis yang tertutup membentuk suatu luasan, mewakili informasi : persil lahan, guna lahan, kawasan dsb

## Modul Peta

Untuk menampilkan peta, klik menu seperti terlihat di gambar berikut:

<img src="https://user-images.githubusercontent.com/249563/128131296-7bec900b-e68e-4da8-bb7d-8c568039184e.jpg" width="80%">

Peta digunakan untuk menampilkan berbagai elemen geospasial yang telah dimasukkan sebelumnya.

Peta dasar yang digunakan adalah peta dari OpenStreetMaps, fasilitas pemetaan sumber terbuka yang merupakan alternatif dari Google Maps yang bersifat berbayar.

Unsur geospasial yang dapat ditampilkan termasuk:
1. Lokasi tempat tinggal penduduk
2. Lokasi tempat tinggal keluarga
3. Wilayah desa, dusun, RW dan RT
4. Lokasi pembangunan
5. Lokasi pertanahan
6. Lokasi unsur titik, garis dan luasan yang telah dimasukkan untuk sarana, prasarana dan fitur geospasial desa lainnya

Cara menampilkan setiap unsur di atas dijelaskan berikut ini.

### Menampilkan Lokasi Penduduk

Lokasi tempat tinggal penduduk yang sudah dimasukkan di modul Penduduk seperti dijelaskan di [Lokasi Tempat Tinggal](https://github.com/OpenSID/OpenSID/wiki/Penduduk#cari-lokasi-tempat-tinggal) dapat ditampilkan pada peta. 

#### Menampilkan Lokasi Semua Penduduk
Untuk menampilkan lokasi tempat tinggal semua penduduk, klik tombol Legenda, kemudian di menu Legenda centang pilihan penduduk seperti terlihat di gambar berikut:

![Screen Shot 2021-08-15 at 20 28 09](https://user-images.githubusercontent.com/5483330/129480264-ae6db82f-624b-4f1d-9967-a9280152e9c4.jpg)
   
#### Menampilkan Lokasi Penduduk Tertentu
Untuk menampilkan lokasi penduduk tertentu pada peta, ikuti langkah seperti dijelaskan pada bagian menampilkan lokasi semua penduduk, kemudian kita bisa melakukan filter secara spesifik dengan melakukan klik icon gear seperti dijelaskan pada gambar berikut ini 👍 

![Screen Shot 2021-08-15 at 20 36 30](https://user-images.githubusercontent.com/5483330/129480507-5d765738-3c5d-4a4f-86b2-484bbcfb20e4.jpg)


[beri angka #1, #2 dan #3 (Pencarian Spesifik) di gambar berikut untuk menunjukkan urutan apa yg diklik/diisi]

[perhatikan bahwa pencarian penduduk bukan berdasarkan nama saja, tapi bisa menggunakan semua filter yg disediakan, termasuk jenis kelamin dan wilayah]

<img src="https://user-images.githubusercontent.com/5483330/129434734-91126cc6-4f26-4a24-8fb0-fb7d0ffd8510.jpg" width="80%">

Jika memerlukan kriteria pencarian penduduk yang lebih spesifik, klik tombol Pencarian Spesifik seperti terlihat di gambar di atas. Form Pencarian Spesifik menyediakan pencarian penduduk yang lebih rinci, seperti terlihat di gambar berikut.

[tangkapan layar Pencarian Spesifik]

### Menampilkan Lokasi Keluarga
Data keluarga yang sudah di input pada module [Keluarga](https://github.com/OpenSID/OpenSID/wiki/Keluarga) juga bisa ditampilkan pada peta, baik itu ditampilkan secara keseluruhan ataupun hanya keluarga tertentu saja.

#### Menampilkan Lokasi Semua Keluarga

untuk menampilkan lokasi  tempat tinggal keluarga  yang berstatus kepala keluarga pada pemetaan ,silahkan akses menu pemetaan pilih peta, kemudian pilih  menu legenda, cheklist keluarga seperti pada gambar di bawah ini 

  ![menampilkan kelurga copy](https://user-images.githubusercontent.com/5483330/129437892-8727ab1a-da00-4f77-9772-fea10572c430.jpg)

#### Menampilkan Lokasi Keluarga Tertentu

kita juga bisa membatasi data keluarga yang muncul dengan melakukan filter berdasarkan kriteria yang sudah disediakan oleh OpenSID, untuk menampilkan keluarga berdasarkan nama misalnya bisa dengan memasukan nama keluarga pada kolom inputan seperti dibawah ini :

 ![control panel keluarga tertentu copy](https://user-images.githubusercontent.com/5483330/129437672-346268d3-1b13-46f4-80f0-14bde8d24d8c.jpg)

 

### Menampilkan wilayah di desa

#### Menampilkan wilayah desa
Lokasi wilayah desa dapat ditampilkan di peta. untuk memasukan informasi wilayah desa dapat di input pada modul Identitas Desa seperti dijelaskan di [Identitas Desa](https://github.com/OpenSID/OpenSID/wiki/Penduduk#cari-lokasi-tempat-tinggal). bagian wilayah desa, sedangkan untuk melihat informasi wilayah peta pada maps, silahkan pilih peta wilayah desa seperti pada gambar dibawah ini :

<img src="https://user-images.githubusercontent.com/5483330/129140374-9aef64d9-b60e-453d-8244-db692d22ecd9.jpg" width="80%" border="1">

#### Menampilkan wilayah dusun
Untuk menampilkan wilayah RW yang sudah di input pada modul wilayah administratif, silahkan klik checkbox pada peta wilayah Dusun seperti dibawah ini .

<img src="https://user-images.githubusercontent.com/5483330/129141127-7d07e4f8-be9b-4f79-ac87-a1bbfdd43dc8.jpg" width="80%">

#### Menampilkan wilayah RW
Untuk menampilkan wilayah RW yang sudah di input pada modul wilayah administratif, silahkan klik checkbox pada peta wilayah RW seperti dibawah ini .

<img src="https://user-images.githubusercontent.com/5483330/129141665-40a1b50e-7d3a-42ac-bf13-9b46e53be30f.jpg" width="80%">

#### Menampilkan wilayah RT 
Untuk menampilkan wilayah RT yang sudah di input pada modul wilayah administratif, silahkan klik checkbox pada peta wilayah RT seperti dibawah ini .

<img src="https://user-images.githubusercontent.com/5483330/129142404-c0adc7ef-96cf-48d0-a508-bce984893d94.jpg" width="80%">

### Menampilkan Lokasi Pembangunan
Data pembangunan yang sudah di input pada module [Pembangunan](https://github.com/OpenSID/OpenSID/wiki/Pembangunan) juga bisa ditampilkan pada peta,caranya dengan melakukan cheklist infrastruktur lokasi pembangunan seperti dibawah ini :

<img src="https://user-images.githubusercontent.com/5483330/129242200-bbb223fc-75ba-460d-95dc-b0c0c3ee0c47.jpg" width="80%">

### Menampilkan Lokasi Pertanahan
untuk mengelola informasi pertanahan yang ada pada desa, bisa dilakukan dengan cara mengakses menu Pertanahan, informasi selengkapnya bisa di akses pada halaman [Pertanahan](https://github.com/OpenSID/OpenSID/wiki/Pertanahan).

<img src="https://user-images.githubusercontent.com/5483330/129438102-733fe61c-eaaa-42a0-9013-abbddf895200.jpg" width="80%">



### Menampilkan Unsur Geospasial Lainnya

Peta dapat menampilkan lokasi unsur titik, garis dan luasan yang telah dimasukkan untuk sarana, prasarana dan fitur geospasial desa lainnya. Cara memasukannya dijelaskan di [[Pengaturan Peta]].

#### Menampilkan Semua Unsur Titik
unsur titik biasanya digunakan untuk menandai sebuah lokasi, seperti rumah ibadah, sarana pendidikan atau lain nya, untuk menampilkan semua unsur titik silahkan cheklist infrastuktur lokasi seperti pada gambar di bawah ini 

<img src="https://user-images.githubusercontent.com/5483330/129301242-11421ab8-aead-485d-bfc4-5ba470fe5bbd.jpg" width="80%">


#### Menampilkan Semua Unsur Garis
unsur garis menggunakan type line untuk menandai informasi, biaanya digunakan untuk jalan, sungai atau entitas lain yang berbentuk garis, untuk menampilkan semua unsur garis silahkan pilih cheklist pada infrastuktur garis seperti pada gambar di bawah ini 

<img src="https://user-images.githubusercontent.com/5483330/129301767-19761441-d39d-461d-ab0c-ac28d2eb9514.jpg" width="80%">


#### Menampilkan Semua Unsur Luasan
Unsur luasan menggunakan jenis type area untuk memberikan informasi, biasanya untuk menandai sebuah wilayah, untuk menampilkan semua unsur luasan yang sudah di input silahkan pilih cheklist pada infrastuktur area seperti pada gambar di bawah ini :

<img src="https://user-images.githubusercontent.com/5483330/129302004-2feb2fe8-e3b9-425b-8f3e-87365bb8face.jpg" width="80%">


