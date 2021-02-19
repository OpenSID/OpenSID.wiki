## Modul Cetak Surat

Untuk mencetak surat, pergi ke halaman _Cetak Surat_. Di modul Administrasi, klik _Layanan Surat > Cetak Surat_. Akan tampak halaman seperti gambar berikut. Halaman ini menunjukkan semua jenis surat yang disediakan oleh OpenSID. Surat yang ditandai sebagai favorit di [[Pengaturan Surat]] tampil di bagian atas, supaya lebih mudah ditemukan. 

<img width="80%" alt="halaman-cetak-surat" src="https://user-images.githubusercontent.com/33612251/58370109-3de62d00-7f35-11e9-8ebe-fa4ee840340e.png">

## Pencarian Surat

Untuk mencari surat, ketikkan judul surat di kotak pencarian seperti terlihat di gambar berikut. Dari daftar surat yang ditampilkan, klik surat yang diinginkan.

<img width="80%" alt="cari-surat" src="https://user-images.githubusercontent.com/33612251/58370129-8aca0380-7f35-11e9-9727-fc537958dd20.png">

## Mencetak Surat

Klik surat yang akan dicetak, misalnya _Surat Keterangan Pengantar_. Setelah diklik, akan ditampilkan form isian untuk _Surat Keterangan Pengantar_, seperti gambar berikut.

<img src="https://user-images.githubusercontent.com/33612251/58370195-36735380-7f36-11e9-842e-262562f0676b.png" width="80%">

Isi semua kotak isian di form isian itu. Setelah selesai diisi, suratnya dapat dicetak.

Seperti terlihat di gambar di atas, ada dua cara mencetak surat:

* melalui tombol _Cetak_
* melalui tombol _Ekspor Dok_

Karena isi dan penampilan surat mungkin berbeda antara yang dihasilkan tombol _Cetak_ dengan yang dihasilkan _Ekspor Dok_, desa perlu menentukan versi mana yang akan dipakai oleh desa secara konsisten.

OpenSID menganjurkan desa untuk menggunakan surat _Ekspor Dok_, karena formatnya lebih mudah disesuaikan oleh pengguna . Bagi surat _Ekspor Doc_ yang memiliki lampiran (seperti _F-2.01_), lampiran yang dihasilkan dapat diunduh dari [[Arsip Layanan]].

### Manajemen Dokumen Kelengkapan Penduduk

Setelah penduduk pemohon surat telah dipilih di form surat, keterangan singkat penduduk tersebut ditampilkan, seperti terlihat di gambar di bawah. Di tampilan itu terlihat ada tombol untuk:

* _Daftar Dokumen_, untuk menampilkan daftar dokumen kependudukan (seperti hasil scan Kartu Keluarga, Akta Kelahiran, dsbnya) untuk warga yang bersangkutan
* _Manajemen Dokumen_, untuk navigasi ke halaman pengelolaan dokumen kependudukan untuk warga yang bersangkutan ([[Pengelolaan-Dokumen]])

Gunakan fitur ini kalau ada informasi kependudukan warga yang perlu diperiksa dulu sebelum membuat surat yang dimohon.

<img width="80%" alt="surat-dokumen-kependudukan" src="https://user-images.githubusercontent.com/33612251/58370245-dd57ef80-7f36-11e9-9927-1da17ac09087.png">

### Tombol: Cetak

Tombol _Cetak_ akan menampilkan surat mempergunakan template PHP yang disediakan oleh OpenSID di folder _donjo-app/views/surat/print_. Misalnya, _Surat Keterangan Pengantar_ akan ditampilkan mempergunakan template <em>donjo-app/views/surat/print_surat_ket_pengantar.php</em>.

> **Perhatian**: Surat yang dihasilkan oleh _Cetak_ hanya akan direkam di [[Arsip Layanan]] namun tidak bisa untuk dicetak ulang.

