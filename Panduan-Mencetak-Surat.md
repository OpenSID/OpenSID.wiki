## Modul Cetak Surat

Untuk mencetak surat, pergi ke halaman _Cetak Surat_, di modul Administrasi, klik _Cetak Surat > Cetak Surat_. Akan tampak halaman seperti gambar berikut. Halaman ini menunjukkan semua jenis surat yang disediakan oleh SID. Surat yang ditandai sebagai favorit di [[Master Surat]] tampil di bagian atas, supaya lebih mudah ditemukan. 

<img width="80%" alt="halaman-cetak-surat" src="https://user-images.githubusercontent.com/249563/37146715-add3f004-2318-11e8-82f1-bbebaea5a310.png">

## Pencarian Surat

Untuk mencari surat, ketikkan judul surat di kotak pencarian seperti terlihat di gambar berikut. Dari daftar surat yang ditampilkan, klik surat yang diinginkan.

<img width="80%" alt="cari-surat" src="https://user-images.githubusercontent.com/249563/37146714-ad9206c6-2318-11e8-939e-c09761a0b698.png">

## Mencetak Surat

Klik surat yang akan dicetak, misalnya _Surat Keterangan Pengantar_. Setelah diklik, akan ditampilkan form isian untuk _Surat Keterangan Pengantar_, seperti gambar berikut.

<img src="https://cloud.githubusercontent.com/assets/249563/18459626/bb7e8578-799d-11e6-8f9e-1e810ce0da1c.jpg" width="80%">

Isi semua kotak isian di form isian itu. Setelah selesai diisi, suratnya dapat dicetak.

Seperti terlihat di gambar di atas, ada dua cara mencetak surat:

* melalui tombol _Cetak_
* melalui tombol _Export Doc_

Karena isi dan penampilan surat mungkin berbeda antara yang dihasilkan tombol _Cetak_ dengan yang dihasilkan _Export Doc_, desa perlu menentukan versi mana yang akan dipakai oleh desa secara konsisten.

OpenSID menganjurkan desa untuk menggunakan surat _Export Doc_, karena formatnya lebih mudah disesuaikan oleh pengguna dan salinan suratnya disimpan di [[Arsip Layanan]]. Bagi surat _Export Doc_ yang memiliki lampiran (seperti _F-2.01_), lampiran yang dihasilkan dapat diunduh dari [[Arsip Layanan]].

### Manajemen Dokumen Kelengkapan Penduduk

Setelah penduduk pemohon surat telah dipilih di form surat, keterangan singkat penduduk tersebut ditampilkan, seperti terlihat di gambar di bawah. Di tampilan itu terlihat ada tombol untuk:

* _Daftar Dokumen_, untuk menampilkan daftar dokumen kependudukan (seperti hasil scan Kartu Keluarga, Akta Kelahiran, dsbnya) untuk warga yang bersangkutan
* _Manajemen Dokumen_, untuk navigasi ke halaman pengelolaan dokumen kependudukan untuk warga yang bersangkutan ([[Pengelolaan-Dokumen]])

Gunakan fitur ini kalau ada informasi kependudukan warga yang perlu diperiksa dulu sebelum membuat surat yang dimohon.

<img width="80%" alt="surat-dokumen-kependudukan" src="https://user-images.githubusercontent.com/249563/37146716-ae13d89a-2318-11e8-94ed-7899c3495283.png">

### Tombol: Cetak

Tombol _Cetak_ akan menampilkan surat mempergunakan template PHP yang disediakan oleh SID di folder _donjo-app/views/surat/print_. Misalnya, _Surat Keterangan Pengantar_ akan ditampilkan mempergunakan template <em>donjo-app/views/surat/print_surat_ket_pengantar.php</em>.

> **Perhatian**: Surat yang dihasilkan oleh _Cetak_ TIDAK akan direkam dalam arsip surat SID dan TIDAK dapat dilihat di laman [[Arsip Layanan]].

> **Perhatian**: Rilis resmi OpenSID tidak akan memperbaiki atau membuat template baru untuk surat _Cetak_. OpenSID akan fokus pada surat _Export Doc_. Ini untuk menghindari ada dua versi surat yang mungkin berbeda, dan juga karena surat _Cetak_ lebih sulit disesuaikan oleh pengguna, dan surat _Cetak_ tidak disimpan di [[Arsip Layanan]].

