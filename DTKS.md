Modul **DTKS** merupakan modul komplementer yang saat ini dibuat berdasarkan formulir **REGSOSEK2022.K** dan dapat dikembangkan mengikuti perubahan formulir-formulir terbaru nantinya.

### Daftar panduan yang ada dalam modul ini yaitu : 

* [Menambahkan status rumah tangga menjadi terdaftar DTKS](https://github.com/OpenSID/OpenSID/wiki/DTKS#menambahkan-status-rumah-tangga-menjadi-terdaftar-dtks)
* [Mengatur sinkronisasi DTKS](https://github.com/OpenSID/OpenSID/wiki/DTKS#mengatur-sinkronisasi-dtks)
* [Menambahkan data DTKS](https://github.com/OpenSID/OpenSID/wiki/DTKS#menambahkan-data-dtks)
* [Menghapus data DTKS dan status terdaftar DTKS pada rumah tangga](https://github.com/OpenSID/OpenSID/wiki/DTKS#menghapus-data-dtks-dan-status-terdaftar-dtks-pada-rumah-tangga)
* [Pengisian data DTKS](https://github.com/OpenSID/OpenSID/wiki/DTKS#pengisian-data-dtks)
* [Cetak Prelist](https://github.com/OpenSID/OpenSID/wiki/DTKS#cetak-prelist)
* [Ekspor semua data](https://github.com/OpenSID/OpenSID/wiki/DTKS#ekspor-semua-data)
* [Impor data DTKS](https://github.com/OpenSID/OpenSID/wiki/DTKS#impor-data-dtks)
* [1.3. Konsep Keluarga dan Penduduk_Regsosek2022.pptx](https://github.com/OpenSID/OpenSID/files/9971335/1.3.Konsep.Keluarga.dan.Penduduk_Regsosek2022.pptx)


## Menambahkan status rumah tangga menjadi terdaftar DTKS
1. Pergi ke halaman rumah tangga pada menu **Kependudukan/Rumah Tangga**

![image](https://user-images.githubusercontent.com/28647065/200171291-1a2727b1-b660-4021-970f-b73f0dd58fc9.png)

2. Jika rumah tangga **sudah ada**, silahkan pilih **tombol ubah data** pada data yang ingin di ubah statusnya menjadi terdaftar DTKS, kemudian silahkan **centang checkbox terdaftar dtks**, kemudian simpan

![image](https://user-images.githubusercontent.com/28647065/200171461-73ecaa5f-2d3d-46e1-aeec-4e73f683ed1f.png)

3. Jika rumah tangga **belum ada**, silahkan pilih **tombol tambah rumah tangga**, kemudian silahkan **centang checkbox terdaftar dtks**, kemudian simpan

![image](https://user-images.githubusercontent.com/28647065/200171690-0df12825-5875-4af3-bbd6-6f6094a8605e.png)


4. Data Rumah tangga yang terdaftar DTKS memiliki **tombol DTKS**

![image](https://user-images.githubusercontent.com/28647065/200171608-20e62116-d22d-4461-a73c-107f06d3ca31.png)

[kembali ke daftar panduan DTKS](https://github.com/OpenSID/OpenSID/wiki/DTKS#daftar-panduan-yang-ada-dalam-modul-ini-yaitu-)

## Mengatur sinkronisasi DTKS
Ada 2 cara untuk memunculkan informasi dan pengaturan sinkronisasi, cara pertama yaitu pada menu **Kependudukan/Rumah Tangga**, pilih salah satu **tombol DTKS** pada data rumah tangga yang telah terdaftar DTKS, cara kedua yaitu pada menu **Satu Data/DTKS**, pilih **Tombol Data Baru**

![image](https://user-images.githubusercontent.com/28647065/200172287-cb29ff23-bd10-4573-95bc-0eaaf0ccd2be.png)

Versi REGSOSEK2022.K memiliki beberapa informasi data yang akan secara otomatis terisi **dapat dilihat pada tab singkronisasi data**, dan pengaturan tertentu untuk program bantuan yang didapatkan keluarga maupun anggota **dapat dilihat pada tab Pengaturan Program Bantuan Keluarga dan tab Pengaturan Program Perlindungan Sosial Anggota**, 

![image](https://user-images.githubusercontent.com/28647065/200836051-9fe79587-8751-46b1-ae08-5c3894c2d753.png)
![image](https://user-images.githubusercontent.com/28647065/200172370-c73a4682-2930-468c-9a97-fb6140ece738.png)

Pada program bantuan keluarga Versi REGSOSEK2022.K (**Bagian V. KEIKUTSERTAAN PROGRAM, KEPEMILIKAN ASET DAN LAYANAN**) memiliki pertanyaan tentang **kepesertaan dalam satu tahun terakhir** yang bisa dipilih antara Ya atau Tidak, serta pertanyaan tentang **periode terakhir mendapatkan program** tersebut. Jika desa memiliki data tentang program keluarga tersebut pada OpenSID, program keluarga tersebut bisa dipilih supaya modul DTKS mengisi otomatis kedua pertanyaan tersebut pada masing-masing program yang tertera berdasarkan data keluarga yang mendapat masing-masing program tersebut ataupun periode terakhir mendapatkan masing0masing program tersebut.

![image](https://user-images.githubusercontent.com/28647065/200172392-061b1537-e399-4fa4-a9d3-4ed7cc655b2a.png)

Pada program bantuan anggota Versi REGSOSEK2022.K (**Bagian IV. F. PROGRAM PERLINDUNGAN SOSIAL**) memiliki pertanyaan tentang **keikutsertaan program maupun kepemilikan jaminan dalam satu tahun terakhir**, Jika desa memiliki data tentang program penduduk tersebut pada OpenSID, program penduduk tersebut bisa dipilih supaya modul DTKS mengisi otomatis masing-masing keikutsertaan program maupun kepemilikan jaminan yang tertera berdasarakan data penduduk yang mendapatkan masing-masing program atau memiliki jaminan.

[kembali ke daftar panduan DTKS](https://github.com/OpenSID/OpenSID/wiki/DTKS#daftar-panduan-yang-ada-dalam-modul-ini-yaitu-)

## Menambahkan data DTKS
Hampir sama dengan langkas panduan sebelumnya menambahkan data DTKS dapat dilakukan dengan 2 cara, cara pertama yaitu pada menu **Kependudukan/Rumah Tangga**, pilih salah satu **tombol DTKS** pada data rumah tangga yang telah terdaftar DTKS kemudian pilih **tombol ubah/buat DTKS baru**, cara kedua yaitu pada menu **Satu Data/DTKS**, pilih **Tombol Data Baru** kemudian pilih kepala rumah tangga yang akan ditambahkan data DTKS-nya selanjutnya pilih **tombol simpan**.
***
**Catatan** : Penambahan data DTKS pada keluarga yang terdaftar DTKS **hanya dapat dilakukan satu kali saja** dan akan membuka data yang sudah ada jika langkah penambahan data DTKS dilakukan lagi.
***

[kembali ke daftar panduan DTKS](https://github.com/OpenSID/OpenSID/wiki/DTKS#daftar-panduan-yang-ada-dalam-modul-ini-yaitu-)

## Menghapus data DTKS dan status terdaftar DTKS pada rumah tangga
Penghapusan data DTKS dapat dilakukan pada menu **Satu Data/DTKS**, kemudian pilih **tombol hapus data** pada data yang ingin dihapus.

Penghapusan status terdaftar DTKS pada rumah tangga hanya bisa dilakukan pada menu **Kependudukan/Rumah Tangga** kemudian pilih **tombol ubah data** pada data yang ingin di ubah statusnya menjadi tidak terdaftar DTKS , kemudian silahkan **hapus centang checkbox terdaftar dtks**, kemudian simpan

***
**Catatan** : Penghapusan status terdaftar DTKS pada rumah tangga **tidak otomatis** menghapus data DTKS rumah tangga terkait
***

[kembali ke daftar panduan DTKS](https://github.com/OpenSID/OpenSID/wiki/DTKS#daftar-panduan-yang-ada-dalam-modul-ini-yaitu-)

## Pengisian data DTKS
Mengakses data DTKS pada rumah tangga tertentu dapat dilakukan seperti cara [Menambahkan data DTKS](https://github.com/OpenSID/OpenSID/wiki/DTKS#menambahkan-data-dtks) atau pada menu **Satu Data/DTKS** silahkan pilih data yang akan diisi dan diubah.

![image](https://user-images.githubusercontent.com/28647065/200179573-2bc0d425-ed90-4e68-8db4-9753a7a8e5d9.png)

Untuk bagian 3 dan 5, ada beberapa pertanyaan yang akan ditampilkan jika pertanyaan terkait sebelumnya diisi pilihan tertentu

![Untitled](https://user-images.githubusercontent.com/28647065/200180322-70cc60b0-df85-4a1e-834d-ad60c47d1794.png)

Untuk bagian 4, masing-masing anggota keluarga memiliki data nya sendiri, **tombol berwarna kuning** menandakan bahwa pengisian data anggota tersebut belum lengkap pada bagian tersebut, sedangkan **tombol tanpa warna dasar (mengikuti warna background)** menandakan bahwa data anggota tersebut sudah terisi lengkap.

![image](https://user-images.githubusercontent.com/28647065/200179922-9de9ff6f-8d43-4d10-ac6c-bb59ec06867d.png)
![image](https://user-images.githubusercontent.com/28647065/200180014-039f1385-6818-4525-8e72-1ce262660e0f.png)

***
**Catatan** : Semua pilihan dan isian yang bisa diisi atau diubah **hanyalah opsional** (bisa dikosongkan/tidak harus diisi)
***

Data Lampiran Foto berkaitan secara multidimensi dengan data DTKS dan rumah tangga terkait. Penghapusan foto pada data DTKS tidak menghapus foto pada rumah tangga terkait (**fitur pengelolaan foto rumah tangga belum ada, potensi untuk diajukan sebagai fitur**).

![image](https://user-images.githubusercontent.com/28647065/200180709-9701c5bf-3f91-4af5-a82c-15017f8034d3.png)
![image](https://user-images.githubusercontent.com/28647065/200180938-cd4461c6-9df1-4887-90fe-061ef70809c3.png)
![image](https://user-images.githubusercontent.com/28647065/200180954-03bc8d50-1033-4d61-a95f-c02e325aa880.png)

[kembali ke daftar panduan DTKS](https://github.com/OpenSID/OpenSID/wiki/DTKS#daftar-panduan-yang-ada-dalam-modul-ini-yaitu-)

## Cetak Prelist
Tombol cetak prelist dapat dipilih jika ada data yang telah dicentang. 
Jika memilih tombol cetak prelist sedangkan data yang dicentang hanya satu maka akan tampil proses pembuatan file pdf kemudian preview file akan ditampilkan di browser.
Jika memilih tombol cetak prelist sedangkan data yang dicentang lebih dari satu maka akan muncul proses pembuatan file pdf kemudian file akan diunduh dalam bentuk zip.

![image](https://user-images.githubusercontent.com/28647065/200181416-1dc4d9fc-51f4-44c1-b97d-7dc3515952e0.png)
![image](https://user-images.githubusercontent.com/28647065/200181461-218b344c-7a72-4391-8c20-b6304627543e.png)

***
**Catatan** : Sesuai dengan data yang dicentang, Proses pembuatan file pdf dilakukan satu per satu secara berkala dan akan otomatis ter-unduh atau ter-preview setelah siap.
***

[kembali ke daftar panduan DTKS](https://github.com/OpenSID/OpenSID/wiki/DTKS#daftar-panduan-yang-ada-dalam-modul-ini-yaitu-)

## Ekspor semua data
Ekspor dapat dilakukan dengan memilih **tombol ekspor ke excel**

## Impor data DTKS
``pengembangan fitur ini sedang dihentikan sementara``
Unduh template untuk diimpor, pada file template yang telah terunduh terdapat semua data keluarga yang terdaftar DTKS beserta anggotanya dan data DTKS terkait jika ada yang sudah terisi. Kemudian silahkan **hanya sesuaikan data DTKS** yang perlu di ubah pada file template tersebut. Setelah disesuaikan silahkan unggah file template ubahan tersebut.
***
**Catatan** : Proses impor data DTKS hanya merubah data terkait DTKS dan tidak dapat merubah data dasar yang ada di modul lain. contoh: nama, nik, jenis kelamin, dll.
***