> **Perhatian**: Rilis resmi OpenSID tidak akan memperbaiki atau membuat template baru untuk surat _Cetak_. OpenSID akan fokus pada surat _Ekspor Dok_. Ini untuk menghindari ada dua versi surat yang mungkin berbeda, dan juga karena surat _Cetak_ lebih sulit disesuaikan oleh pengguna, dan surat _Cetak_ tidak disimpan di Arsip Layanan sehingga tidak bisa di cetak ulang. Fitur _Cetak_ langsung akan dihapus dari rilis resmi mulai versi v20.01, yaitu pada rilis tgl 1 Januari 2020. Dengan demikian, apabila anda masih menggunakan fitur _Cetak_ langsung, anda perlu segera memindahkan surat anda ke _Ekspor Dok_.

### Tombol: Ekspor Dok

Tombol _Ekspor Doc_ akan mengunduh surat mempergunakan template RTF yang disediakan oleh OpenSID di folder _surat_. Misalnya, _Surat Keterangan Pengantar_ akan diunduh mempergunakan template <em>surat/surat_ket_pengantar/surat_ket_pengantar.rtf</em>.

Suratnya diunduh dalam format RTF, atau dalam format PDF apabila fitur _Cetak ke PDF_ diaktifkan sebagai dijelaskan berikut.

Surat yang dihasilkan oleh _Ekspor Dok_ akan direkam dalam arsip surat OpenSID, yang dapat dilihat di laman [[Arsip Layanan]].

## Lampiran PDF

Pada tabel [[Pengaturan Surat]], terlihat ada surat yang mempunyai lampiran. Sebagai contoh, Surat Keterangan Pindah Penduduk mempunyai lampiran formulir F-1.08 (format dari Disdukcapil). Lampiran tersebut dihasilkan dalam bentuk PDF pada saat mencetak surat menggunakan tombol _Ekspor Dok_.

<img src="https://user-images.githubusercontent.com/33612251/58370342-e5645f00-7f37-11e9-94a6-12359ab4a715.png" width="80%">

Setelah mencetak surat yang bersangkutan menggunakan _Ekspor Doc_, lampiran yang dihasilkan dapat diunduh pada tabel _Surat Keluar_ dengan menekan tombol _Lampiran_ seperti terlihat pada gambar berikut.

<img src="https://user-images.githubusercontent.com/33612251/58370308-7c7ce700-7f37-11e9-9519-2b7a24ee484c.png" width="80%">

Berikut ini adalah contoh formulir lampiran PDF yang dihasilkan.

<img src="https://user-images.githubusercontent.com/33612251/58370349-0c229580-7f38-11e9-9f2f-22f8521883a7.png" width="80%">

## Mengaktifkan Fitur Cetak ke PDF

Cetak surat memakai fitur _Ekspor Dok_ dapat menghasilkan surat dalam format PDF. Format PDF memberi kelebihan tidak bisa diubah, sehingga surat yang tersimpan di arsip surat SID bisa diyakini sama dengan surat yang diberikan kepada warga.

Sesudah fitur cetak PDF ini diaktifkan, apabila memakai browser Firefox, suratnya akan langsung tampil di browser, seperti tampak di gambar berikut. Kalau pakai Chrome, suratnya akan terunduh dan akan dibuka secara otomatis sesuai dengan setting di Chrome. Di Chrome perlu menggunakan add-on/extension seperti yg dapat diambil dari https://chrome.google.com/webstore/detail/docs-pdfpowerpoint-viewer/nnbmlagghjjcbdhgmkedmbmedengocbn?hl=en-US.

<img src="https://cloud.githubusercontent.com/assets/249563/21223265/ed617132-c2f8-11e6-99d1-1c5b8ee9f041.jpg" width="80%">

Untuk mengaktifkan fitur cetak PDF ini, ikuti langkah berikut:

### Untuk Windows

* Install Libreoffice (saat panduan ditulis versi v7.1.0), dengan mengunduh di 
https://www.libreoffice.org/donate/dl/win-x86_64/7.1.0/en-US/LibreOffice_7.1.0_Win_x64.msi
atau versi terbaru di :
https://www.libreoffice.org/download/download/

* Setelah di-install, isi path libreoffice di OpenSID pada Menu Pengaturan -> Aplikasi -> Libreoffice Path : "C:\Program Files\LibreOffice\program" atau path binary libreoffice yg diset ketika proses install.

### Untuk Ubuntu kalau memiliki root access