### Tombol: Export Doc

Tombol _Export Doc_ akan mengunduh surat mempergunakan template RTF yang disediakan oleh SID di folder _surat_. Misalnya, _Surat Keterangan Pengantar_ akan diunduh mempergunakan template <em>surat/surat_ket_pengantar/surat_ket_pengantar.rtf</em>.

Suratnya diunduh dalam format RTF, atau dalam format PDF apabila fitur _Cetak ke PDF_ diaktifkan sebagai dijelaskan berikut.

Surat yang dihasilkan oleh _Export Doc_ akan direkam dalam arsip surat SID, yang dapat dilihat di laman [[Arsip Layanan]].

## Lampiran PDF

Pada tabel [[Master Surat]], terlihat ada surat yang mempunyai lampiran. Sebagai contoh, Surat Keterangan Pindah Penduduk mempunyai lampiran formulir F-1.08 (format dari Disdukcapil). Lampiran tersebut dihasilkan dalam bentuk PDF pada saat mencetak surat menggunakan tombol _Export Doc_.

<img src="https://cloud.githubusercontent.com/assets/249563/21637022/2b40967a-d2b9-11e6-908b-d35331b3c707.jpg" width="80%">

Setelah mencetak surat yang bersangkutan menggunakan _Export Doc_, lampiran yang dihasilkan dapat diunduh pada tabel _Surat Keluar_ dengan menekan tombol _Lampiran_ seperti terlihat pada gambar berikut.

<img src="https://cloud.githubusercontent.com/assets/249563/21637023/2bc1fad0-d2b9-11e6-9b39-fb9788c973e4.jpg" width="80%">

Berikut ini adalah contoh formulir lampiran PDF yang dihasilkan.

<img src="https://cloud.githubusercontent.com/assets/249563/21637258/3ab7dc34-d2ba-11e6-8359-c4e2396bea9d.jpg" width="80%">

## Mengaktifkan Fitur Cetak ke PDF

Cetak surat memakai fitur _Export Doc_ dapat menghasilkan surat dalam format PDF. Format PDF memberi kelebihan tidak bisa diubah, sehingga surat yang tersimpan di arsip surat SID bisa diyakini sama dengan surat yang diberikan kepada warga.

Sesudah fitur cetak PDF ini diaktifkan, apabila memakai browser Firefox, suratnya akan langsung tampil di browser, seperti tampak di gambar berikut. Kalau pakai Chrome, suratnya akan terunduh dan akan dibuka secara otomatis sesuai dengan setting di Chrome.

<img src="https://cloud.githubusercontent.com/assets/249563/21223265/ed617132-c2f8-11e6-99d1-1c5b8ee9f041.jpg" width="80%">

Untuk mengaktifkan fitur cetak PDF ini, ikuti langkah berikut:

### Untuk Windows

* Install Libreoffice v4.2.8.2, dengan mengunduh https://downloadarchive.documentfoundation.org/libreoffice/old/4.2.8.2/win/x86/LibreOffice_4.2.8.2_Win_x86.msi
* Setelah di-install, tambahkan baris di file desa/config/config.php yang berisi lokasi tempat program Libreoffice di-install, seperti contoh berikut:

    `$config['libreoffice_path'] = "C:/Program Files (x86)\LibreOffice 4\program";`

* Lihat contoh configurasi di _desa-contoh/config/config.php_.

### Untuk Ubuntu

* Install Libreoffice mempergunakan command terminal berikut:

    `$ sudo apt-get install libreoffice`
    `$ sudo apt-get upgrade`

* Install Microsoft true font mempergunakan command terminal berikut:

    `$ sudo apt-get install ttf-mscorefonts-installer`

* Unduh font 'bookman old style' (dipakai di template RTF) dan install mengikuti langkah berikut:
    * Unduh font bookman-old-style, misalnya dari http://ufonts.com/fonts/bookman-old-style.html
    * Copy font yang telah diunduh ke /usr/share/fonts or a subfolder
    * Di terminal jalankan
      `$ sudo fc-cache -fv`
