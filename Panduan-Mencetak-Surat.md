## Modul Cetak Surat

Untuk pergi ke halaman _Cetak Surat_, di modul Administrasi, klik _Cetak Surat > Cetak Surat_. Akan tampak halaman seperti gambar berikut.

<img src="https://cloud.githubusercontent.com/assets/20512335/17277695/b6126d46-577b-11e6-995f-8ed2f66d72e9.png", width="80%">

## Mencetak Surat

Klik surat yang akan dicetak, misalnya _Surat Keterangan Pengantar_. Setelah diklik, akan ditampilkan form input untuk _Surat Keterangan Pengantar_, seperti gambar berikut.

<img src="https://cloud.githubusercontent.com/assets/20512335/17277704/f93baad8-577b-11e6-8632-27d52ed1accb.png", width="80%">


Isi semua isian di form input itu. Setelah selesai diisi, suratnya dapat dicetak.

Ada dua cara mencetak surat:

* melalui tombol _Cetak_
* melalui tombol _Export Doc_

## Mengaktifkan Fitur Cetak ke PDF

Cetak surat memakai fitur _Export Doc_ dapat menghasilkan surat dalam format PDF. Format PDF memberi kelebihan tidak bisa diubah, sehingga surat yang tersimpan di arsip surat SID bisa diyakini sama dengan surat yang diberikan kepada warga.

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

## Tanya Jawab Cetak Surat

Tanya jawab cetak surat ada di laman [Tanya Jawab Cetak Surat](Tanya-Jawab-Cetak-Surat).
