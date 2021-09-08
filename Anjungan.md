![Anjungan](https://user-images.githubusercontent.com/57283157/131301097-bf463a65-524b-4ee3-a514-8ec4ae18ad01.png)

Pengaturan Anjungan digunakan untuk menyesuaikan penggunaan Layanan Mandiri pada gawai anjungan. Anjungan Layanan Mandiri biasanya berlokasi di kantor desa dan dimaksudkan agar warga dapat mengakses layanan secara langsung tanpa menunggu petugas. Sebagai contoh, menggunakan Anjungan Layanan Mandiri di kantor desa, warga dapat memasukkan permohonan layanan surat secara mandiri.

Layanan Mandiri pada anjungan memiliki kemudahan antara lain sebagai berikut, yang belum tentu tersedia jika mengakses di luar anjungan:

* umumnya tersedia layar sentuh
* tersedia keyboard virtual untuk pengisian form
* tersedia pilihan bisa membawa dokumen persyaratan surat secara fisik
* bisa login menggunakan eKTP, jika tersedia gawai scanner
* biasanya diberi prioritas oleh petugas desa

Untuk menggunakan suatu gawai sebagai anjungan, gawai tersebut perlu terdaftar dulu. 

Langkah-langkah mengatur Anjungan Layanan Mandiri adalah sbb:
1. Pilih modul Layanan Mandiri
2. Pilih Anjungan

![anjungan](https://user-images.githubusercontent.com/57283157/106185722-c5d60d00-61d5-11eb-9a68-68778e367737.png)

## Pengenalan Anjungan

Untuk mengenali suatu gawai sebagai anjungan, diperlukan salah satu dari atribut gawai tersebut sebagai berikut:

* `IP Address` gawai. IP Address yang diperlukan adalah yang bersifat statis, yaitu yang tidak dinamis berubah setiap kali gawai dimati-hidupkan. Penggunaan IP Address cocok untuk penggunaan di mana server OpenSID ada di jaringan lokal di kantor desa, sehingga IP Address masing-masing gawai dapat dibuat statis pada router yang digunakan. Kalau menggunakan server OpenSID online di hosting terpisah, IP Address yang digunakan harus yang berupa IP Address publik, yang dapat terlihat oleh server OpenSID. Jika IP Address publik ini berubah, maka pengaturan anjungan juga harus disesuiakan. 
* `MAC Address` gawai. MAC Address merupakan atribut perangkat keras gawai yang lebih stabil dan tidak tergantung router atau jaringan. MAC Address cocok digunakan untuk kasus di mana server OpenSID ada di hosting (tidak di jaringan lokal). 

Cara untuk mendaftarkan IP Address dan MAC Address anjungan dijelaskan di bawah. 

Pengenalan IP Address suatu gawai terdeteksi otomatis oleh OpenSID. Dengan demikian, akses pada Anjungan Layanan Mandiri akan otomatis terdeteksi jika IP Address gawai tersebut sudah terdaftar sebagai anjungan.

Tetapi MAC Address suatu gawai tidak terdeteksi otomatis oleh OpenSID dan perlu dikirim secara khusus pada pemanggilan OpenSID. Cara mendapatkan MAC Address dapat ditemukan di Internet. Salah satu cara untuk melihat MAC Address di Windows dapat dilihat di https://gadgetren.com/2018/09/17/cara-melihat-mac-address-windows/.

Cara pengiriman MAC Address ke OpenSID adalah dengan menambah informasi pada url login layanan mandiri OpenSID, sebagai berikut:

```
https://[domain-OpenSID]/layanan-mandiri/masuk?mac_address=[mac_address]&token_layanan=[token_layanan_opendesa]
```

Token Layanan OpenDesa diperlukan sebagai faktor keamanan, supaya memastikan pengirim adalah yang berhak. Saat ini fitur pengenalan MAC Address hanya tersedia bagi pengguna yang menggunakan layanan OpenDesa dan telah memperoleh Token Layanan OpenDesa.

Berikut contoh login layanan mandiri untuk anjungan yang MAC Address-nya telah terdaftar:

```
https://berputar.opensid.or.id/layanan-mandiri/masuk?mac_address=00:1B:44:11:3A:B7&token_layanan=eyJ0eXAiOiCVK2LQiLCJhbGciOiJIUzI1NiJ9.eyJpZCI6bnVsbCwidGltZXN0YW1wIjoxNjAzNDY2MjM5fQ.HVCNnMLokF2tgHwjQhSIYo6-2GNXB4-Kf28FSIeXnZw
```

URL yang digunakan dapat dibuatkan shortcut yang kemudian dapat dipasang di desktop gawai. Dengan cara ini, login Anjungan Layanan Mandiri dapat diakses cukup dengan membuka shortcut tersebut, dan tidak harus mengetik ulang setiap kali. Informasi cara membuat shortcut suatu website dapat ditemukan dengan mudah di Internet, misalnya: https://winpoin.com/cara-membuat-shortcut-desktop-dengan-mudah-di-windows-10/

### Aplikasi Pembuka Anjungan

Untuk mengambil MAC Address gawai secara otomatis dan membuka Layanan Mandiri Anjungan, juga disediakan aplikasi Pembuka Anjungan. Aplikasi ini khusus untuk Windows dan dapat diunduh dari tautan berikut: [Aplikasi Pembuka Anjungan](https://drive.google.com/file/d/1MqGDcFdKai4nX_LKe1tSVhTkbZpKuAhk/view?usp=sharing).

Aplikasi ini akan memudahkan pembukaan halaman login Layanan Mandiri di Anjungan, karena tidak perlu lagi mengingat URL OpenSID ataupun mengisi MAC Address gawai.

Langkah untuk menggunakan Aplikasi Pembuka Anjungan:

1. Ùnduh Aplikasi Pembuka Anjungan, dalam format `.zip`
2. Unzip file tersebut, yang akan menghasilkan folder bernama `anjungan`
2. Di folder `anjungan` itu, temukan file aplikasi `anjungan.exe`
3. Sematkan short-cut aplikasi tersebut ke Task Bar atau Desktop
3. Jalankan aplikasi tersebut. Secara default aplikasi akan membuka website https://berputar.opensid.or.id
4. Di folder tempat menyimpan Aplikasi Pembuka Anjungan akan dihasilkan file bernama `configAnjungan`. Edit file tersebut, misalnya menggunakan Notepad.
5. Di file tersebut, ubah baris-baris sebagai berikut:
![image](https://user-images.githubusercontent.com/249563/128970899-56ab2361-c2ce-4b8d-86ba-30edaf3191f5.png)
6. Simpan file tersebut.
7. Di OpenSID, daftarkan anjungan dengan MAC Address sesuai dengan yang ada di file `configAnjungan`.

Setelah itu, Aplikasi Pembuka Anjungan siap dipakai. Aplikasi itu akan membuka server OpenSID yang diisi di file `configAnjungan`dan akan membuka halaman login Layanan Mandiri di mana gawai akan otomotis terdeteksi sebagai anjungan. 

## Tambah Anjungan
Langkah-langkah menggunakan Tambah Anjungan, sbb:
1. Tekan **Tambah**
![tambah](https://user-images.githubusercontent.com/57283157/106185734-c8d0fd80-61d5-11eb-847f-3a9ccb38e900.png)
akan muncul form sbb:
![form tambah](https://user-images.githubusercontent.com/57283157/106185727-c7073a00-61d5-11eb-97ad-8da495cdd77d.png)
2. Isi data yang diperlukan.
3. Tekan Simpan

_Catatan : 
1. tekan **Batal** jika tidak ingin menyimpan perubahan
2. tekan **Kembai Ke daftar Anjungan** jika ingin kembali ke tampilan awal Anjungan_

## Ubah Anjungan
Langkah-langkah mengubah Anjungan hampir sama dengan saat melakukan tambah anjungan, sbb:
1. Tekan **Ubah**
![ubah](https://user-images.githubusercontent.com/57283157/106185737-c9699400-61d5-11eb-95b0-c8acd7fb150f.png)
akan muncul form sbb:
![form tambah](https://user-images.githubusercontent.com/57283157/106185727-c7073a00-61d5-11eb-97ad-8da495cdd77d.png)
2. Ubah data yang diperlukan.
3. Tekan Simpan

_Catatan : 
1. tekan **Batal** jika tidak ingin menyimpan perubahan
2. tekan **Kembai Ke daftar Anjungan** jika ingin kembali ke tampilan awal Anjungan_

## Aktifkan Anjungan
Untuk mengaktifkan anjungan tekan Aktifkan dan untuk menonaktifkan tekan Nonaktifkan. (Tombol Aktifkan/Nonaktifkan muncul bergantian sesuai status anjungan)
![aktif-nonaktif](https://user-images.githubusercontent.com/57283157/106185717-c40c4980-61d5-11eb-9d47-d534edac7b42.png)

## Hapus Anjungan
Langkah-langkah menggunakan Hapus Anjungan, sbb:
1. Tekan **Hapus** pada anjungan yang akan dihapus.
![hapus](https://user-images.githubusercontent.com/57283157/106185731-c79fd080-61d5-11eb-992d-1f8d3aab261f.png)
2. Maka akan muncul modal konfirmasi.
![konfirmasi hapus](https://user-images.githubusercontent.com/57283157/106185732-c8386700-61d5-11eb-925c-ae598e8dde18.png)
3. Tekan **Hapus** untuk melanjutkan menghapus data atau tekan **Tutup** untuk membatalkan dan menutup modal konfirmasi.