* Install Libreoffice mempergunakan command terminal berikut:
```
* sudo add-apt-repository ppa:libreoffice/ppa
* sudo apt update
* sudo apt install libreoffice
```
* Install Microsoft true font mempergunakan command terminal berikut:

    `$ sudo apt-get install ttf-mscorefonts-installer`

* Unduh font 'bookman old style' (dipakai di template RTF) dan install mengikuti langkah berikut:
    * Unduh font bookman-old-style, misalnya dari http://ufonts.com/fonts/bookman-old-style.html
    * Sain font yang telah diunduh ke /usr/share/fonts atau ke subfolder
    * Di terminal jalankan
      `$ sudo fc-cache -fv`
* Menu Pengaturan -> Aplikasi -> Libreoffice Path -> isi dengan "sudo" (tanpa tanda petik)

### Untuk Ubuntu kalau tidak memiliki root access

Instalasi LibreOffice (https://www.libreoffice.org/), cukup sulit karena harus bisa akses di Linux hosting server sebagai user root dan membutuhkan pengetahuan mendalam tentang instalasi aplikasi di server Linux (DEB/RPM). Ada beberapa opsi lain untuk install LibreOffice : Download, Portabel, Flatpak, Snap, dan AppImage, namun semua opsi itu tidak bisa dilakukan pada server Opensid Linux non root dan cukup rumit.

Cara alternatif adalah dengan membuat aplikasi LibreOffice standalone seperti dijelaskan di bawah.

#### Buat aplikasi **LibreOffice** standalone version: 

> Catatan: petunjuk ini berlaku untuk Windows dan Linux. Tidak berlaku bagi Mac OSX

1. Unduh **LibreOffice AppImage** di https://www.libreoffice.org/download/appimage/, pilih yg **Basic version** dan "**Download fresh**"
2. Rename **LibreOffice-fresh.basic-x86_64.AppImage** menjadi **LibreOffice-fresh.basic-x86_64.zip**
3. Buat folder "**libreoffice**" dan extract file **LibreOffice-fresh.basic-x86_64.zip** di dalam folder ini (di Windows extract file dengan [7-ZIP](https://www.7-zip.org/download.html))
4. Ubah nama folder /libreoffice/opt/libreofficeX.X (misalnya: /libreoffice/opt/libreoffice7.1) menjadi /libreoffice/opt/libreoffice
5. Salin file library **libXinerama.so.1.0.0** yg ada di folder **/usr/lib/x86_64-linux-gnu** (ubuntu distro) ke folder **/libreoffice/opt/libreoffice/program/**
6. Rename libXinerama.so.1.0.0 ke **libXinerama.so.1**
7. Salin file **library libX11-xcb.so.1.0.0** yg ada di folder **/usr/lib/x86_64-linux-gnu** (ubuntu distro) ke folder **/libreoffice/opt/libreoffice/program/**
8. Rename libX11-xcb.so.1.0.0 ke **libX11-xcb.so.1**
9. Compress folder libreoffice menjadi **libreoffice.zip**

File libXinerama.so.1 dan libX11-xcb.so.1 bisa juga diunduh di : [libX.zip](https://github.com/OpenSID/premium/files/6010321/libX.zip)

Contoh yg sdh dibuat ada di [liberoffice.zip](https://drive.google.com/file/d/1aOpGXyERCnLODWGkhPNZbXvqpHCgTC7E/view?usp=sharing).

#### Pasang di server 

1. Download LibreOffice standalone dari [libreoffice.zip](https://drive.google.com/file/d/1aOpGXyERCnLODWGkhPNZbXvqpHCgTC7E/view?usp=sharing), atau buat mengikuti petunjuk di atas. Dengan cara ini bisa dijalankan di server OpenSID tanpa keharusan rooting, tidak perlu X11/KDE/GNOME, kerumitan instalasi dan kekurangan dependencies. 
2. Extract libreoffice.zip di OpenSID di bawah folder "vendor" (setelah di extract akan ada folder baru "libreoffice")
3. Menu Pengaturan -> Aplikasi -> Libreoffice Path -> isi dengan "/" (tanpa tanda petik)

File libreoffice tidak dimasukkan ke dalam rilis OpenSID karena ukuran filenya sangat besar (libreoffice.zip = 260 MB, di extract = 678 MB).

